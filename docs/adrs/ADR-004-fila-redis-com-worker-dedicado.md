# ADR-004: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - relates to [ADR-009: Hospedar a produção na AWS no lugar da VPS](./ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

O lembrete era enviado de forma síncrona por um comando no cron, a cada 10 minutos. Com o crescimento, uma execução chegou a levar 14 minutos; a seguinte começava antes e pegava os mesmos agendamentos, e pacientes receberam o lembrete duas ou três vezes.

## Opções consideradas

- Apenas impedir a sobreposição do comando. Descartada como solução única porque resolveria a duplicação, mas os lembretes atrasariam.
- Fila com driver database. Descartada pelo polling e pelos locks no Postgres, que já ficava apertado na VPS, e pela dúvida sobre em qual schema ficaria a tabela.
- Fila no Amazon SQS. Descartada porque o time não usava AWS e não queria abrir conta só para ter fila.
- Fila no Redis com worker dedicado (adotada).

## Decisão

Usar Redis como fila, com um worker em contêiner separado. O comando passa a só selecionar os lembretes e despachar um job por lembrete na fila de notificações, com uma trava no cache contra despacho duplicado.

## Consequências

### Positivas

- O comando de enfileiramento passou a rodar em 3 segundos.
- No dia seguinte ao deploy não houve reclamação de duplicidade.

### Negativas

- Passaram a existir um Redis e um worker para manter.
- Os tempos de job e de worker precisam ser coerentes: em março de 2024, um worker com timeout menor que o do job matava o envio e o repetia.

## Evidências

### Commits

- `e4cf1d5` (2020-02-12): adiciona redis e worker ao compose
- `2fb26b9` (2020-02-13): cria o job de envio
- `d79772d` (2020-02-17): troca o envio direto pelo enfileiramento
- `8142e75` (2020-02-27): evita lembrete duplicado na fila

### Arquivos

- `app/Jobs/EnviarLembreteAgendamento.php`: job da fila de notificações
- `app/Console/Commands/EnfileirarLembretes.php`: seleção e despacho
- `docker-compose.yml`: serviços redis e worker

### Rastros

- `contexto/slack/arquitetura.md` (2020-02-12): opções avaliadas e decisão
- `contexto/slack/arquitetura.md` (2024-03-12): jobs presos e repetidos por timeout
