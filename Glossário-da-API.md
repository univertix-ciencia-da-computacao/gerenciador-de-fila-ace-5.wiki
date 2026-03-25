Este documento reúne os principais termos usados na API de fila para facilitar a leitura do back-end, da documentação e da integração do frontend.

---

## Visão rápida

### `ticket`
Senha visível da fila.

Exemplo:

```text
A001
```

É o identificador que normalmente aparece para operador, painel e paciente.

### `token`
Identificador técnico usado para consultar a posição de uma senha.

Exemplo:

```text
9f0f6d1b2c8a4f6f8a7d9e1c3b2a4d5e
```

Diferente do `ticket`, o `token` não é pensado para exibição pública principal; ele é usado para consulta e assinatura de posição.

> Resumo: **ticket é a senha exibida; token é o identificador técnico da consulta**.

---

## Identificadores principais

### `unit_id`
Identificador da unidade, posto ou fila.

Exemplo:

```json
{
  "unit_id": "default"
}
```

Serve para separar filas diferentes.

---

### `ticket`
Senha humana/visual da fila.

Exemplo:

```json
{
  "ticket": "A001"
}
```

Uso típico:
- exibir no painel
- informar qual senha está em atendimento
- mostrar a ordem da fila

---

### `ticket_sequence`
Número sequencial interno usado para ordenar e gerar a senha.

Exemplo conceitual:
- `1` → `A001`
- `2` → `A002`

Esse campo é mais importante para persistência e ordenação do que para o frontend.

---

### `token`
No contrato de posição, representa o token único associado à senha.

Exemplo:

```json
{
  "token": "TOKEN_GERADO"
}
```

Aparece principalmente em:
- `GET /position/{token}`
- `position.snapshot`

---

### `qr_token`
Nome interno usado na persistência para o token da senha.

Em geral:
- **banco/repository** usam `qr_token`
- **API pública de posição** usa `token`
- **dados da entry** podem expor `position_token`

Ou seja, são nomes relacionados ao mesmo identificador, mas em camadas diferentes.

---

### `position_token`
Nome público do token dentro do objeto `entry`.

Exemplo:

```json
{
  "position_token": "TOKEN_GERADO"
}
```

É o valor que o frontend deve guardar para depois:
- consultar `GET /position/{token}`
- assinar `channel = position` no WebSocket

---

### `position_path`
Caminho HTTP para consultar a posição da senha.

Exemplo:

```json
{
  "position_path": "/api/v1/position/TOKEN_GERADO"
}
```

É um campo de conveniência. Em muitos casos, o frontend poderia montar esse caminho a partir do `token`.

---

### `client_id`
Identificador da conexão WebSocket.

Exemplo:

```json
{
  "type": "connected",
  "data": {
    "client_id": "abc123"
  }
}
```

Serve para identificar a conexão aberta, não a senha nem o paciente.

---

### `resource_id`
Identificador genérico usado no WebSocket para dizer qual recurso está sendo observado.

Exemplos:
- no canal `queue`, costuma ser o `unit_id`
- no canal `position`, costuma ser o `token`

Exemplo:

```json
{
  "type": "subscribe",
  "channel": "queue",
  "resource_id": "default"
}
```

---

## Objetos de domínio

### `entry`
Representa uma senha específica na fila.

Exemplo típico:

```json
{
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
}
```

---

### `queue`
Representa o snapshot atual da fila de uma unidade.

Exemplo típico:

```json
{
  "unit_id": "default",
  "current_ticket": "A001",
  "current_entry": null,
  "last_called": "A001",
  "waiting_count": 3,
  "queue": []
}
```

---

### `position`
Representa o estado individual de uma senha em relação à fila.

Exemplo típico:

```json
{
  "token": "TOKEN_GERADO",
  "unit_id": "default",
  "ticket": "A001",
  "status": "waiting",
  "position": 2,
  "people_ahead": 1,
  "current_ticket": "A000",
  "position_path": "/api/v1/position/TOKEN_GERADO"
}
```

---

## Campos importantes da fila

### `current_ticket`
Senha atualmente em atendimento.

Exemplo:

```json
{
  "current_ticket": "A005"
}
```

Quando não existe atendimento em andamento, costuma ser `null`.

---

### `current_entry`
Objeto com os dados da senha atualmente em atendimento.

É mais detalhado que `current_ticket`.

Exemplo:

```json
{
  "current_entry": {
    "ticket": "A005",
    "person_name": "João",
    "priority": false,
    "category": "clinico-geral",
    "status": "called",
    "called_at": "2026-03-21T10:00:00+00:00"
  }
}
```

---

### `last_called`
Última senha chamada na fila.

Pode coincidir com `current_ticket` quando a senha chamada ainda está em atendimento.

---

### `waiting_count`
Quantidade de pessoas ainda aguardando atendimento na fila.

Exemplo:

```json
{
  "waiting_count": 4
}
```

---

### `queue` (lista)
Lista ordenada das senhas que ainda estão aguardando.

Cada item costuma trazer um resumo da entry.

---

## Campos importantes da posição

### `position`
Posição atual da senha na fila.

Regra prática:
- `1..n` → ainda aguardando
- `0` → já chamada / em atendimento
- `null` → não faz mais sentido calcular posição, normalmente após finalização

---

### `people_ahead`
Quantidade de pessoas na frente daquela senha.

Exemplo:
- `position = 1` → `people_ahead = 0`
- `position = 3` → `people_ahead = 2`

---

## Estados da senha

### `waiting`
A senha foi criada e está aguardando atendimento.

### `called`
A senha foi chamada e está em atendimento.

### `finished`
O atendimento daquela senha foi concluído.

> Dependendo da evolução do projeto, outros estados podem surgir no futuro, como cancelamento.

---

## Metadados de atendimento

### `priority`
Indica se a senha tem prioridade no atendimento.

Exemplo:

```json
{
  "priority": true
}
```

---

### `category`
Categoria opcional do atendimento.

Exemplo:

```json
{
  "category": "clinico-geral"
}
```

Pode ser usada para classificação de fila, filtros e regras futuras.

---

### `person_name`
Nome da pessoa associada à senha.

> Atenção: dependendo do tipo de tela, esse campo pode ser sensível para exibição pública.

---

### `created_at`
Data/hora em que a senha foi criada.

### `called_at`
Data/hora em que a senha foi chamada.

### `finished_at`
Data/hora em que o atendimento foi finalizado.

Esses campos ajudam em auditoria, ordenação e histórico.

---

## Termos de comunicação em tempo real

### `snapshot`
Estado completo de um recurso em um determinado momento.

No projeto, em vez de enviar apenas diffs ou eventos parciais, o backend tende a enviar snapshots completos para simplificar o consumo pelo frontend.

Exemplos:
- `queue.snapshot`
- `position.snapshot`

---

### `channel`
Canal lógico do WebSocket.

Atualmente os principais são:
- `queue`
- `position`
- `system`

---

### `queue.snapshot`
Mensagem WebSocket com o estado atual de uma fila/unidade.

---

### `position.snapshot`
Mensagem WebSocket com o estado atual de uma senha específica.

---

### `connected`
Mensagem inicial enviada pelo servidor quando a conexão WebSocket é aberta com sucesso.

---

### `subscribed`
Confirmação de que o cliente passou a observar um recurso.

---

### `unsubscribed`
Confirmação de que o cliente deixou de observar um recurso.

---

### `subscribe`
Mensagem enviada pelo cliente para começar a observar um recurso.

---

### `unsubscribe`
Mensagem enviada pelo cliente para parar de observar um recurso.

---

### `ping` / `pong`
Mensagens simples de verificação de conexão.

---

## Termos de persistência

### `queue_entries`
Tabela principal com o estado atual das senhas da fila.

É a estrutura mais próxima da “fonte da verdade” da fila.

---

### `queue_events`
Tabela de auditoria/histórico das ações realizadas.

Exemplos de eventos:
- criação de senha
- chamada de senha
- finalização de atendimento

---

### `qr_links`
Tabela de mapeamento entre token, unidade, ticket e caminho de consulta.

---

### `source of truth`
Expressão usada para indicar qual estrutura deve ser considerada a referência principal do estado.

No desenho atual do projeto, a ideia é que o Supabase — especialmente `queue_entries` — seja a fonte principal da verdade da fila.

---

## Diferenças que mais geram confusão

### `ticket` ≠ `token`

- `ticket` = senha visível, ex. `A001`
- `token` = identificador técnico de consulta

---

### `qr_token` ≈ `position_token` ≈ `token`

São nomes parecidos, mas usados em camadas diferentes:

- `qr_token` → nome interno/persistência
- `position_token` → nome exposto dentro de `entry`
- `token` → nome usado em `position`

Na prática, eles costumam se referir ao mesmo identificador base.

---

### `current_ticket` ≠ `last_called`

- `current_ticket` = quem está em atendimento agora
- `last_called` = última senha chamada

Às vezes os dois valores coincidem. Às vezes não.

---

## Exemplo rápido de fluxo com os termos

1. O operador cria uma pessoa na fila.
2. O backend gera um `ticket` como `A001`.
3. O backend gera um `token` técnico para consulta da posição.
4. A resposta da criação devolve a `entry` com `position_token`.
5. O painel pode assinar `queue` usando `unit_id` como `resource_id`.
6. A tela individual pode assinar `position` usando o `token` como `resource_id`.
7. Quando a senha é chamada, o status muda de `waiting` para `called`.
8. Quando o atendimento termina, o status muda para `finished`.

---

## Recomendação para o frontend

Ao integrar:

- trate `ticket` como valor de exibição
- trate `token`/`position_token` como identificador técnico
- prefira os nomes do contrato público da API, não os nomes internos do banco
- use `queue.snapshot` e `position.snapshot` como estado de tempo real
