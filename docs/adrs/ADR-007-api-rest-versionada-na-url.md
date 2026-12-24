# ADR-007: API REST versionada na URL para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-001: Monólito Laravel com telas renderizadas em Blade](./ADR-001-monolito-laravel-com-telas-em-blade.md)
  - relates to [ADR-008: Tokens opacos do Sanctum para autenticar o app](./ADR-008-tokens-opacos-do-sanctum-para-o-app.md)

## Contexto

O app do paciente precisava de uma API, e até então tudo era Blade. Um app publicado em loja não pode ter a atualização forçada, e versões antigas continuam instaladas por meses.

## Opções consideradas

- REST com a versão na URL (adotada).
- Versão em cabeçalho. Reconhecida como possivelmente mais correta, mas preterida porque a URL é mais fácil de ver no log e de rotear, e no app é só a base URL.
- API GraphQL, prevista no documento de arquitetura de 2019. Needs Input: por que foi deixada de lado; a conversa de 2021 não a menciona.

## Decisão

Expor uma API REST em /api/v1 dentro do mesmo monólito. Uma mudança incompatível vira uma v2, com a v1 viva até a atualização dos apps.

**Divergência entre fontes:** o documento de arquitetura de 2019 previa uma API GraphQL; a conversa de 2021 decide REST e não menciona GraphQL. Adota-se a conversa de 2021: é o registro da decisão implementada, e o código expõe REST. O documento de 2019 listava a API como próximo passo.

## Consequências

### Positivas

- O app 3.0 continuou usando a v1, sem precisar de v2.

### Negativas

- Uma mudança incompatível obriga a manter duas versões ao mesmo tempo.

## Evidências

### Commits

- `c1f87bc` (2021-03-09): endpoint de horários livres
- `5d1b376` (2021-03-11): agendamentos do paciente
- `4f09b9c` (2021-03-23): testes dos endpoints da v1
- `dd800dc` (2019-07-03): documento de arquitetura que previa GraphQL

### Arquivos

- `routes/api.php`: rotas sob o prefixo v1
- `app/Providers/RouteServiceProvider.php`: prefixo api e limite de requisições

### Rastros

- `contexto/slack/arquitetura.md` (2021-02-17): proposta, alternativa e decisão
- `contexto/slack/arquitetura.md` (2023-08-01): o app 3.0 segue na v1
- `docs/ARQUITETURA.md` (2019-07-03): plano de API GraphQL
