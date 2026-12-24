> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# Mapeamento da arquitetura do código

Gerado em 2026-12-24. Base: código no commit 683762f, histórico até ele, contexto/, docs/ARQUITETURA.md e docs/postmortems/.

## Visão geral do projeto

Horalis: SaaS de agendamento para clínicas, desde 2019. Monólito PHP/Laravel com painel Blade para a equipe, API REST para o app do paciente e lembretes automáticos.

## Stack no HEAD

- PHP 8.2 (imagem php:8.2.34-fpm-bookworm), Laravel ^10.10, Sanctum ^3.3, predis, flysystem-s3, sentry-laravel ^4.1
- PostgreSQL 16, Redis 7.2 (fila, sessão, cache), S3 (S3Mock no desenvolvimento), nginx 1.27
- Externos: Meta WhatsApp Cloud API, Twilio, Sentry
- Containers do compose: nginx, app, worker, scheduler, postgres, redis, s3
- Produção: AWS (RDS, ElastiCache, S3, balanceador) conforme rastros; não há IaC nem pipeline no repositório

## Notas de contexto

Arquivos analisados: contexto/LEIA-ME.md, duas atas, um e-mail, dois canais do Slack, docs/ARQUITETURA.md e o postmortem de 2022-04-12.

Divergências entre documentação e código:

- docs/ARQUITETURA.md (julho de 2019) está desatualizado: schema por clínica, e-mail síncrono, anexos em disco, sessão em arquivo, VPS, mailhog, Laravel 5.8, GraphQL e microsserviço planejados.
- A ata de 2022-05-20 previa tenant_id no payload dos jobs; o job atual não o carrega.
- Motivo da unificação do banco diverge entre a ata (deploy) e o Slack #geral de 2023 (custo).
- O material está incompleto, segundo contexto/LEIA-ME.md.

## Módulos

### Índice

1. BASE - Aplicação base e painel: Estrutura do monólito Laravel, painel Blade, login da equipe.
2. TENANCY - Multi-clínica: Identificação da clínica e isolamento dos dados.
3. DADOS - Persistência e privacidade: Modelos, migrations, criptografia de campos.
4. AGENDA - Agenda e agendamentos: Disponibilidade, bloqueios, status, lista de espera.
5. API - API do paciente: API REST v1 consumida pelo app (app fora do repositório).
6. LEMBRETES - Lembretes: Enfileiramento e envio por WhatsApp e SMS.
7. ANEXOS - Anexos: Upload e download de arquivos do agendamento.
8. INFRA - Infraestrutura e execução: Containers, nginx, scheduler, worker, observabilidade.

### BASE: Aplicação base e painel

**Propósito**: Estrutura do monólito Laravel, painel Blade, login da equipe.  
**Local**: `app/Http`, `app/Providers`, `resources/views`, `routes/web.php`, `bootstrap`, `config`  
**Tecnologias**: Laravel 10, PHP 8.2, Blade  
**Dependências internas**: DADOS, TENANCY, AGENDA, ANEXOS  
**Padrões**: MVC, middleware  
**Escopo**: Grande - 57 arquivos

### TENANCY: Multi-clínica

**Propósito**: Identificação da clínica e isolamento dos dados.  
**Local**: `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php`, `app/Models/Tenant.php`  
**Tecnologias**: Eloquent global scope  
**Dependências internas**: DADOS  
**Padrões**: schema único com tenant_id  
**Escopo**: Pequeno - 5 arquivos

### DADOS: Persistência e privacidade

**Propósito**: Modelos, migrations, criptografia de campos.  
**Local**: `app/Models`, `app/Criptografia`, `database`, `app/Rules`  
**Tecnologias**: PostgreSQL, Eloquent  
**Dependências internas**: TENANCY  
**Padrões**: casts encrypted, hash HMAC  
**Escopo**: Grande - 44 arquivos

### AGENDA: Agenda e agendamentos

**Propósito**: Disponibilidade, bloqueios, status, lista de espera.  
**Local**: `app/Agenda`, `app/Events`, `app/Listeners`, `app/Http/Controllers/AgendaController.php`, `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/ListaEsperaController.php`, `config/feriados.php`  
**Tecnologias**: Laravel events  
**Dependências internas**: DADOS, TENANCY  
**Padrões**: serviço de domínio, evento e listener  
**Escopo**: Médio - 8 arquivos

### API: API do paciente

**Propósito**: API REST v1 consumida pelo app (app fora do repositório).  
**Local**: `routes/api.php`, `app/Http/Controllers/Api`, `app/Http/Resources`  
**Tecnologias**: Sanctum  
**Dependências internas**: AGENDA, TENANCY  
**Padrões**: REST versionado, token opaco  
**Escopo**: Pequeno - 5 arquivos

### LEMBRETES: Lembretes

**Propósito**: Enfileiramento e envio por WhatsApp e SMS.  
**Local**: `app/Lembretes`, `app/Jobs`, `app/Console`, `config/lembretes.php`  
**Tecnologias**: Redis queue, Meta Cloud API, Twilio  
**Dependências internas**: AGENDA, TENANCY  
**Padrões**: strategy com fallback, job assíncrono  
**Escopo**: Médio - 14 arquivos

### ANEXOS: Anexos

**Propósito**: Upload e download de arquivos do agendamento.  
**Local**: `app/Anexos`, `app/Http/Controllers/AnexoController.php`  
**Tecnologias**: S3, flysystem  
**Dependências internas**: DADOS, TENANCY  
**Padrões**: URL pré-assinada  
**Escopo**: Pequeno - 2 arquivos

### INFRA: Infraestrutura e execução

**Propósito**: Containers, nginx, scheduler, worker, observabilidade.  
**Local**: `docker`, `docker-compose.yml`, `.env.example`, `config/sentry.php`  
**Tecnologias**: Docker Compose, nginx, Redis, Sentry  
**Dependências internas**: todos  
**Padrões**: processos separados: web, worker, scheduler  
**Escopo**: Médio - 9 arquivos

## Preocupações transversais

- **Isolamento entre clínicas**: escopo global ativo só em requisições com middleware tenant (e no login da API); comandos e jobs filtram por conta própria.
- **Autenticação**: sessão no painel (guard web), token Sanctum na API.
- **Dados sensíveis**: cpf e notas_clinicas criptografados; anexos no S3.
- **Tempo**: horários locais; o 'agora' é calculado no fuso da clínica (Tenant::agora).
- **Observabilidade**: log em stderr, Sentry, rota /health.
