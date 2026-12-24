# Horalis: desenho de alto nível

Retrato do sistema no HEAD, obtido por leitura do código. A aplicação não foi executada. O que a leitura não confirma começa com `Não confirmado:`. O histórico das escolhas está nas [ADRs](./adrs/README.md).

## 1. Objetivo técnico

Sistema de agendamento para clínicas, com várias clínicas na mesma instalação. A equipe da clínica usa um painel web para agenda, pacientes, profissionais, anexos e lista de espera. O paciente usa um app móvel, que consome uma API, para ver horários, marcar e cancelar. O sistema envia lembretes de consulta por WhatsApp ou SMS.

## 2. Arquitetura geral

Monólito Laravel 10 em PHP 8.2 ([ADR-001](./adrs/ADR-001-monolito-laravel-com-telas-em-blade.md)). A mesma imagem roda em três containers: web, worker e scheduler.

### Pessoas

| Pessoa | Relação | Protocolo | Evidência |
|---|---|---|---|
| Equipe da clínica (admin, recepção, profissional) | usa o painel por nginx | HTTP, sessão com cookie | `routes/web.php` |
| Paciente | usa o app móvel, que chama a API por nginx; recebe lembretes | HTTP/JSON com token Bearer; WhatsApp ou SMS | `routes/api.php` |

O app móvel fica fora deste repositório.

### Sistemas externos

| Sistema | Relação | Protocolo | Evidência |
|---|---|---|---|
| WhatsApp Cloud API (Meta) | o worker envia o lembrete | HTTPS/JSON | `app/Lembretes/Canais/WhatsAppCloud.php` |
| Twilio | o worker envia o SMS | HTTPS, formulário com autenticação básica | `app/Lembretes/Canais/SmsTwilio.php` |
| Sentry | recebe exceções não tratadas | HTTPS, sentry-laravel | `app/Exceptions/Handler.php` |

Os canais só chamam o provedor quando o driver configurado não é `log`; o padrão é `log`, que apenas registra a mensagem (`config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php`).

### Containers

| Container | Tecnologia | Responsabilidade | Relações (protocolo) | Evidência |
|---|---|---|---|---|
| nginx | nginx 1.27 | entrada HTTP e arquivos estáticos | app (FastCGI) | `docker/nginx/default.conf` |
| app | PHP 8.2 FPM, Laravel 10 | painel web e API | postgres (SQL), redis (RESP), s3 (API S3 sobre HTTP) | `docker/Dockerfile` |
| worker | `queue:work` sobre a mesma imagem | envio de lembretes | redis (RESP), postgres (SQL), WhatsApp e Twilio (HTTPS) | `docker-compose.yml` |
| scheduler | `schedule:work` sobre a mesma imagem | dispara o enfileiramento a cada 10 minutos | postgres (SQL), redis (RESP) | `app/Console/Kernel.php` |
| postgres | PostgreSQL 16 ([ADR-002](./adrs/ADR-002-postgresql-como-banco-de-dados.md)) | dados | acessado por app, worker e scheduler | `docker-compose.yml` |
| redis | Redis 7.2 | fila, sessão e cache | acessado por app, worker e scheduler | `config/database.php` |
| s3 | armazenamento de objetos com API S3 | anexos | acessado pelo app; o navegador baixa por URL pré-assinada (HTTP) | `config/filesystems.php` |

No ambiente do `docker-compose.yml`, o serviço s3 é o S3Mock, que substitui localmente o Amazon S3.

Não confirmado: a produção roda na AWS, com RDS, ElastiCache, S3 e duas instâncias atrás de um balanceador. Os rastros e a [ADR-009](./adrs/ADR-009-migracao-da-vps-para-a-aws.md) citam essa topologia, e o repositório não tem infraestrutura como código. O motivo da ida para a AWS é `Needs Input`.

## 3. Componentes

Componentes do container app. O worker e o scheduler executam o mesmo código.

| Componente | Tecnologia | Responsabilidade | Evidência |
|---|---|---|---|
| Painel web | controllers Laravel e Blade | telas da clínica | `app/Http/Controllers/AgendaController.php` |
| API v1 do paciente | REST/JSON, Sanctum | horários e agendamentos do paciente ([ADR-007](./adrs/ADR-007-api-rest-versionada-na-url.md), [ADR-008](./adrs/ADR-008-tokens-opacos-do-sanctum-para-o-app.md)) | `app/Http/Controllers/Api/V1/AgendamentoController.php` |
| Tenancy | middleware e escopo global do Eloquent | isolar os dados por clínica ([ADR-013](./adrs/ADR-013-schema-unico-com-coluna-tenant-id.md)) | `app/Tenancy/TenantScope.php` |
| Disponibilidade | serviço PHP | calcular horários livres para painel e API | `app/Agenda/Disponibilidade.php` |
| Lembretes | comando, job e canais | enfileirar e enviar ([ADR-004](./adrs/ADR-004-fila-redis-com-worker-dedicado.md), [ADR-005](./adrs/ADR-005-canais-de-lembrete-atras-de-uma-interface.md)) | `app/Lembretes/FabricaDeCanais.php` |
| Anexos | Flysystem sobre S3 | gravar e entregar arquivos ([ADR-010](./adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) | `app/Anexos/ArmazenamentoAnexos.php` |
| Eventos de status e lista de espera | eventos Laravel síncronos | registrar a mudança de status e marcar o aviso da lista de espera | `app/Listeners/AvisarListaEspera.php` |
| Criptografia de dados do paciente | cast `encrypted` e HMAC-SHA256 | proteger CPF e notas ([ADR-012](./adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)) | `app/Criptografia/HashCpf.php` |
| Relatório de faltas | comando de console | taxa de faltas | `app/Console/Commands/RelatorioFaltas.php` |

## 4. Fluxo de requisição

### Marcação pelo app

1. O app pede um token em `POST /api/v1/auth/token` com e-mail, senha e o identificador da clínica.
2. Nas demais chamadas, o nginx repassa a requisição ao app, o Sanctum valida o token e o middleware de tenant define a clínica a partir do paciente autenticado.
3. Ao marcar, o controller abre uma transação, bloqueia o registro do profissional, confere a disponibilidade e grava. Conflito de horário responde 409; horário fora da agenda responde 422.

### Marcação pelo painel

O usuário autentica por sessão, o middleware define a clínica e o controller usa o mesmo serviço de disponibilidade para validar e gravar.

### Lembrete

1. O scheduler executa `lembretes:enfileirar` a cada 10 minutos, sem sobreposição.
2. Para cada clínica, o comando usa o horário no fuso dela e seleciona os agendamentos ativos das próximas 24 horas sem lembrete enviado. Uma trava no cache evita despacho repetido por uma hora.
3. O worker consome a fila `notificacoes` e tenta WhatsApp para quem marcou o aceite; sem aceite ou com falha, envia SMS ([ADR-014](./adrs/ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md), [ADR-006](./adrs/ADR-006-sms-via-twilio-como-canal-de-lembrete.md), [ADR-015](./adrs/ADR-015-whatsapp-pela-cloud-api-da-meta-sem-bsp.md)).
4. O job marca o agendamento como lembrado. Em falha, há até 3 tentativas com espera de 30, 120 e 300 segundos.

## 5. Modelo de dados

Um banco, um schema, com a clínica identificada por `tenant_id` nas tabelas dela.

| Grupo | Tabelas | Observações |
|---|---|---|
| Clínicas e usuários | `tenants`, `users`, `password_resets` | usuário tem papel admin, recepção ou profissional |
| Agenda | `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `agendamentos`, `lista_espera` | status do agendamento: agendado, confirmado, cancelado, faltou, realizado; notas clínicas criptografadas |
| Pacientes e anexos | `pacientes`, `anexos` | CPF criptografado e `cpf_hash` para busca; o arquivo fica no armazenamento de objetos |
| Infraestrutura | `personal_access_tokens`, `failed_jobs` | tokens do app e jobs que falharam |

As definições estão em `database/migrations/` e os modelos em `app/Models/`.

## 6. Interfaces públicas

| Interface | Operações | Autenticação |
|---|---|---|
| API (`routes/api.php`) | `POST /api/v1/auth/token`; `GET /api/v1/horarios`; `GET` e `POST /api/v1/agendamentos`; `DELETE /api/v1/agendamentos/{id}` | Bearer, exceto na emissão do token |
| Painel (`routes/web.php`) | `/login`, `/logout`, `/agenda`, `/agendamentos`, anexos, `/pacientes`, `/profissionais`, `/lista-espera` | sessão |
| Saúde | `GET /health` | nenhuma; resposta fixa |
| Console (`app/Console/Commands/`) | `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` | acesso ao servidor |

## 7. Escalabilidade

- A sessão fica no Redis ([ADR-011](./adrs/ADR-011-sessoes-no-redis.md)) e os anexos no armazenamento de objetos ([ADR-010](./adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)), o que permite mais de uma instância do app.
- O envio de lembretes é assíncrono, em fila, com worker separado ([ADR-004](./adrs/ADR-004-fila-redis-com-worker-dedicado.md)).
- Uma migration roda uma única vez para todas as clínicas ([ADR-013](./adrs/ADR-013-schema-unico-com-coluna-tenant-id.md)).

## 8. Segurança

- Isolamento lógico por escopo global de clínica ([ADR-013](./adrs/ADR-013-schema-unico-com-coluna-tenant-id.md)).
- CPF e notas clínicas criptografados pela aplicação; busca por CPF por hash com chave ([ADR-012](./adrs/ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)).
- App autenticado por token opaco do Sanctum ([ADR-008](./adrs/ADR-008-tokens-opacos-do-sanctum-para-o-app.md)); painel por sessão com proteção CSRF.
- Limite de 60 requisições por minuto na API.
- Anexos aceitos: PDF, JPG, JPEG, PNG e TXT, até 10 MB, entregues por URL temporária.

## 9. Observabilidade

- Exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php`).
- O exemplo de ambiente manda os logs para `stderr` (`.env.example`).
- `GET /health` responde um valor fixo, sem consultar banco ou Redis.
- Jobs que esgotam as tentativas ficam em `failed_jobs`.

## 10. Riscos

| Risco | Evidência |
|---|---|
| Uma consulta que não passe pelo escopo global pode trazer dados de outra clínica | `app/Tenancy/TenantScope.php` |
| Jobs e comandos rodam sem clínica no contexto, e o escopo global não filtra; a ata de 2022 previa a clínica no payload dos jobs | `app/Jobs/EnviarLembreteAgendamento.php`, `contexto/atas/2022-05-20-reuniao-tenancy.md` |
| A lista de proxies confiáveis está vazia: atrás de um balanceador, IP e protocolo originais não são reconhecidos. O ajuste de 2021 foi desfeito no upgrade de 2023 | `app/Http/Middleware/TrustProxies.php` |
| Não há políticas de autorização por papel: qualquer usuário autenticado da clínica alcança as mesmas telas | `app/Providers/AuthServiceProvider.php` |
| O login do painel não tem limite de tentativas | `app/Http/Controllers/Auth/LoginController.php` |
| Tokens do app não expiram | `config/sanctum.php` |
| CORS aceita qualquer origem | `config/cors.php` |
| O driver `log` grava telefone e texto da mensagem no log | `app/Lembretes/Canais/LogCanal.php` |
| O exemplo de ambiente traz chaves fixas de desenvolvimento | `.env.example` |
| A marcação pelo painel não usa a transação com bloqueio que a API usa, o que admite marcação dupla no mesmo horário | `app/Http/Controllers/AgendamentoController.php` |
| A lista de espera só marca o aviso e registra em log: nenhuma mensagem chega ao paciente | `app/Listeners/AvisarListaEspera.php` |
| Paciente sem telefone não recebe lembrete. O canal de e-mail foi removido ([ADR-016](./adrs/ADR-016-remocao-do-canal-de-e-mail.md), motivo `Needs Input`), e a configuração de e-mail continua no repositório | `config/lembretes.php`, `config/mail.php` |
| O aceite de WhatsApp é registrado pelo painel; a API não tem rota para isso | `routes/api.php` |
| O comando de conversão de dados antigos continua disponível | `app/Console/Commands/CriptografarDadosPacientes.php` |
| `docs/ARQUITETURA.md` descreve o sistema de 2019 e não vale como retrato atual | `docs/ARQUITETURA.md` |
