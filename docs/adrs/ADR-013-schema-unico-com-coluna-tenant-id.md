# ADR-013: Schema único com coluna de clínica e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003: Isolar cada clínica em um schema próprio](./ADR-003-isolamento-de-clinicas-por-schema.md)
  - depends on [ADR-012: Criptografar CPF e notas clínicas por campo](./ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)
  - relates to [ADR-008: Tokens opacos do Sanctum para autenticar o app](./ADR-008-tokens-opacos-do-sanctum-para-o-app.md)

## Contexto

Em 12/04/2022 a migração de 380 schemas levou cerca de 5h30 e clínicas ficaram com erro 500. Havia dois problemas a resolver: o tempo de migration crescia com o número de clínicas, e o deploy tinha um estado misto.

## Opções consideradas

- Manter um schema por clínica, migrando em paralelo. Descartada porque só reduz o tempo, mantém o estado misto e é limitada pela carga do banco.
- Um banco por clínica. Descartada porque piora a migração, o custo e a gestão de conexões.
- Schema único com Row Level Security do PostgreSQL. Descartada pelo risco com o reaproveitamento de conexões e porque o time não dominava o recurso.
- Schema único com coluna de clínica e escopo global na aplicação (adotada).

## Decisão

Todas as tabelas da clínica ganham uma coluna de clínica; um escopo global filtra e preenche o campo; um middleware identifica a clínica do usuário ou do token. A ata também previa que os jobs carregassem a clínica no payload, mas o código não seguiu esse ponto: no commit que removeu o schema por clínica, o job de lembrete deixou de receber a clínica e passou a buscar o agendamento só pelo identificador. Sobre esse ponto adota-se o código, que mostra o que de fato foi implementado. O motivo é o deploy: a migration roda uma vez só e não há estado misto. A migração só começaria depois de a criptografia por campo estar em produção.

**Divergência entre fontes:** a ata de 20/05/2022 diz que o motivo é o deploy e que a redução de custo foi efeito colateral, não motivo. Uma mensagem de 17/10/2023 no canal geral diz que a unificação foi para economizar no RDS, e a resposta confirma apenas que a conta caiu. Adota-se a ata: é o registro feito na reunião em que se decidiu, pelos participantes, e traz a ressalva explícita; a mensagem é uma lembrança posterior, escrita para um slide.

## Consequências

### Positivas

- A migration passou a rodar uma única vez.
- O deploy deixou de ter clínicas em estados diferentes.
- A conta de infraestrutura caiu, segundo relato posterior.

### Negativas

- A separação física deixou de existir: uma consulta que fuja do escopo global pode trazer dados de outra clínica.
- O escopo global só filtra quando há clínica no contexto da requisição; jobs e comandos rodam sem esse contexto.
- Passaram a ser necessários testes de isolamento e revisão de consultas que contornem o escopo.
- A reescrita do comando de lembretes feita na unificação comparou horários em UTC, e lembretes saíram 3 horas adiantados até novembro de 2022.

## Evidências

### Commits

- `396964c` (2022-06-07): escopo global nos models
- `e75b0d0` (2022-06-08): middleware de identificação da clínica
- `08fab1a` (2022-06-09): tabelas no schema público com a coluna de clínica
- `f60eb60` (2022-06-14): comando de cópia dos dados
- `f61f605` (2022-06-21): testes de isolamento
- `827b1b7` (2022-06-28): remove o schema por clínica
- `81c9949` (2022-11-08): corrige os lembretes adiantados

### Arquivos

- `app/Tenancy/TenantScope.php`: filtro por clínica
- `app/Tenancy/BelongsToTenant.php`: preenchimento na criação
- `app/Jobs/EnviarLembreteAgendamento.php`: job sem a clínica no payload
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`: coluna de clínica

### Rastros

- `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): incidente que motivou a avaliação
- `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03): condição de criptografia
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): opções e decisão
- `contexto/slack/geral.md` (2022-11-08): lembretes adiantados
- `contexto/slack/geral.md` (2023-10-17): versão da economia
