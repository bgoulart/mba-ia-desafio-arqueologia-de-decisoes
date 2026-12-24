# Mudanças desfeitas

### REV-01: Schema por clínica
- estado: provado
- entrada: `7a4da6a` (2019-05-08)
- saida: `827b1b7` (2022-06-28)
- caminhos: `app/Tenancy/GerenciadorSchemas.php`

### REV-02: Envio síncrono de lembretes por comando
- estado: provado
- entrada: `2187466` (2019-06-04)
- saida: `d79772d` (2020-02-17)
- caminhos: `app/Console/Commands/EnviarLembretes.php`

### REV-03: Canal de e-mail dos lembretes
- estado: provado
- entrada: `2187466` (2019-06-04)
- saida: `5b4aca3` (2023-12-05)
- caminhos: `app/Lembretes/Canais/EmailCanal.php`

### REV-04: POC de busca com Scout e Meilisearch
- estado: provado
- entrada: `a08461f` (2023-05-16)
- saida: `c99efbb` (2023-06-06)
- caminhos: `composer.json`

### REV-05: Script de deploy na VPS
- estado: provado
- entrada: `48fa4b5` (2019-06-25)
- saida: `cad4e26` (2021-06-08)
- caminhos: `scripts/deploy.sh`

### REV-06: Tenant identificado por cabeçalho na API
- estado: provado
- entrada: `827b1b7` (2022-06-28)
- saida: `9356b12` (2022-07-12)
- caminhos: `app/Http/Middleware/IdentificarTenantPorCabecalho.php`
