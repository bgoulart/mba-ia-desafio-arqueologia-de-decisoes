> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Envio assíncrono de lembretes por fila no Redis com worker dedicado

**ID**: C04  
**Módulo**: LEMBRETES  
**Categoria**: Arquitetura / Desempenho  
**Prioridade**: Deve documentar (pontuação: 145)  
**Data da decisão (proposta)**: 2020-02-12 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

O comando síncrono lembretes:enviar passou a levar 14 minutos com cron de 10 minutos, gerando lembretes duplicados. O time trocou o envio por fila Redis: lembretes:enfileirar apenas seleciona e despacha um job por lembrete, consumido por um worker dedicado. Entraram junto o withoutOverlapping e a trava no cache.

## Por que pode merecer uma ADR

- **Impacto**: Introduz o Redis e o processo worker na arquitetura.
- **Trade-offs**: Mais um serviço para operar em troca de tempo de execução curto e retentativas.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| e4cf1d5 | 2020-02-12 | Marcos Teixeira | redis e worker no docker-compose |
| 2fb26b9 | 2020-02-13 | Marcos Teixeira | job de envio do lembrete |
| d79772d | 2020-02-17 | Marcos Teixeira | lembretes:enviar vira lembretes:enfileirar |
| 6252025 | 2020-02-19 | Marcos Teixeira | tabela de failed jobs |
| 8142e75 | 2020-02-27 | Juliana Prado | evita lembrete duplicado na fila |
| d93c79b | 2021-06-15 | Thiago Fonseca | feat(infra): scheduler em contêiner próprio |
| 83763e2 | 2024-03-12 | Thiago Fonseca | chore: ajusta timeout, tries e backoff dos jobs |

### Rastros

- contexto/slack/arquitetura.md (2020-02-11 a 2020-02-18)
- contexto/atas/2019-04-02-kickoff-tecnico.md (lembretes por cron)
- contexto/slack/arquitetura.md (2019-06-03, envio síncrono)

### Arquivos no HEAD

- [`app/Jobs/EnviarLembreteAgendamento.php`](../../../../../../../app/Jobs/EnviarLembreteAgendamento.php) (linhas 13-26): job na fila notificacoes
- [`app/Console/Commands/EnfileirarLembretes.php`](../../../../../../../app/Console/Commands/EnfileirarLembretes.php) (linhas 33-36): trava contra despacho duplicado
- [`docker-compose.yml`](../../../../../../../docker-compose.yml) (linhas 40-46): worker e scheduler em containers separados

`app/Jobs/EnviarLembreteAgendamento.php:13`

```php
class EnviarLembreteAgendamento implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $tries = 3;

    public $timeout = 30;

    public $backoff = [30, 120, 300];

    public function __construct(public int $agendamentoId)
    {
        $this->onQueue('notificacoes');
    }
```

`app/Console/Commands/EnfileirarLembretes.php:33`

```php
                    if (Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())) {
                        EnviarLembreteAgendamento::dispatch($id);
                        $total++;
                    }
```

`docker-compose.yml:40`

```
  worker:
    <<: *app
    command: php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60

  scheduler:
    <<: *app
    command: php artisan schedule:work
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2025-11-18 (989d7cc, "chore: imagens do compose com tag fixa")
- Commits que os tocaram: 27

## Alternativas registradas nas fontes

- Apenas withoutOverlapping: resolve duplicação, não o atraso.
- Driver database: descartado por polling e lock no Postgres da VPS e dúvida sobre o schema.
- SQS: descartado porque o sistema não estava na AWS. A migração posterior para AWS (C08) não reabriu a discussão nas fontes.

## Needs Input

- Nada pendente sobre motivo e alternativas.

## Relações propostas

- C05 (relates to)
- C10 (relates to): o mesmo Redis guarda sessões.

## Notas

Trava anti-duplicação (8142e75) e ajuste de timeout/tries/backoff (83763e2) são detalhes desta decisão, não ADRs próprias.
