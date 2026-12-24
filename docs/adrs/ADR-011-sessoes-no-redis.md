# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-004: Fila no Redis com worker dedicado para os lembretes](./ADR-004-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-010: Anexos no S3 com URL pré-assinada](./ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

Com duas instâncias atrás do balanceador, usuários eram deslogados do nada, porque a sessão ficava em arquivo no disco de cada instância.

## Opções consideradas

- Sessão no Redis que já existia no ElastiCache (adotada).
- Needs Input: se outra forma de manter a sessão entre instâncias foi considerada.

## Decisão

Guardar a sessão no Redis, aproveitando a conexão existente.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 18/08/2021.

### Negativas

- Needs Input: que riscos da sessão no Redis o time aceitou.

## Evidências

### Commits

- `4e96d46` (2021-08-17): sessão e cache passam para o Redis

### Arquivos

- `config/session.php`: driver de sessão
- `.env.example`: variável do driver de sessão

### Rastros

- `contexto/slack/arquitetura.md` (2021-08-10): problema e decisão
- `contexto/slack/arquitetura.md` (2021-08-18): duas instâncias de volta
