> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Efeitos colaterais de mudança de status via evento de domínio e listeners

**ID**: C14  
**Módulo**: AGENDA  
**Categoria**: Arquitetura  
**Prioridade**: Considerar (pontuação: 75)  
**Data da decisão (proposta)**: 2022-10-04 (commit)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Painel e API passaram a mudar status só por Agendamento::alterarStatus, que dispara AgendamentoStatusAlterado. Primeiro listener: log de auditoria; em 2023 entrou o aviso à lista de espera. Os listeners são síncronos.

## Por que pode merecer uma ADR

- **Impacto**: Painel, API e lista de espera dependem desse ponto de extensão.
- **Trade-offs**: Desacoplamento em troca de fluxo implícito.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 8aad4ed | 2022-10-04 | Marcos Teixeira | feat: evento de mudança de status do agendamento |
| 9c5c3ab | 2022-10-06 | Marcos Teixeira | feat: listener registra mudanças de status no log |
| 3f24942 | 2023-11-14 | Juliana Prado | feat: avisa a lista de espera quando um agendamento é cancelado |

### Rastros

- Nenhum rastro encontrado.

### Arquivos no HEAD

- [`app/Models/Agendamento.php`](../../../../../../../app/Models/Agendamento.php) (linhas 75-87): ponto único que dispara o evento
- [`app/Providers/EventServiceProvider.php`](../../../../../../../app/Providers/EventServiceProvider.php) (linhas 24-27): listeners registrados

`app/Models/Agendamento.php:75`

```php
    public function alterarStatus(string $status): void
    {
        $anterior = $this->status;

        if ($anterior === $status) {
            return;
        }

        $this->status = $status;
        $this->save();

        AgendamentoStatusAlterado::dispatch($this, $anterior);
    }
```

`app/Providers/EventServiceProvider.php:24`

```php
        AgendamentoStatusAlterado::class => [
            RegistrarMudancaDeStatus::class,
            AvisarListaEspera::class,
        ],
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2025-04-15 (c068e49, "fix: lembrete para agendamento confirmado")
- Commits que os tocaram: 19

## Alternativas registradas nas fontes

- **Needs Input**: nenhuma fonte registra alternativas.

## Needs Input

- Motivo e alternativas: não há nenhum rastro.

## Relações propostas

- Nenhuma relação sustentada pelas fontes.

## Notas

Decisão só visível no código. Avaliar se passa na regra dos 3 Es ou se é padrão idiomático do Laravel sem registro de decisão.
