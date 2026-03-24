
## Visão rápida

A regra geral do backend é:

- **HTTP para executar ações**
- **WebSocket para sincronizar telas em tempo real**

### Em termos práticos

- o operador usa HTTP para criar senha, chamar próxima e finalizar atendimento
- o painel da fila assina o canal `queue` no WebSocket
- a tela individual do paciente assina o canal `position` usando o token da senha
- sempre que algo muda via HTTP, o backend publica novos snapshots

---

## Entidades que o frontend precisa conhecer

### `entry`

Representa uma senha específica.

Campos mais úteis:

- `ticket`: senha exibida, ex. `A001`
- `person_name`
- `unit_id`
- `priority`
- `category`
- `status`: `waiting`, `called` ou `finished`
- `position_token`: token para acompanhar a posição
- `position_path`: rota HTTP para consultar a posição

### `queue`

Representa o snapshot atual da fila de uma unidade.

Campos mais úteis:

- `unit_id`
- `current_ticket`
- `current_entry`
- `last_called`
- `waiting_count`
- `queue`: lista ordenada de quem ainda está aguardando

### `position`

Representa o snapshot individual de uma senha.

Campos mais úteis:

- `token`
- `ticket`
- `status`
- `position`
- `people_ahead`
- `current_ticket`
- `position_path`

### Regra de leitura de `position`

- `waiting` → `position` é `1..n`
- `called` → `position` é `0`
- `finished` → `position` é `null`

---

## Fluxo ponta a ponta

### 1) Operador cria uma senha

### Request

```http
POST /api/v1/queue/entries
Content-Type: application/json
```

```json
{
  "person_name": "Maria da Silva",
  "unit_id": "default",
  "priority": false,
  "category": "clinico-geral"
}
```

### Response esperada

```json
{
  "success": true,
  "message": "Pessoa adicionada à fila com sucesso.",
  "data": {
    "entry": {
      "ticket": "A001",
      "person_name": "Maria da Silva",
      "unit_id": "default",
      "priority": false,
      "category": "clinico-geral",
      "status": "waiting",
      "position_token": "TOKEN_GERADO",
      "position_path": "/api/v1/position/TOKEN_GERADO",
      "created_at": "2026-03-21T00:00:00+00:00",
      "called_at": null,
      "finished_at": null
    },
    "position": {
      "token": "TOKEN_GERADO",
      "unit_id": "default",
      "ticket": "A001",
      "status": "waiting",
      "position": 1,
      "people_ahead": 0,
      "current_ticket": null,
      "position_path": "/api/v1/position/TOKEN_GERADO"
    },
    "queue": {
      "unit_id": "default",
      "current_ticket": null,
      "current_entry": null,
      "last_called": null,
      "waiting_count": 1,
      "queue": [
        {
          "ticket": "A001",
          "person_name": "Maria da Silva",
          "priority": false,
          "category": "clinico-geral",
          "status": "waiting"
        }
      ]
    }
  }
}
```

### O que o frontend deve fazer

- guardar `data.entry.position_token`
- guardar `data.entry.position_path`
- atualizar a lista local da fila com `data.queue`
- se houver tela individual, iniciar acompanhamento por HTTP ou WebSocket com esse token

---

### 2) Painel da fila assina atualizações da unidade

### Conexão

```text
ws://127.0.0.1:8000/api/v1/ws
```

### Mensagem de subscribe

```json
{
  "type": "subscribe",
  "channel": "queue",
  "resource_id": "default"
}
```

### Respostas esperadas

#### a) confirmação da assinatura

```json
{
  "type": "subscribed",
  "channel": "queue",
  "resource_id": "default",
  "timestamp": "2026-03-21T00:00:00+00:00",
  "data": {
    "ok": true
  }
}
```

#### b) snapshot inicial da fila

```json
{
  "type": "queue.snapshot",
  "channel": "queue",
  "resource_id": "default",
  "timestamp": "2026-03-21T00:00:00+00:00",
  "data": {
    "unit_id": "default",
    "current_ticket": null,
    "current_entry": null,
    "last_called": null,
    "waiting_count": 1,
    "queue": [
      {
        "ticket": "A001",
        "person_name": "Maria da Silva",
        "priority": false,
        "category": "clinico-geral",
        "status": "waiting"
      }
    ]
  }
}
```

### Quando esse painel recebe novas mensagens

Sempre que houver:

- nova senha criada
- próxima senha chamada
- atendimento finalizado

---

### 3) Tela do paciente assina a posição da senha

### Mensagem de subscribe

```json
{
  "type": "subscribe",
  "channel": "position",
  "resource_id": "TOKEN_GERADO"
}
```

### Respostas esperadas

#### a) confirmação

```json
{
  "type": "subscribed",
  "channel": "position",
  "resource_id": "TOKEN_GERADO",
  "timestamp": "2026-03-21T00:00:00+00:00",
  "data": {
    "ok": true
  }
}
```

#### b) snapshot inicial da posição

```json
{
  "type": "position.snapshot",
  "channel": "position",
  "resource_id": "TOKEN_GERADO",
  "timestamp": "2026-03-21T00:00:00+00:00",
  "data": {
    "token": "TOKEN_GERADO",
    "unit_id": "default",
    "ticket": "A001",
    "status": "waiting",
    "position": 1,
    "people_ahead": 0,
    "current_ticket": null,
    "position_path": "/api/v1/position/TOKEN_GERADO"
  }
}
```

### Observação

Se o token não existir, o frontend deve tratar erro `POSITION_NOT_FOUND`.

---

### 4) Operador chama a próxima senha

### Request

```http
POST /api/v1/queue/call-next
Content-Type: application/json
```

```json
{
  "unit_id": "default"
}
```

### Response resumida

```json
{
  "success": true,
  "message": "Próxima senha chamada com sucesso.",
  "data": {
    "entry": {
      "ticket": "A001",
      "status": "called",
      "position_token": "TOKEN_GERADO",
      "called_at": "2026-03-21T00:05:00+00:00"
    },
    "queue": {
      "unit_id": "default",
      "current_ticket": "A001",
      "last_called": "A001",
      "waiting_count": 0,
      "queue": []
    }
  }
}
```

### Efeito em tempo real

Depois dessa ação, o backend publica:

- `queue.snapshot` para quem assinou a fila da unidade
- `position.snapshot` para tokens inscritos daquela unidade

### Exemplo de `position.snapshot` após chamada

```json
{
  "type": "position.snapshot",
  "channel": "position",
  "resource_id": "TOKEN_GERADO",
  "data": {
    "token": "TOKEN_GERADO",
    "unit_id": "default",
    "ticket": "A001",
    "status": "called",
    "position": 0,
    "people_ahead": 0,
    "current_ticket": "A001",
    "position_path": "/api/v1/position/TOKEN_GERADO"
  }
}
```

---

### 5) Operador finaliza o atendimento atual

### Request

```http
POST /api/v1/queue/finish-current
Content-Type: application/json
```

```json
{
  "unit_id": "default"
}
```

### Response resumida

```json
{
  "success": true,
  "message": "Atendimento atual finalizado com sucesso.",
  "data": {
    "entry": {
      "ticket": "A001",
      "status": "finished",
      "position_token": "TOKEN_GERADO",
      "finished_at": "2026-03-21T00:10:00+00:00"
    },
    "queue": {
      "unit_id": "default",
      "current_ticket": null,
      "last_called": "A001",
      "waiting_count": 0,
      "queue": []
    }
  }
}
```

### Exemplo de `position.snapshot` após finalização

```json
{
  "type": "position.snapshot",
  "channel": "position",
  "resource_id": "TOKEN_GERADO",
  "data": {
    "token": "TOKEN_GERADO",
    "unit_id": "default",
    "ticket": "A001",
    "status": "finished",
    "position": null,
    "people_ahead": null,
    "current_ticket": null,
    "position_path": "/api/v1/position/TOKEN_GERADO"
  }
}
```

---

## Consulta HTTP de posição

Além do WebSocket, o frontend pode consultar sob demanda:

```http
GET /api/v1/position/TOKEN_GERADO
```

Resposta esperada:

```json
{
  "success": true,
  "message": "Posição consultada com sucesso.",
  "data": {
    "token": "TOKEN_GERADO",
    "unit_id": "default",
    "ticket": "A001",
    "status": "waiting",
    "position": 1,
    "people_ahead": 0,
    "current_ticket": null,
    "position_path": "/api/v1/position/TOKEN_GERADO"
  }
}
```

---

## Erros importantes para o frontend tratar

### `POSITION_NOT_FOUND`

Quando:

- o token consultado não existe
- o frontend tenta assinar um token inválido no WebSocket

### `QUEUE_EMPTY`

Quando:

- tentam chamar a próxima senha e não existe ninguém aguardando

### `QUEUE_CURRENT_IN_PROGRESS`

Quando:

- tentam chamar a próxima senha, mas já existe uma senha em atendimento

### `QUEUE_NO_CURRENT_ENTRY`

Quando:

- tentam finalizar atendimento, mas não existe senha atual em `called`

### `CONFIGURATION_ERROR`

Quando:

- `SUPABASE_URL` ou `SUPABASE_KEY` não estão configurados

---

## Exemplo simples em frontend

```ts
const socket = new WebSocket("ws://127.0.0.1:8000/api/v1/ws");

socket.addEventListener("open", () => {
  socket.send(
    JSON.stringify({
      type: "subscribe",
      channel: "queue",
      resource_id: "default",
    }),
  );
});

socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  if (message.type === "queue.snapshot") {
    console.log("fila atualizada", message.data);
  }

  if (message.type === "position.snapshot") {
    console.log("posição atualizada", message.data);
  }

  if (message.type === "error") {
    console.error(message.data);
  }
});
```

## Sugestão de uso no frontend

### Tela de operador

- usar HTTP para ações
- usar WebSocket `queue` para renderizar fila em tempo real

### Tela pública/painel

- usar apenas WebSocket `queue`
- renderizar `current_ticket`, `last_called` e lista de espera

### Tela individual da senha

- usar `position_token` retornado na criação
- preferir WebSocket `position`
- opcionalmente fazer fallback com `GET /position/{token}`
