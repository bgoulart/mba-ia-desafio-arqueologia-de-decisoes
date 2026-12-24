# Decisões de arquitetura da Horalis

Porta de entrada das ADRs, reconstruídas a partir do código, do histórico do git e dos rastros. O retrato do sistema atual está no [HLD](../HLD.md) e nos diagramas [C4](../c4/).

## Linha do tempo

| Nº | Título | Status | Data | Link |
|---|---|---|---|---|
| 001 | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-02 | [ADR-001](./ADR-001-monolito-laravel-com-telas-em-blade.md) |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 | [ADR-002](./ADR-002-postgresql-como-banco-de-dados.md) |
| 003 | Isolar cada clínica em um schema próprio | Superseded | 2019-04-02 | [ADR-003](./ADR-003-isolamento-de-clinicas-por-schema.md) |
| 004 | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-004](./ADR-004-fila-redis-com-worker-dedicado.md) |
| 005 | Canais de lembrete atrás de uma interface | Accepted | 2020-03-10 | [ADR-005](./ADR-005-canais-de-lembrete-atras-de-uma-interface.md) |
| 006 | SMS via Twilio como canal de lembrete | Accepted | 2020-03-10 | [ADR-006](./ADR-006-sms-via-twilio-como-canal-de-lembrete.md) |
| 007 | API REST versionada na URL para o app do paciente | Accepted | 2021-02-17 | [ADR-007](./ADR-007-api-rest-versionada-na-url.md) |
| 008 | Tokens opacos do Sanctum para autenticar o app | Accepted | 2021-02-17 | [ADR-008](./ADR-008-tokens-opacos-do-sanctum-para-o-app.md) |
| 009 | Hospedar a produção na AWS no lugar da VPS | Accepted | 2021-06-07 | [ADR-009](./ADR-009-migracao-da-vps-para-a-aws.md) |
| 010 | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 | [ADR-010](./ADR-010-anexos-no-s3-com-url-pre-assinada.md) |
| 011 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-011](./ADR-011-sessoes-no-redis.md) |
| 012 | Criptografar CPF e notas clínicas por campo | Accepted | 2022-05-04 | [ADR-012](./ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md) |
| 013 | Schema único com coluna de clínica e escopo global | Accepted | 2022-05-20 | [ADR-013](./ADR-013-schema-unico-com-coluna-tenant-id.md) |
| 014 | WhatsApp como canal principal, com SMS de fallback | Accepted | 2023-09-12 | [ADR-014](./ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md) |
| 015 | Integrar o WhatsApp direto pela Cloud API da Meta | Accepted | 2023-09-12 | [ADR-015](./ADR-015-whatsapp-pela-cloud-api-da-meta-sem-bsp.md) |
| 016 | Retirar o e-mail dos canais de lembrete | Accepted | 2023-12-05 | [ADR-016](./ADR-016-remocao-do-canal-de-e-mail.md) |

## Relações

Cada seta sai da ADR que declara a relação. Para os pares, a seta mostra um só sentido: supersedes, amends ou relates to.

```mermaid
graph LR
  A001["ADR-001: Monólito Laravel com telas renderizadas em Blade"]
  A002["ADR-002: PostgreSQL como banco de dados"]
  A003["ADR-003: Isolar cada clínica em um schema próprio"]
  A004["ADR-004: Fila no Redis com worker dedicado para os lembretes"]
  A005["ADR-005: Canais de lembrete atrás de uma interface"]
  A006["ADR-006: SMS via Twilio como canal de lembrete"]
  A007["ADR-007: API REST versionada na URL para o app do paciente"]
  A008["ADR-008: Tokens opacos do Sanctum para autenticar o app"]
  A009["ADR-009: Hospedar a produção na AWS no lugar da VPS"]
  A010["ADR-010: Anexos no S3 com URL pré-assinada"]
  A011["ADR-011: Sessões do painel no Redis"]
  A012["ADR-012: Criptografar CPF e notas clínicas por campo"]
  A013["ADR-013: Schema único com coluna de clínica e escopo global"]
  A014["ADR-014: WhatsApp como canal principal, com SMS de fallback"]
  A015["ADR-015: Integrar o WhatsApp direto pela Cloud API da Meta"]
  A016["ADR-016: Retirar o e-mail dos canais de lembrete"]
  A001 ---|relates to| A007
  A004 ---|relates to| A009
  A005 ---|relates to| A016
  A006 -->|depends on| A005
  A007 ---|relates to| A008
  A008 ---|relates to| A013
  A010 -->|depends on| A009
  A010 ---|relates to| A011
  A011 -->|depends on| A004
  A013 -->|supersedes| A003
  A013 -->|depends on| A012
  A014 -->|amends| A006
  A014 -->|depends on| A005
  A014 ---|relates to| A016
  A015 -->|depends on| A014
```

## Candidatos avaliados que não viraram ADR

Regra dos 3 Es: a decisão precisa ser estrutural, evidente e estável. A avaliação completa está na [triagem](./triagem/triagem-de-candidatos.md).

| Candidato | Evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|---|
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `8629f57`, `c99efbb`, `contexto/slack/geral.md` | sim: acrescentaria um serviço | sim: há commits e reverts | não: foi uma prova de conceito de duas semanas, revertida | Experimento revertido: nunca foi estável. A busca por nome voltou a ser a do banco. |
| Upgrades de versão de PHP e Laravel | `40d1dc9`, `9cae2ef`, `contexto/slack/arquitetura.md` | não: não muda componentes nem contratos | sim: há commits de upgrade | sim: o framework permanece | Manutenção da escolha já registrada no monólito; a própria equipe descreveu como só dependência. |
| Trocar php-cs-fixer pelo Pint | `d179407`, `97ab0bf`, `contexto/slack/geral.md` | não: formata o código, sem efeito na arquitetura | sim: há commit e configuração | sim: segue em uso | Ferramenta de estilo não é decisão estrutural. |
| API GraphQL e agenda em microsserviço, previstas em 2019 | `dd800dc`, `docs/ARQUITETURA.md` | sim: mudariam a arquitetura | não: não há nenhum código | não: nunca foram adotadas | Eram próximos passos de um documento, não decisões implementadas. O abandono do GraphQL está na ADR da API REST. |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`, `contexto/slack/arquitetura.md` | não: é ajuste de configuração de um job | sim: há commit | sim: segue em uso | Detalhe de configuração; o efeito aparece nas consequências da ADR da fila. |
| Comparar o horário do lembrete no fuso da clínica | `81c9949`, `contexto/slack/geral.md` | não: correção local de um comando | sim: há commit | sim: segue em uso | Correção de defeito, não uma escolha entre alternativas arquiteturais. |
| Deploy com migration fora do horário comercial | `a3612e0`, `docs/postmortems/2022-04-12-deploy-travado.md` | não: é processo de operação, sem efeito no sistema | não: não há nada no repositório que o mostre | não: era ação imediata do postmortem, ligada ao modelo antigo | Regra de processo. |
| Monitoramento de erros com Sentry | `2bc64ae`, `4e03756`, `docs/postmortems/2022-04-12-deploy-travado.md` | não: ferramenta acoplada em um ponto do tratamento de erros | sim: há dependência e configuração | sim: em uso desde 2019 | Trocar a ferramenta não altera a estrutura; aparece no HLD como integração. |
| Extrair a disponibilidade para um serviço | `e3b2252`, `8cd4f7d`, `contexto/slack/arquitetura.md` | não: refatoração interna de um módulo | sim: há commit | sim: segue em uso | Implementação local, sem novo componente implantável nem contrato externo. |
| Identificar a clínica da API por cabeçalho após a unificação | `827b1b7`, `9356b12` | não: trecho de um middleware | sim: há commit | não: durou duas semanas e foi corrigido | Estado transitório corrigido como defeito. |
| Evento de mudança de status do agendamento com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | não: eventos síncronos dentro do monólito, sem componente nem contrato novo | sim: há evento e listeners no código | sim: em uso desde 2022 | Organização interna do código; nenhum rastro registra discussão. O efeito na lista de espera aparece no HLD. |
