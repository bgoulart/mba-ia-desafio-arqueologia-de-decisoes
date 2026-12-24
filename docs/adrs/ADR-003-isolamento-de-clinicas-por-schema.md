# ADR-003: Isolar cada clínica em um schema próprio

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-013: Schema único com coluna de clínica e escopo global](./ADR-013-schema-unico-com-coluna-tenant-id.md)

## Contexto

O sistema guarda dados de saúde de pacientes de várias clínicas, tratados pela LGPD como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados da forma mais forte que fosse viável.

## Opções consideradas

- Um schema por clínica no mesmo banco (adotada).
- Banco único com coluna de clínica em cada tabela, filtrando nas consultas. Descartada porque basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Dar a cada clínica um schema próprio, com as mesmas tabelas, e apontar para o schema certo a cada requisição a partir do usuário logado. O motivo é impedir que um erro de programação exponha pacientes de uma clínica a outra.

## Consequências

### Positivas

- Uma consulta esquecida não enxergava dados de outra clínica.

### Negativas

- Foi preciso criar comandos próprios para migrar todos os schemas e para criar clínicas.
- O tempo de migration passou a crescer com o número de clínicas: em 12/04/2022, 380 schemas levaram cerca de 5h30, com erro 500 nas clínicas ainda não migradas.

## Evidências

### Commits

- `7a4da6a` (2019-05-08): separa as migrations da clínica e ajusta o search_path no middleware
- `797ec44` (2019-05-10): cria o comando de migração por schema
- `47031f4` (2019-05-17): cria o comando de clínica nova
- `827b1b7` (2022-06-28): remove o schema por clínica

### Arquivos

- `app/Tenancy/GerenciadorSchemas.php`: troca de schema, removido depois
- `app/Http/Middleware/DefinirSchemaTenant.php`: seleciona o schema por requisição, removido depois

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): orientação jurídica, decisão e alternativa
- `docs/ARQUITETURA.md` (2019-07-03): descreve o isolamento por schema
- `docs/postmortems/2022-04-12-deploy-travado.md` (2022-04-14): custo de migração com 380 schemas
