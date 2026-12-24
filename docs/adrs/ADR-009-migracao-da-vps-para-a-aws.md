# ADR-009: Hospedar a produção na AWS no lugar da VPS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:**
  - relates to [ADR-004: Fila no Redis com worker dedicado para os lembretes](./ADR-004-fila-redis-com-worker-dedicado.md)

## Contexto

A produção rodava em uma única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. Em maio de 2021 a aplicação foi configurada para rodar atrás de um balanceador.

## Opções consideradas

- AWS, com RDS e ElastiCache (adotada).
- Needs Input: que alternativas foram consideradas. Nenhuma fonte registra avaliação de outro provedor ou formato de hospedagem.

## Decisão

Levar RDS, ElastiCache, aplicação e worker para a AWS, desligando a VPS. Needs Input: por que a mudança foi feita, e quem a decidiu. Os rastros só anunciam que a migração terminou.

## Consequências

### Positivas

- Banco e Redis passaram a ser serviços gerenciados.
- Uma segunda instância da aplicação foi ligada atrás do balanceador em agosto de 2021.

### Negativas

- Needs Input: que custos ou riscos a mudança trouxe.

## Evidências

### Commits

- `69b2887` (2021-05-11): configura a aplicação para rodar atrás do balanceador
- `40d1dc9` (2023-07-11): no upgrade do framework, a lista de proxies confiáveis volta a ficar vazia
- `cad4e26` (2021-06-08): remove o script de deploy, o cron e o supervisor da VPS
- `d93c79b` (2021-06-15): scheduler em contêiner próprio

### Arquivos

- `scripts/deploy.sh`: deploy na VPS, removido
- `app/Http/Middleware/TrustProxies.php`: ajustado para o balanceador em 2021; o upgrade de 2023 voltou ao padrão

### Rastros

- `contexto/slack/arquitetura.md` (2021-06-07): anúncio do fim da migração
- `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): descreve a infraestrutura na AWS
