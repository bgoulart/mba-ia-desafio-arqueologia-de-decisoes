# Inventário de evidências

Estados: `provado` (commit, código ou configuração), `relatado` (só rastro), `lacuna`. Base do histórico: `683762f`.

## Tema: Forma da aplicação

### EV-001: O projeto começa como aplicação Laravel 5.8 no repositório
- estado: provado
- data: 2019-04-01
- commits: `c5c258b`
- caminhos: `composer.json`

### EV-002: O front-end do esqueleto é removido e as telas ficam em Blade
- estado: provado
- data: 2019-04-01
- commits: `92b00f0`
- caminhos: `resources/js/app.js`, `package.json`

### EV-003: Monólito PHP/Laravel com Blade, sem front-end separado, foi decidido no kickoff
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 34): "**Decidido:** um monólito em **PHP com Laravel**, com as telas renderizadas no servidor em **Blade**. Sem front-end separado."

### EV-004: O motivo registrado é o domínio do time em PHP/Laravel e o prazo de três meses
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 39): "- com três meses de prazo, não há espaço para aprender stack nova nem para manter dois projetos (API + front);"

### EV-005: A alternativa considerada foi back-end Node com SPA React
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 42): "**Alternativa considerada:** back-end em Node com uma SPA em React."

### EV-006: A mudança de status passa a disparar um evento de mudança de status com listeners
- estado: provado
- data: 2023-11-14
- commits: `8aad4ed`, `9c5c3ab`, `3f24942`
- caminhos: `app/Events/AgendamentoStatusAlterado.php`, `app/Providers/EventServiceProvider.php`

## Tema: Banco de dados

### EV-007: O banco é PostgreSQL
- estado: provado
- data: 2019-04-01
- commits: `c5c258b`
- caminhos: `docker-compose.yml`, `config/database.php`

### EV-008: A ata registra o Postgres como já configurado, sem motivo nem alternativa
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 47): "- Banco: Postgres (o Rafael já deixou configurado)"

## Tema: Isolamento entre clínicas

### EV-009: A orientação jurídica pede isolamento forte entre clínicas por causa da LGPD
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 55): "Helena trouxe a orientação do advogado da empresa (Dr. Otávio, escritório que nos atende desde a abertura do CNPJ). Como o sistema vai guardar dados de saúde de pacientes, que a LGPD trata como dados sensíveis, ele recomendou que os dados de cada clínica fiquem isolados uns dos outros da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra."

### EV-010: O kickoff decide um schema por clínica
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 57): "**Decidido:** isolamento por **um schema por clínica** no banco. Cada clínica ganha seu próprio schema (`clinica_<slug>`) com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição."

### EV-011: A alternativa de coluna clinica_id é descartada pelo risco de vazamento
- estado: relatado
- data: 2019-04-02
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (linha 60): "**Descartada** pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga outra clínica."

### EV-012: O schema por clínica é implementado com search_path no middleware
- estado: provado
- data: 2019-05-08
- commits: `3b304c1`, `7a4da6a`
- caminhos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`

### EV-013: Migrations por schema ganham o comando tenants:migrate
- estado: provado
- data: 2019-05-10
- commits: `797ec44`
- caminhos: `app/Console/Commands/TenantsMigrate.php`

### EV-014: O deploy de 12/04/2022 levou cerca de 5h30 migrando 380 schemas
- estado: relatado
- data: 2022-04-12
- commits: `bc6e413`
- caminhos: nenhum
- rastro: `docs/postmortems/2022-04-12-deploy-travado.md` (linha 11): "Na terça-feira, 12/04/2022, a release 2.14 (campo de convênio no agendamento) foi publicada em horário comercial. A release exigia uma coluna nova, `convenio`, na tabela `agendamentos` de todos os schemas de clínica. O comando `php artisan tenants:migrate`, que aplica as migrations de `database/migrations/tenant` schema por schema, precisou passar por 380 schemas e levou cerca de 5h30 para terminar."

### EV-015: A DPO avalia que unificar não é proibido, mas muda o nível de proteção
- estado: relatado
- data: 2022-05-03
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (linha 14): "Entendi que a equipe está avaliando deixar de separar cada clínica no seu próprio espaço dentro do banco e passar a guardar os dados de todas as clínicas juntos, identificando a qual clínica cada registro pertence. Do ponto de vista da LGPD, isso não é proibido, mas muda o nível de proteção que hoje vem "de graça" pela separação. Por isso, a minha orientação é a seguinte:"

### EV-016: A reunião de 20/05/2022 escolhe schema único com tenant_id
- estado: relatado
- data: 2022-05-20
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` (linha 55): "**Escolhida.** A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém."

### EV-017: A economia de infraestrutura não foi motivo da escolha, segundo a ata
- estado: relatado
- data: 2022-05-20
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` (linha 62): "Efeito colateral bem-vindo, citado pelo Thiago: com um schema só, o número de conexões e o volume de metadados caem, e provavelmente dá para usar uma instância de RDS menor depois da migração. **Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."

### EV-018: A ata prevê que os jobs carreguem o tenant_id no payload
- estado: relatado
- data: 2022-05-20
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` (linha 52): "- um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual para a requisição; os jobs carregam o `tenant_id` no payload;"

### EV-019: O escopo global e o middleware de tenant entram no código
- estado: provado
- data: 2022-06-08
- commits: `396964c`, `e75b0d0`
- caminhos: `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`

### EV-020: As tabelas da clínica passam para o schema public com tenant_id
- estado: provado
- data: 2022-06-09
- commits: `08fab1a`
- caminhos: `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`

### EV-021: O job de lembrete deixa de receber a clínica e busca o agendamento só pelo id
- estado: provado
- data: 2022-06-28
- commits: `827b1b7`
- caminhos: `app/Jobs/EnviarLembreteAgendamento.php`

### EV-022: O schema por clínica é removido do código
- estado: provado
- data: 2022-06-28
- commits: `827b1b7`
- caminhos: `app/Console/Commands/TenantsMigrate.php`

### EV-023: A API passa a identificar o tenant pelo dono do token
- estado: provado
- data: 2022-07-12
- commits: `9356b12`
- caminhos: `routes/api.php`

### EV-024: Em 2023, uma mensagem afirma que a unificação foi para economizar no RDS
- estado: relatado
- data: 2023-10-17
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/geral.md` (linha 103): "[2023-10-17 15:00] Helena Duarte: montando a apresentação pro conselho. o custo de infra caiu bem desde o ano passado, né? a unificação do banco foi pra economizar no RDS"

## Tema: Fila de lembretes

### EV-025: O lembrete nasce como comando síncrono no cron
- estado: provado
- data: 2019-06-04
- commits: `2187466`
- caminhos: `app/Console/Commands/EnviarLembretes.php`

### EV-026: Lembretes duplicados surgem porque a execução passa de 10 minutos
- estado: relatado
- data: 2020-02-11
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 13): "[2020-02-11 09:15] Marcos Teixeira: olhei o log e o `lembretes:enviar` ontem às 18h levou 14 min pra rodar"

### EV-027: A fila em banco é descartada pelo peso no Postgres
- estado: relatado
- data: 2020-02-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 25): "[2020-02-12 10:15] Rafael Lima: database eu não queria. o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde"

### EV-028: SQS é descartado porque o time não usava AWS
- estado: relatado
- data: 2020-02-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 28): "[2020-02-12 10:19] Rafael Lima: pois é. não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê"

### EV-029: A equipe fecha Redis com worker dedicado
- estado: relatado
- data: 2020-02-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 31): "[2020-02-12 10:25] Rafael Lima: fechado: redis + worker dedicado. o comando vira `lembretes:enfileirar`, só seleciona o que tem que sair e despacha um job por lembrete"

### EV-030: Redis e worker entram no compose, com job na fila e comando de enfileiramento
- estado: provado
- data: 2020-02-17
- commits: `e4cf1d5`, `2fb26b9`, `d79772d`
- caminhos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`

## Tema: Canais de lembrete

### EV-031: As clínicas relatam que o paciente não lê e-mail e as faltas sobem
- estado: relatado
- data: 2020-03-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 47): "[2020-03-10 10:03] Helena Duarte: a Odonto Vila Mariana mediu, faltas subiram pra 22% em fevereiro"

### EV-032: A equipe decide enviar SMS por provedor externo, Twilio
- estado: relatado
- data: 2020-03-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 54): "[2020-03-10 10:18] Rafael Lima: provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro"

### EV-033: A equipe decide criar a interface CanalLembrete para trocar de canal
- estado: relatado
- data: 2020-03-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 56): "[2020-03-10 10:24] Rafael Lima: ok. então o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela"

### EV-034: A interface de canal e o canal de e-mail entram no código
- estado: provado
- data: 2020-03-10
- commits: `850b301`
- caminhos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`

### EV-035: O canal de SMS via Twilio entra no código
- estado: provado
- data: 2020-03-12
- commits: `8aad430`
- caminhos: `app/Lembretes/Canais/SmsTwilio.php`

### EV-036: A integração de WhatsApp pela Cloud API entra no código
- estado: provado
- data: 2023-09-05
- commits: `174d1ba`
- caminhos: `app/Lembretes/Canais/WhatsAppCloud.php`

### EV-037: WhatsApp vira o canal principal com SMS de fallback
- estado: relatado
- data: 2023-09-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/geral.md` (linha 85): "[2023-09-12 10:00] Rafael Lima: anúncio: a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback"

### EV-038: O fallback em cadeia entra no código
- estado: provado
- data: 2023-09-12
- commits: `16d93d2`
- caminhos: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`

### EV-039: No piloto, as faltas caíram de 18% para 11%
- estado: relatado
- data: 2023-09-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/geral.md` (linha 87): "[2023-09-12 10:02] Rafael Lima: números do piloto (40 clínicas, julho e agosto): faltas caíram de 18% pra 11%"

### EV-040: BSPs são descartados por custo por mensagem e por um intermediário a mais com dado de paciente
- estado: relatado
- data: 2023-09-12
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/geral.md` (linha 96): "[2023-09-12 10:24] Juliana Prado: olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente"

### EV-041: O canal de e-mail é removido dos lembretes
- estado: provado
- data: 2023-12-05
- commits: `5b4aca3`
- caminhos: `app/Lembretes/Canais/EmailCanal.php`

## Tema: API do app do paciente

### EV-042: O documento de 2019 previa uma API GraphQL
- estado: relatado
- data: 2019-07-03
- commits: `dd800dc`
- caminhos: nenhum
- rastro: `docs/ARQUITETURA.md` (linha 69): "- App do paciente em React Native, consumindo uma API GraphQL."

### EV-043: A API fica no mesmo monólito, em REST com versão na URL
- estado: relatado
- data: 2021-02-17
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 83): "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada"

### EV-044: O motivo é não poder forçar atualização do app instalado
- estado: relatado
- data: 2021-02-17
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 83): "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada"

### EV-045: A autenticação escolhida é Sanctum, no lugar de JWT, pela revogação
- estado: relatado
- data: 2021-02-17
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 91): "[2021-02-17 10:27] Rafael Lima: aí a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha"

### EV-046: Sanctum é instalado e o login do paciente emite token
- estado: provado
- data: 2021-03-04
- commits: `4381c6b`, `e75f608`
- caminhos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`

### EV-047: Os endpoints da v1 entram em março de 2021
- estado: provado
- data: 2021-03-17
- commits: `c1f87bc`, `5d1b376`, `b267361`
- caminhos: `routes/api.php`

## Tema: Infraestrutura

### EV-048: A produção começa em uma VPS com script de deploy
- estado: provado
- data: 2019-06-25
- commits: `48fa4b5`
- caminhos: `scripts/deploy.sh`

### EV-049: A aplicação é configurada para rodar atrás de um balanceador
- estado: provado
- data: 2021-05-11
- commits: `69b2887`
- caminhos: `app/Http/Middleware/TrustProxies.php`

### EV-050: A migração para a AWS terminou em 04/06/2021, sem motivo registrado
- estado: relatado
- data: 2021-06-07
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 105): "[2021-06-07 09:35] Rafael Lima: e pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"

### EV-051: O script de deploy da VPS é removido
- estado: provado
- data: 2021-06-08
- commits: `cad4e26`
- caminhos: `scripts/deploy.sh`

### EV-052: A segunda instância quebra anexos e sessões em disco local
- estado: relatado
- data: 2021-08-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 116): "[2021-08-10 10:45] Juliana Prado: anexo vai pra storage/app/anexos, disco local do servidor. upload caiu numa instância e o download na outra"

### EV-053: A equipe decide anexos no S3 com URL pré-assinada
- estado: relatado
- data: 2021-08-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 121): "[2021-08-10 11:05] Rafael Lima: anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público"

### EV-054: A equipe decide sessão no Redis, que já existia
- estado: relatado
- data: 2021-08-10
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/arquitetura.md` (linha 122): "[2021-08-10 11:06] Rafael Lima: e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"

### EV-055: Anexos passam para o S3 com URL temporária
- estado: provado
- data: 2021-08-12
- commits: `72295a3`, `1eec607`, `220dd2e`
- caminhos: `app/Anexos/ArmazenamentoAnexos.php`

### EV-056: Sessões e cache passam para o Redis
- estado: provado
- data: 2021-08-17
- commits: `4e96d46`
- caminhos: `config/session.php`, `config/cache.php`

## Tema: Proteção de dados do paciente

### EV-057: A DPO exige criptografia por campo de CPF e notas clínicas antes de unificar
- estado: relatado
- data: 2022-05-03
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (linha 16): "**1. Notas clínicas e CPF precisam de criptografia em nível de campo.**"

### EV-058: A criptografia em repouso do banco é considerada insuficiente
- estado: relatado
- data: 2022-05-03
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (linha 19): "**2. A criptografia em repouso do banco gerenciado não basta.**"

### EV-059: A equipe aceita a orientação
- estado: relatado
- data: 2022-05-04
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (linha 52): "Obrigado, ficou bem claro. Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu. A Juliana já começou a olhar a parte de código esta semana."

### EV-060: Cast encrypted, hash de CPF e comando de conversão entram no código
- estado: provado
- data: 2022-05-17
- commits: `1be1d22`, `98ff77d`, `1896d92`
- caminhos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Console/Commands/CriptografarDadosPacientes.php`

## Tema: Busca de pacientes

### EV-061: A POC foi combinada como teste de duas semanas
- estado: relatado
- data: 2023-05-09
- commits: nenhum
- caminhos: nenhum
- rastro: `contexto/slack/geral.md` (linha 71): "[2023-05-09 11:10] Rafael Lima: ok, mas é teste. duas semanas e a gente decide"

### EV-062: Uma POC com Scout e Meilisearch entra no código
- estado: provado
- data: 2023-05-18
- commits: `a08461f`, `0494bd3`, `8629f57`
- caminhos: `docker-compose.yml`, `composer.json`

### EV-063: A POC é revertida por não compensar o serviço a mais
- estado: provado
- data: 2023-06-06
- commits: `c99efbb`, `307e564`, `a9de541`
- caminhos: `docker-compose.yml`
