# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

No kickoff técnico o banco aparece entre os outros pontos de stack, já configurado pelo CTO. O primeiro commit do repositório já sobe um PostgreSQL no ambiente de desenvolvimento.

## Opções consideradas

- PostgreSQL (adotada).
- Needs Input: se outro banco foi considerado. Nenhuma fonte cita alternativa.

## Decisão

Usar PostgreSQL. Needs Input: por que PostgreSQL. A ata registra apenas que o banco já estava configurado.

## Consequências

### Positivas

- O banco pôde ser usado como serviço gerenciado depois da mudança para a AWS.

### Negativas

- Needs Input: que custos ou limitações da escolha o time aceitou.

## Evidências

### Commits

- `c5c258b` (2019-04-01): o compose inicial já traz o serviço postgres
- `c83bd4a` (2024-05-14): sobe a versão do PostgreSQL para 16, mantendo a escolha

### Arquivos

- `docker-compose.yml`: serviço postgres
- `config/database.php`: conexão padrão pgsql

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): registra o Postgres como já configurado
- `contexto/slack/arquitetura.md` (2021-06-07): o banco passa a rodar em RDS
