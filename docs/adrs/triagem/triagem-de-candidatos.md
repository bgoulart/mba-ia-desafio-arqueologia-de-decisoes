# Triagem de candidatos

## Critérios aplicados

- **Estrutural:** muda componentes, dados, integrações ou a forma de operar o sistema.
- **Evidente:** a escolha é visível no código, no histórico ou nos rastros.
- **Estável:** vigorou tempo suficiente para outros dependerem dela; experimento e ajuste não contam.
- **Exclusões:** modelagem de domínio, fluxo de negócio, detalhe de configuração e implementação trivial.

Origem: os 3 Es são a regra do curso citada no enunciado. A lista do curso de "quando não usar ADR" não está no repositório; as exclusões acima vêm dos alertas do plugin adrs-management, usados como aproximação.

## Candidatos

| ID | Candidato | Veredito | Estrutural | Evidente | Estável | Data | Evidências |
|---|---|---|---|---|---|---|---|
| C-01 | Monólito Laravel com telas renderizadas em Blade | selecionado | sim: define a forma de toda a aplicação | sim: todo o código segue um único projeto Laravel | sim: vale desde 2019 | 2019-04-02 | `c5c258b`, `92b00f0` |
| C-02 | PostgreSQL como banco de dados | selecionado | sim: todos os dados do sistema dependem dele | sim: compose, configuração e migrations apontam para ele | sim: permanece desde 2019, só com mudança de versão | 2019-04-02 | `c5c258b`, `c83bd4a` |
| C-03 | Isolar cada clínica em um schema próprio | selecionado | sim: define como os dados de todas as clínicas são separados | sim: havia gerenciador de schemas, middleware e comandos próprios | sim: vigorou por três anos | 2019-04-02 | `7a4da6a`, `797ec44`, `47031f4` |
| C-04 | Fila no Redis com worker dedicado para os lembretes | selecionado | sim: acrescenta um serviço e um processo à arquitetura | sim: há serviços redis e worker no compose e um job na fila | sim: em uso desde 2020 | 2020-02-12 | `e4cf1d5`, `2fb26b9`, `d79772d` |
| C-05 | Canais de lembrete atrás de uma interface | selecionado | sim: define o ponto de extensão do envio de lembretes | sim: há uma interface implementada por cada canal | sim: sobreviveu à troca de canais até hoje | 2020-03-10 | `850b301` |
| C-06 | SMS via Twilio como canal de lembrete | selecionado | sim: introduz um sistema externo e um novo canal com o paciente | sim: há um canal SMS que chama a API da Twilio | sim: o SMS continua em uso, hoje como fallback | 2020-03-10 | `8aad430` |
| C-07 | API REST versionada na URL para o app do paciente | selecionado | sim: define o contrato com o app do paciente | sim: todas as rotas da API estão sob o prefixo v1 | sim: o app 3.0 seguia na v1 em 2023 | 2021-02-17 | `c1f87bc`, `5d1b376`, `4f09b9c` |
| C-08 | Tokens opacos do Sanctum para autenticar o app | selecionado | sim: define a autenticação de todos os pacientes no app | sim: as rotas usam o guard do Sanctum | sim: em uso desde 2021 | 2021-02-17 | `4381c6b`, `e75f608`, `9356b12` |
| C-09 | Hospedar a produção na AWS no lugar da VPS | selecionado | sim: muda onde banco, cache, aplicação e worker rodam | sim: o script de deploy e o cron da VPS foram removidos | sim: não há registro de retorno | 2021-06-07 | `69b2887`, `40d1dc9`, `cad4e26` |
| C-10 | Anexos no S3 com URL pré-assinada | selecionado | sim: muda onde ficam os exames e documentos dos pacientes | sim: há um componente de anexos sobre o disco s3 | sim: em uso desde 2021 | 2021-08-10 | `72295a3`, `1eec607`, `220dd2e` |
| C-11 | Sessões do painel no Redis | selecionado | sim: é o que permite mais de uma instância da aplicação | sim: o driver de sessão configurado é o Redis | sim: em uso desde 2021 | 2021-08-10 | `4e96d46` |
| C-12 | Criptografar CPF e notas clínicas por campo | selecionado | sim: muda como dados sensíveis são gravados e pesquisados | sim: há casts de criptografia e uma coluna de hash | sim: em uso desde 2022 | 2022-05-04 | `1be1d22`, `98ff77d`, `1896d92` |
| C-13 | Schema único com coluna de clínica e escopo global | selecionado | sim: redefine o isolamento e o modelo de todas as tabelas da clínica | sim: há escopo global, middleware e coluna de clínica nas tabelas | sim: é o modelo atual desde 2022 | 2022-05-20 | `396964c`, `e75b0d0`, `08fab1a` |
| C-14 | WhatsApp como canal principal, com SMS de fallback | selecionado | sim: muda o fluxo de envio de todos os lembretes | sim: há uma cadeia de canais com fallback | sim: é o comportamento atual | 2023-09-12 | `e1dc55f`, `16d93d2`, `0e38e8f` |
| C-15 | Integrar o WhatsApp direto pela Cloud API da Meta | selecionado | sim: define o sistema externo e o caminho dos dados do paciente | sim: o canal chama a API da Meta diretamente | sim: é a integração atual | 2023-09-12 | `174d1ba` |
| C-16 | Retirar o e-mail dos canais de lembrete | selecionado | sim: elimina um canal de comunicação com o paciente | sim: o código do canal foi apagado | sim: o canal não voltou | 2023-12-05 | `16d93d2`, `5b4aca3` |
| C-17 | Busca de pacientes com Scout e Meilisearch | descartado | sim: acrescentaria um serviço | sim: há commits e reverts | não: foi uma prova de conceito de duas semanas, revertida | 2023-05-16 | `a08461f`, `8629f57`, `c99efbb` |
| C-18 | Upgrades de versão de PHP e Laravel | descartado | não: não muda componentes nem contratos | sim: há commits de upgrade | sim: o framework permanece | 2023-07-11 | `40d1dc9`, `9cae2ef` |
| C-19 | Trocar php-cs-fixer pelo Pint | descartado | não: formata o código, sem efeito na arquitetura | sim: há commit e configuração | sim: segue em uso | 2023-01-10 | `d179407`, `97ab0bf` |
| C-20 | API GraphQL e agenda em microsserviço, previstas em 2019 | descartado | sim: mudariam a arquitetura | não: não há nenhum código | não: nunca foram adotadas | 2019-07-03 | `dd800dc` |
| C-21 | Timeout, tentativas e backoff do job de lembrete | descartado | não: é ajuste de configuração de um job | sim: há commit | sim: segue em uso | 2024-03-12 | `83763e2` |
| C-22 | Comparar o horário do lembrete no fuso da clínica | descartado | não: correção local de um comando | sim: há commit | sim: segue em uso | 2022-11-08 | `81c9949` |
| C-23 | Deploy com migration fora do horário comercial | descartado | não: é processo de operação, sem efeito no sistema | não: não há nada no repositório que o mostre | não: era ação imediata do postmortem, ligada ao modelo antigo | 2022-04-14 | `a3612e0` |
| C-24 | Monitoramento de erros com Sentry | descartado | não: ferramenta acoplada em um ponto do tratamento de erros | sim: há dependência e configuração | sim: em uso desde 2019 | 2019-09-10 | `2bc64ae`, `4e03756` |
| C-25 | Extrair a disponibilidade para um serviço | descartado | não: refatoração interna de um módulo | sim: há commit | sim: segue em uso | 2025-01-21 | `e3b2252`, `8cd4f7d` |
| C-26 | Identificar a clínica da API por cabeçalho após a unificação | descartado | não: trecho de um middleware | sim: há commit | não: durou duas semanas e foi corrigido | 2022-07-12 | `827b1b7`, `9356b12` |
| C-27 | Evento de mudança de status do agendamento com listeners | descartado | não: eventos síncronos dentro do monólito, sem componente nem contrato novo | sim: há evento e listeners no código | sim: em uso desde 2022 | 2022-10-04 | `8aad4ed`, `9c5c3ab`, `3f24942` |

## Selecionados

### C-01: Monólito Laravel com telas renderizadas em Blade
- itens da F01: EV-001, EV-003, EV-005
- janela: 2019-04-01 a 2019-04-01
- evidências: `c5c258b`, `92b00f0`; `composer.json`, `routes/web.php`
- relações previstas: relates to C-07 (conversa de 17/02/2021: a API mora no mesmo monólito)
- ADR: [ADR-001: Monólito Laravel com telas renderizadas em Blade](../ADR-001-monolito-laravel-com-telas-em-blade.md)

### C-02: PostgreSQL como banco de dados
- itens da F01: EV-007, EV-008
- janela: 2019-04-01 a 2019-04-01
- evidências: `c5c258b`, `c83bd4a`; `docker-compose.yml`, `config/database.php`
- relações previstas: nenhuma
- ADR: [ADR-002: PostgreSQL como banco de dados](../ADR-002-postgresql-como-banco-de-dados.md)

### C-03: Isolar cada clínica em um schema próprio
- itens da F01: EV-010, EV-012, EV-022
- janela: 2019-04-02 a 2019-05-17
- evidências: `7a4da6a`, `797ec44`, `47031f4`, `827b1b7`; `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`
- relações previstas: superseded by C-13 (ata de 20/05/2022 e commit 827b1b7)
- ADR: [ADR-003: Isolar cada clínica em um schema próprio](../ADR-003-isolamento-de-clinicas-por-schema.md)

### C-04: Fila no Redis com worker dedicado para os lembretes
- itens da F01: EV-026, EV-029, EV-030
- janela: 2020-02-11 a 2020-02-17
- evidências: `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`; `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `docker-compose.yml`
- relações previstas: relates to C-09 (conversa de 12/02/2020 condiciona SQS a ir para a AWS)
- ADR: [ADR-004: Fila no Redis com worker dedicado para os lembretes](../ADR-004-fila-redis-com-worker-dedicado.md)

### C-05: Canais de lembrete atrás de uma interface
- itens da F01: EV-033, EV-034
- janela: 2020-03-10 a 2020-03-10
- evidências: `850b301`; `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`
- relações previstas: relates to C-16 (commit 5b4aca3 apaga uma implementação da interface)
- ADR: [ADR-005: Canais de lembrete atrás de uma interface](../ADR-005-canais-de-lembrete-atras-de-uma-interface.md)

### C-06: SMS via Twilio como canal de lembrete
- itens da F01: EV-032, EV-035
- janela: 2020-03-10 a 2020-03-16
- evidências: `8aad430`; `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`
- relações previstas: depends on C-05 (conversa de 10/03/2020: o SMS é implementação da interface); amended by C-14 (anúncio de 12/09/2023: SMS vira fallback)
- ADR: [ADR-006: SMS via Twilio como canal de lembrete](../ADR-006-sms-via-twilio-como-canal-de-lembrete.md)

### C-07: API REST versionada na URL para o app do paciente
- itens da F01: EV-043, EV-047, EV-042
- janela: 2021-02-17 a 2021-03-23
- evidências: `c1f87bc`, `5d1b376`, `4f09b9c`, `dd800dc`; `routes/api.php`, `app/Providers/RouteServiceProvider.php`
- relações previstas: relates to C-01 (conversa de 17/02/2021: a API mora no mesmo monólito); relates to C-08 (conversa de 17/02/2021 fecha REST e Sanctum juntos)
- ADR: [ADR-007: API REST versionada na URL para o app do paciente](../ADR-007-api-rest-versionada-na-url.md)

### C-08: Tokens opacos do Sanctum para autenticar o app
- itens da F01: EV-045, EV-046
- janela: 2021-02-17 a 2021-03-04
- evidências: `4381c6b`, `e75f608`, `9356b12`; `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php`
- relações previstas: relates to C-07 (conversa de 17/02/2021 fecha REST e Sanctum juntos); relates to C-13 (commit 9356b12)
- ADR: [ADR-008: Tokens opacos do Sanctum para autenticar o app](../ADR-008-tokens-opacos-do-sanctum-para-o-app.md)

### C-09: Hospedar a produção na AWS no lugar da VPS
- itens da F01: EV-050, EV-049, EV-051
- janela: 2021-05-11 a 2021-06-15
- evidências: `69b2887`, `40d1dc9`, `cad4e26`, `d93c79b`; `scripts/deploy.sh`, `app/Http/Middleware/TrustProxies.php`
- relações previstas: relates to C-04 (conversa de 12/02/2020 condiciona SQS a ir para a AWS)
- ADR: [ADR-009: Hospedar a produção na AWS no lugar da VPS](../ADR-009-migracao-da-vps-para-a-aws.md)

### C-10: Anexos no S3 com URL pré-assinada
- itens da F01: EV-053, EV-055
- janela: 2021-08-10 a 2021-08-19
- evidências: `72295a3`, `1eec607`, `220dd2e`; `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`
- relações previstas: depends on C-09 (o S3 vem com a segunda instância na AWS); relates to C-11 (conversa de 10/08/2021, mesmo movimento)
- ADR: [ADR-010: Anexos no S3 com URL pré-assinada](../ADR-010-anexos-no-s3-com-url-pre-assinada.md)

### C-11: Sessões do painel no Redis
- itens da F01: EV-054, EV-056
- janela: 2021-08-10 a 2021-08-18
- evidências: `4e96d46`; `config/session.php`, `.env.example`
- relações previstas: depends on C-04 (usa o Redis que já existia); relates to C-10 (conversa de 10/08/2021, mesmo movimento)
- ADR: [ADR-011: Sessões do painel no Redis](../ADR-011-sessoes-no-redis.md)

### C-12: Criptografar CPF e notas clínicas por campo
- itens da F01: EV-057, EV-060
- janela: 2022-05-03 a 2022-05-17
- evidências: `1be1d22`, `98ff77d`, `1896d92`; `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`
- relações previstas: nenhuma
- ADR: [ADR-012: Criptografar CPF e notas clínicas por campo](../ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)

### C-13: Schema único com coluna de clínica e escopo global
- itens da F01: EV-016, EV-024, EV-019
- janela: 2022-05-03 a 2022-06-28
- evidências: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `81c9949`; `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- relações previstas: supersedes C-03 (ata de 20/05/2022 e commit 827b1b7); depends on C-12 (e-mail da DPO e ata: unificar só depois de criptografar); relates to C-08 (commit 9356b12)
- ADR: [ADR-013: Schema único com coluna de clínica e escopo global](../ADR-013-schema-unico-com-coluna-tenant-id.md)

### C-14: WhatsApp como canal principal, com SMS de fallback
- itens da F01: EV-037, EV-038, EV-039
- janela: 2023-09-05 a 2023-09-19
- evidências: `e1dc55f`, `16d93d2`, `0e38e8f`; `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`
- relações previstas: amends C-06 (anúncio de 12/09/2023: SMS vira fallback); depends on C-05 (anúncio de 12/09/2023: entrou como mais uma implementação do CanalLembrete); relates to C-16 (commit 16d93d2 tira o e-mail da cadeia de canais)
- ADR: [ADR-014: WhatsApp como canal principal, com SMS de fallback](../ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md)

### C-15: Integrar o WhatsApp direto pela Cloud API da Meta
- itens da F01: EV-040, EV-036
- janela: 2023-09-05 a 2023-09-12
- evidências: `174d1ba`; `app/Lembretes/Canais/WhatsAppCloud.php`
- relações previstas: depends on C-14 (a integração serve ao canal WhatsApp)
- ADR: [ADR-015: Integrar o WhatsApp direto pela Cloud API da Meta](../ADR-015-whatsapp-pela-cloud-api-da-meta-sem-bsp.md)

### C-16: Retirar o e-mail dos canais de lembrete
- itens da F01: EV-041
- janela: 2023-09-12 a 2023-12-05
- evidências: `16d93d2`, `5b4aca3`; `app/Lembretes/Canais/EmailCanal.php`, `config/lembretes.php`
- relações previstas: relates to C-05 (commit 5b4aca3 apaga uma implementação da interface); relates to C-14 (commit 16d93d2 tira o e-mail da cadeia de canais)
- ADR: [ADR-016: Retirar o e-mail dos canais de lembrete](../ADR-016-remocao-do-canal-de-e-mail.md)

## Descartados

### C-17: Busca de pacientes com Scout e Meilisearch
- itens da F01: EV-062, EV-063
- evidência: `a08461f`, `8629f57`, `c99efbb`; `contexto/slack/geral.md`
- E não atendido: Estável
- justificativa: Experimento revertido: nunca foi estável. A busca por nome voltou a ser a do banco.

### C-18: Upgrades de versão de PHP e Laravel
- itens da F01: EV-001
- evidência: `40d1dc9`, `9cae2ef`; `contexto/slack/arquitetura.md`
- E não atendido: Estrutural
- justificativa: Manutenção da escolha já registrada no monólito; a própria equipe descreveu como só dependência.

### C-19: Trocar php-cs-fixer pelo Pint
- itens da F01: EV-001
- evidência: `d179407`, `97ab0bf`; `contexto/slack/geral.md`
- E não atendido: Estrutural
- justificativa: Ferramenta de estilo não é decisão estrutural.

### C-20: API GraphQL e agenda em microsserviço, previstas em 2019
- itens da F01: EV-042
- evidência: `dd800dc`; `docs/ARQUITETURA.md`
- E não atendido: Evidente, Estável
- justificativa: Eram próximos passos de um documento, não decisões implementadas. O abandono do GraphQL está na ADR da API REST.

### C-21: Timeout, tentativas e backoff do job de lembrete
- itens da F01: EV-030
- evidência: `83763e2`; `contexto/slack/arquitetura.md`
- E não atendido: Estrutural
- justificativa: Detalhe de configuração; o efeito aparece nas consequências da ADR da fila.

### C-22: Comparar o horário do lembrete no fuso da clínica
- itens da F01: EV-016
- evidência: `81c9949`; `contexto/slack/geral.md`
- E não atendido: Estrutural
- justificativa: Correção de defeito, não uma escolha entre alternativas arquiteturais.

### C-23: Deploy com migration fora do horário comercial
- itens da F01: EV-014
- evidência: `a3612e0`; `docs/postmortems/2022-04-12-deploy-travado.md`
- E não atendido: Estrutural, Evidente, Estável
- justificativa: Regra de processo.

### C-24: Monitoramento de erros com Sentry
- itens da F01: EV-001
- evidência: `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md`
- E não atendido: Estrutural
- justificativa: Trocar a ferramenta não altera a estrutura; aparece no HLD como integração.

### C-25: Extrair a disponibilidade para um serviço
- itens da F01: EV-047
- evidência: `e3b2252`, `8cd4f7d`; `contexto/slack/arquitetura.md`
- E não atendido: Estrutural
- justificativa: Implementação local, sem novo componente implantável nem contrato externo.

### C-26: Identificar a clínica da API por cabeçalho após a unificação
- itens da F01: EV-023
- evidência: `827b1b7`, `9356b12`
- E não atendido: Estrutural, Estável
- justificativa: Estado transitório corrigido como defeito.

### C-27: Evento de mudança de status do agendamento com listeners
- itens da F01: EV-006
- evidência: `8aad4ed`, `9c5c3ab`, `3f24942`
- E não atendido: Estrutural
- justificativa: Organização interna do código; nenhum rastro registra discussão. O efeito na lista de espera aparece no HLD.

## Registro de aprovação

- data: 2026-12-24
- o usuário **não revisou esta lista** antes da escrita das ADRs.
- depois das ADRs, a lista foi apresentada na conversa, com a proposta de registrar o candidato que faltava como descartado. Resposta transcrita: "Arrume tudo". Ela autoriza a correção; **não há aprovação expressa nessa resposta**.
- aprovação expressa, em 2026-12-24, à pergunta "Você aprova a lista de candidatos como está (16 ADRs e 11 descartes)?": "Aprovo". Ela veio **depois** de as ADRs estarem escritas e commitadas.
- resposta transcrita, que delegou a execução: "Então faça todas as features, tens permissão para fazer todas essas features"
- IDs seguidos sob essa delegação: C-01 a C-16 selecionados; C-17 a C-27 descartados.
- cortes ou acréscimos pedidos depois exigem renumerar as ADRs e refazer os links.
