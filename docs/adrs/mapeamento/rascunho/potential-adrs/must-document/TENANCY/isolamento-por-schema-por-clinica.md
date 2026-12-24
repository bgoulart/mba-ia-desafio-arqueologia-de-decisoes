> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Isolamento entre clínicas com um schema do PostgreSQL por clínica

**ID**: C03  
**Módulo**: TENANCY  
**Categoria**: Arquitetura / Segurança  
**Prioridade**: Deve documentar (pontuação: 145)  
**Data da decisão (proposta)**: 2019-04-02 (ata de kickoff)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Cada clínica tinha um schema clinica_<slug> com as tabelas do dia a dia; um middleware trocava o search_path por requisição e um comando tenants:migrate migrava schema por schema. O motivo registrado é a orientação do advogado sobre a LGPD: isolar da forma mais forte viável para que um filtro esquecido não exponha pacientes de outra clínica. Vigorou até 2022 e foi substituído por C12.

## Por que pode merecer uma ADR

- **Impacto**: Moldou migrations, comandos, jobs, API (cabeçalho X-Clinica) e a tabela de tokens.
- **Trade-offs**: Isolamento forte em troca de tempo de migration proporcional ao número de clínicas, que levou ao incidente de 2022-04-12 (380 schemas, cerca de 5h30).
- **3 Es**: estrutural, evidente e estável segundo os fatos acima (até ser substituída).

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 3b304c1 | 2019-05-06 | Rafael Lima | wip tenancy |
| 7a4da6a | 2019-05-08 | Rafael Lima | schema por clinica: migrations da clinica separadas e search_path no middleware |
| 797ec44 | 2019-05-10 | Rafael Lima | comando tenants:migrate |
| 47031f4 | 2019-05-17 | Rafael Lima | comando pra criar clinica nova (tenants:criar) |
| 827eee1 | 2020-12-02 | Rafael Lima | tenants:migrate segue se um schema falhar |
| 827b1b7 | 2022-06-28 | Rafael Lima | refactor: remove schema por clínica |

### Rastros

- contexto/atas/2019-04-02-kickoff-tecnico.md (seção 3)
- docs/ARQUITETURA.md (Banco de dados e clínicas)
- contexto/slack/arquitetura.md (2019-05-14)
- docs/postmortems/2022-04-12-deploy-travado.md

### Arquivos no HEAD

- [`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`](../../../../../../../database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php) (linhas 11-13): remoção da coluna schema, marco do fim do modelo
- [`docs/ARQUITETURA.md`](../../../../../../../docs/ARQUITETURA.md) (linhas 28-28): motivo registrado em 2019

`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php:11`

```php
        Schema::table('tenants', function (Blueprint $table) {
            $table->dropColumn('schema');
        });
```

`docs/ARQUITETURA.md:28`

```
O isolamento por schema existe por causa da LGPD. Os dados de saúde de uma clínica nunca ficam na mesma tabela que os de outra, então um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica. Essa foi a orientação do advogado da empresa.
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2022-06-28 (827b1b7)
- Última alteração: 2023-01-10 (97ab0bf, "style: aplica o pint em todo o código")
- Commits que os tocaram: 2

## Alternativas registradas nas fontes

- Banco único com coluna clinica_id: descartada na ata pelo risco de vazamento por consulta sem filtro.

## Needs Input

- Nada pendente sobre motivo e alternativas.

## Relações propostas

- C12 (superseded by): schema único com tenant_id.

## Notas

Arquivos do modelo não existem no HEAD; recuperáveis pelo histórico: app/Tenancy/GerenciadorSchemas.php, app/Http/Middleware/DefinirSchemaTenant.php, app/Console/Commands/TenantsMigrate.php (removidos em 827b1b7).
