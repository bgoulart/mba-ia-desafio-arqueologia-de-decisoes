> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# Índice de ADRs potenciais

Rascunho gerado em 2026-12-24. Fontes: código, histórico até 683762f, contexto/, docs/ARQUITETURA.md, docs/postmortems/.

## Critério de pontuação

Base 75 para infraestrutura, framework, API e decisões críticas ao domínio (isolamento, privacidade, autenticação, mensagens). Sem essa base, o máximo seria 75 e nenhuma decisão de domínio chegaria à prioridade alta; por isso o critério foi aplicado por julgamento. 100 ou mais: must-document; 75 a 99: consider. Os valores são estimativas.

## Progresso

| Módulo | Data | Deve documentar | Considerar |
|---|---|---|---|
| BASE - Aplicação base e painel | 2026-12-24 | 1 | 0 |
| TENANCY - Multi-clínica | 2026-12-24 | 2 | 1 |
| DADOS - Persistência e privacidade | 2026-12-24 | 2 | 0 |
| AGENDA - Agenda e agendamentos | 2026-12-24 | 0 | 1 |
| API - API do paciente | 2026-12-24 | 2 | 0 |
| LEMBRETES - Lembretes | 2026-12-24 | 3 | 0 |
| ANEXOS - Anexos | 2026-12-24 | 1 | 0 |
| INFRA - Infraestrutura e execução | 2026-12-24 | 1 | 1 |

Módulos pendentes: nenhum. BASE cobre o painel.

## Prioridade alta (must-document)

| ID | Data | Módulo | Título | Categoria | Arquivo |
|---|---|---|---|---|---|
| C01 | 2019-04-02 | BASE | Monólito Laravel com telas renderizadas no servidor (Blade) | Arquitetura / Tecnologia | [abrir](./potential-adrs/must-document/BASE/monolito-laravel-com-blade.md) |
| C02 | 2019-04-02 | DADOS | PostgreSQL como banco de dados do sistema | Tecnologia | [abrir](./potential-adrs/must-document/DADOS/postgresql-como-banco-de-dados.md) |
| C03 | 2019-04-02 | TENANCY | Isolamento entre clínicas com um schema do PostgreSQL por clínica | Arquitetura / Segurança | [abrir](./potential-adrs/must-document/TENANCY/isolamento-por-schema-por-clinica.md) |
| C04 | 2020-02-12 | LEMBRETES | Envio assíncrono de lembretes por fila no Redis com worker dedicado | Arquitetura / Desempenho | [abrir](./potential-adrs/must-document/LEMBRETES/lembretes-assincronos-em-fila-redis.md) |
| C05 | 2020-03-10 | LEMBRETES | Lembretes por SMS (Twilio) atrás da interface CanalLembrete | Arquitetura / Integração | [abrir](./potential-adrs/must-document/LEMBRETES/lembretes-por-sms-atras-de-interface-de-canal.md) |
| C06 | 2021-02-17 | API | API REST versionada na URL (/api/v1) no mesmo monólito para o app do paciente | Arquitetura | [abrir](./potential-adrs/must-document/API/api-rest-versionada-na-url.md) |
| C07 | 2021-02-17 | API | Autenticação do app com tokens opacos do Laravel Sanctum, um por dispositivo | Segurança | [abrir](./potential-adrs/must-document/API/autenticacao-do-app-com-sanctum.md) |
| C08 | 2021-06-07 | INFRA | Hospedagem na AWS com serviços gerenciados no lugar da VPS única | Arquitetura / Infraestrutura | [abrir](./potential-adrs/must-document/INFRA/migracao-da-vps-para-servicos-gerenciados-aws.md) |
| C09 | 2021-08-10 | ANEXOS | Anexos em S3 com download por URL pré-assinada | Arquitetura / Segurança | [abrir](./potential-adrs/must-document/ANEXOS/anexos-no-s3-com-url-pre-assinada.md) |
| C11 | 2022-05-03 | DADOS | Criptografia em nível de campo de CPF e notas clínicas, com hash HMAC para busca | Segurança | [abrir](./potential-adrs/must-document/DADOS/criptografia-de-cpf-e-notas-clinicas.md) |
| C12 | 2022-05-20 | TENANCY | Schema único com coluna tenant_id e escopo global na aplicação | Arquitetura | [abrir](./potential-adrs/must-document/TENANCY/schema-unico-com-tenant-id.md) |
| C15 | 2023-09-12 | LEMBRETES | WhatsApp (Cloud API da Meta) como canal principal com fallback para SMS | Arquitetura / Integração | [abrir](./potential-adrs/must-document/LEMBRETES/whatsapp-principal-com-fallback-para-sms.md) |

## Prioridade média (consider)

| ID | Data | Módulo | Título | Categoria | Arquivo |
|---|---|---|---|---|---|
| C10 | 2021-08-10 | INFRA | Sessões do painel no Redis em vez de arquivo | Arquitetura | [abrir](./potential-adrs/consider/INFRA/sessoes-no-redis.md) |
| C13 | 2022-07-12 | TENANCY | Na API, a clínica é identificada pelo dono do token e não por cabeçalho do cliente | Segurança | [abrir](./potential-adrs/consider/TENANCY/clinica-da-api-identificada-pelo-token.md) |
| C14 | 2022-10-04 | AGENDA | Efeitos colaterais de mudança de status via evento de domínio e listeners | Arquitetura | [abrir](./potential-adrs/consider/AGENDA/evento-de-mudanca-de-status-do-agendamento.md) |

## Relações propostas

- C12 supersedes C03
- C12 depends on C11
- C15 amends C05 e depends on C05
- C13 amends C07
- C09 depends on C08
- relates to: C01-C06, C06-C07, C04-C05, C04-C10, C09-C10, C13-C12

## Avaliados e descartados

| Candidato | Evidência | Por que ficou de fora (3 Es) |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch (PoC revertida) | a08461f, 0494bd3, 8629f57, a9de541, 307e564, c99efbb; contexto/slack/arquitetura.md e geral.md (2023-05-09 a 2023-06-07) | Não é estável: experimento de prazo combinado (duas semanas), integralmente revertido. |
| Serviço App\Agenda\Disponibilidade | e3b2252, a09664a, 8cd4f7d | Refatoração interna para reaproveitar regra; não altera estrutura nem integrações. |
| Timeout, tries e backoff dos jobs | 83763e2; Slack 2024-03-12 | Ajuste de configuração; não é estrutural. Consolidado em C04. |
| Remoção do código do canal de e-mail | 5b4aca3 | Limpeza de código já fora da cadeia desde 16d93d2; consolidada em C05 e C15. |
| Upgrades de Laravel, PHP, Postgres, Redis e dependências | 5f57d55, 2069974, 9cae2ef, 40d1dc9, 3962b4f, c83bd4a, 989d7cc | Manutenção de versão; não muda a estrutura. |
| Troca de php-cs-fixer por Pint | d179407, 97ab0bf; Slack 2023-01-10 | Estilo de código; não é estrutural. |
| Sentry para erros | 2bc64ae, 4e03756; postmortem | Ferramenta plugada por SDK, troca barata e localizada; nenhuma fonte registra decisão. Deve aparecer no HLD. |
| Ambiente de desenvolvimento (entrypoint, S3Mock, Mailhog, gzip, banco de testes) | eff7ee9, 23ac85a, 9ca4b39, 239b90b, 5bedfc9, 989d7cc | Não é estrutural para o sistema em produção e é trocado com frequência. |
| Correção de fuso nos lembretes e horários | 81c9949, a00525b; Slack 2022-11-08 | Correção de bug. A convenção de horário local sem fuso no banco deve ir aos riscos do HLD. |
| Funcionalidades de negócio (lista de espera, teleconsulta, convênio, feriados, status, relatório de faltas, reagendamento) | 7af58ab, e28ebbc, bc6e413, 20ed8e7, fc66a73, c9c0c54, 09c6423 | Modelagem e regras de negócio; não são decisões de arquitetura. |
| GraphQL para o app e agenda como microsserviço | docs/ARQUITETURA.md (fd9a487, dd800dc) | Planos nunca implementados; não há decisão evidente. O GraphQL é tratado como alternativa em aberto em C06. |
| Janela e congelamento de deploy | postmortem; Slack (2020-02-14, 2024-12-13) | Processo de equipe, não arquitetura do sistema. |

## Resumo

- Prioridade alta: 12
- Prioridade média: 3
- Total: 15
- Descartados: 12
- Módulos analisados: 8 de 8
