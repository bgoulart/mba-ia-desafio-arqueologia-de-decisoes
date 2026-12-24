> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Sessões do painel no Redis em vez de arquivo

**ID**: C10  
**Módulo**: INFRA  
**Categoria**: Arquitetura  
**Prioridade**: Considerar (pontuação: 90)  
**Data da decisão (proposta)**: 2021-08-10 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

No mesmo incidente dos anexos, usuários eram deslogados ao trocar de instância. SESSION_DRIVER passou a redis, reaproveitando o ElastiCache. O commit também moveu o cache para redis, o que o Slack não menciona.

## Por que pode merecer uma ADR

- **Impacto**: Permite várias instâncias da aplicação.
- **Trade-offs**: Redis passa a ser ponto crítico para login, fila e cache.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 4e96d46 | 2021-08-17 | Thiago Fonseca | feat: sessões no redis |

### Rastros

- contexto/slack/arquitetura.md (2021-08-10, 2021-08-18)

### Arquivos no HEAD

- [`config/session.php`](../../../../../../../config/session.php) (linhas 21-21): driver padrão redis
- [`config/cache.php`](../../../../../../../config/cache.php) (linhas 18-18): cache padrão também redis

`config/session.php:21`

```php
    'driver' => env('SESSION_DRIVER', 'redis'),
```

`config/cache.php:18`

```php
    'default' => env('CACHE_DRIVER', 'redis'),
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2023-07-11 (40d1dc9, "chore: upgrade para laravel 10 e php 8.2")
- Commits que os tocaram: 7

## Alternativas registradas nas fontes

- **Needs Input**: nenhuma fonte registra alternativas.

## Needs Input

- Se houve alternativa (afinidade no balanceador, sessão em banco).
- Motivo de o cache ter ido para o Redis no mesmo commit.

## Relações propostas

- C09 (relates to)
- C04 (relates to)

## Notas

Limítrofe: pode ser lido como ajuste de configuração. Mantido em "consider" porque muda onde fica o estado da aplicação e foi discutido como decisão.
