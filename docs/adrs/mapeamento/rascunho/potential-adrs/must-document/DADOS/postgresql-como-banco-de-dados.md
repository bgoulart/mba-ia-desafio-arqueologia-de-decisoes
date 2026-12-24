> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: PostgreSQL como banco de dados do sistema

**ID**: C02  
**Módulo**: DADOS  
**Categoria**: Tecnologia  
**Prioridade**: Deve documentar (pontuação: 150)  
**Data da decisão (proposta)**: 2019-04-02 (ata de kickoff)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

O banco é PostgreSQL desde o primeiro commit. A ata diz apenas "Banco: Postgres (o Rafael já deixou configurado)". Em 2021 passou a ser o RDS (Slack) e no compose evoluiu de 11 para 16.

## Por que pode merecer uma ADR

- **Impacto**: Toda persistência depende dele; o isolamento por schema (C03) usava recurso específico do Postgres, e a busca por nome usa ILIKE.
- **Trade-offs**: Não há comparação registrada com outro banco.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| c5c258b | 2019-04-01 | Rafael Lima | projeto inicial (laravel 5.8) |
| c83bd4a | 2024-05-14 | Rafael Lima | chore(infra): postgres 16 |

### Rastros

- contexto/atas/2019-04-02-kickoff-tecnico.md (Outros pontos de stack)
- docs/ARQUITETURA.md (Banco de dados)
- contexto/slack/arquitetura.md (2020-02-12, 2021-06-07)

### Arquivos no HEAD

- [`config/database.php`](../../../../../../../config/database.php) (linhas 66-77): conexão padrão
- [`docker-compose.yml`](../../../../../../../docker-compose.yml) (linhas 49-56): container postgres (16 no desenvolvimento)

`config/database.php:66`

```php
        'pgsql' => [
            'driver' => 'pgsql',
            'url' => env('DATABASE_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '5432'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => 'utf8',
            'prefix' => '',
            'prefix_indexes' => true,
            'search_path' => 'public',
```

`docker-compose.yml:49`

```
    image: postgres:16.15-alpine
    environment:
      POSTGRES_DB: horalis
      POSTGRES_USER: horalis
      POSTGRES_PASSWORD: horalis
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./docker/postgres:/docker-entrypoint-initdb.d:ro
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2025-11-18 (989d7cc, "chore: imagens do compose com tag fixa")
- Commits que os tocaram: 21

## Alternativas registradas nas fontes

- **Needs Input**: nenhuma fonte registra alternativas.

## Needs Input

- Por que PostgreSQL e não outro banco. Que alternativas foram consideradas.

## Relações propostas

- C03 (relates to)
- C12 (relates to)

## Notas

Candidato de categoria universal (infraestrutura). Risco de virar uma ADR quase toda Needs Input. Os upgrades de versão não são matéria de ADR.
