# Retrato do HEAD

### HEAD-PESSOA-01: Equipe da clínica (admin, recepção, profissional)
- estado: provado
- tecnologia: navegador, HTTP
- caminhos: `app/Models/User.php`, `routes/web.php`
- relacoes: HEAD-CONT-01 por HTTP

### HEAD-PESSOA-02: Paciente
- estado: provado
- tecnologia: app móvel (fora do repositório)
- caminhos: `app/Models/Paciente.php`, `routes/api.php`
- relacoes: HEAD-CONT-01 por HTTP/JSON; recebe HEAD-INT-01 e HEAD-INT-02

### HEAD-CONT-01: nginx
- estado: provado
- tecnologia: nginx 1.27
- caminhos: `docker-compose.yml`, `docker/nginx/default.conf`
- relacoes: HEAD-CONT-02 por FastCGI

### HEAD-CONT-02: app
- estado: provado
- tecnologia: PHP 8.2 FPM, Laravel 10
- caminhos: `docker-compose.yml`, `docker/Dockerfile`
- relacoes: HEAD-CONT-05 por SQL, HEAD-CONT-06 por RESP, HEAD-CONT-07 por API S3

### HEAD-CONT-03: worker
- estado: provado
- tecnologia: php artisan queue:work redis
- caminhos: `docker-compose.yml`
- relacoes: HEAD-CONT-06 por RESP, HEAD-CONT-05 por SQL, HEAD-INT-01 e HEAD-INT-02 por HTTPS

### HEAD-CONT-04: scheduler
- estado: provado
- tecnologia: php artisan schedule:work
- caminhos: `docker-compose.yml`, `app/Console/Kernel.php`
- relacoes: HEAD-CONT-05 por SQL, HEAD-CONT-06 por RESP

### HEAD-CONT-05: postgres
- estado: provado
- tecnologia: PostgreSQL 16
- caminhos: `docker-compose.yml`
- relacoes: acessado por app, worker e scheduler

### HEAD-CONT-06: redis
- estado: provado
- tecnologia: Redis 7.2: fila, sessão, cache
- caminhos: `docker-compose.yml`, `config/session.php`
- relacoes: acessado por app, worker e scheduler

### HEAD-CONT-07: s3 (armazenamento de objetos)
- estado: provado
- tecnologia: S3; S3Mock no desenvolvimento
- caminhos: `docker-compose.yml`, `config/filesystems.php`
- relacoes: acessado pelo app e pelo navegador por URL pré-assinada

### HEAD-INT-01: WhatsApp Cloud API (Meta)
- estado: provado
- tecnologia: HTTPS/JSON
- caminhos: `app/Lembretes/Canais/WhatsAppCloud.php`
- relacoes: chamada por HEAD-CONT-03

### HEAD-INT-02: Twilio (SMS)
- estado: provado
- tecnologia: HTTPS, formulário com autenticação básica
- caminhos: `app/Lembretes/Canais/SmsTwilio.php`
- relacoes: chamada por HEAD-CONT-03

### HEAD-INT-03: Sentry
- estado: provado
- tecnologia: HTTPS, sentry-laravel
- caminhos: `app/Exceptions/Handler.php`, `config/sentry.php`
- relacoes: recebe erros de app, worker e scheduler

### HEAD-COMP-01: Painel web (controllers e views Blade)
- estado: provado
- tecnologia: Laravel, Blade
- caminhos: `app/Http/Controllers/AgendaController.php`, `resources/views/layouts/painel.blade.php`
- relacoes: usa HEAD-COMP-03 e HEAD-COMP-04

### HEAD-COMP-02: API v1 do paciente
- estado: provado
- tecnologia: REST/JSON, Sanctum
- caminhos: `app/Http/Controllers/Api/V1/AgendamentoController.php`, `routes/api.php`
- relacoes: usa HEAD-COMP-03 e HEAD-COMP-04

### HEAD-COMP-03: Tenancy
- estado: provado
- tecnologia: middleware e escopo global
- caminhos: `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`
- relacoes: filtra os modelos

### HEAD-COMP-04: Disponibilidade
- estado: provado
- tecnologia: serviço PHP
- caminhos: `app/Agenda/Disponibilidade.php`
- relacoes: usado pelo painel e pela API

### HEAD-COMP-05: Lembretes (comando, job, canais)
- estado: provado
- tecnologia: fila Redis
- caminhos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/FabricaDeCanais.php`
- relacoes: HEAD-INT-01 e HEAD-INT-02

### HEAD-COMP-06: Anexos
- estado: provado
- tecnologia: disco s3
- caminhos: `app/Anexos/ArmazenamentoAnexos.php`
- relacoes: HEAD-CONT-07

### HEAD-COMP-07: Eventos de status e lista de espera
- estado: provado
- tecnologia: eventos Laravel síncronos
- caminhos: `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/AvisarListaEspera.php`
- relacoes: disparados pelo painel e pela API

### HEAD-COMP-08: Criptografia de dados do paciente
- estado: provado
- tecnologia: cast encrypted e HMAC-SHA256
- caminhos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`
- relacoes: grava em HEAD-CONT-05

### HEAD-COMP-09: Relatório de faltas
- estado: provado
- tecnologia: comando de console
- caminhos: `app/Console/Commands/RelatorioFaltas.php`
- relacoes: lê HEAD-CONT-05

### HEAD-DADOS-01: Clínicas e usuários
- estado: provado
- tecnologia: tabelas tenants e users
- caminhos: `app/Models/Tenant.php`, `app/Models/User.php`
- relacoes: tenants 1:N users

### HEAD-DADOS-02: Agenda
- estado: provado
- tecnologia: profissionais, servicos, disponibilidades, bloqueios, agendamentos, lista_espera
- caminhos: `app/Models/Agendamento.php`, `app/Models/ListaEspera.php`
- relacoes: todas com tenant_id

### HEAD-DADOS-03: Pacientes e anexos
- estado: provado
- tecnologia: pacientes, anexos
- caminhos: `app/Models/Paciente.php`, `app/Models/Anexo.php`
- relacoes: todas com tenant_id

### HEAD-IF-01: Painel web
- estado: provado
- tecnologia: HTTP, sessão
- caminhos: `routes/web.php`
- relacoes: consumido por HEAD-PESSOA-01

### HEAD-IF-02: API /api/v1
- estado: provado
- tecnologia: HTTP/JSON, Bearer
- caminhos: `routes/api.php`
- relacoes: consumida por HEAD-PESSOA-02

### HEAD-IF-03: GET /health
- estado: provado
- tecnologia: HTTP/JSON
- caminhos: `routes/web.php`
- relacoes: sem autenticação

### HEAD-IF-04: Comandos de console
- estado: provado
- tecnologia: artisan
- caminhos: `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/EnfileirarLembretes.php`
- relacoes: operação

## Não confirmado pelo código

### HEAD-CONT-08: topologia de produção
- estado: lacuna
- tecnologia: não verificável no repositório
- caminhos: nenhum
- relacoes: os rastros citam RDS, ElastiCache, S3 e balanceador; o repositório não tem infraestrutura como código
