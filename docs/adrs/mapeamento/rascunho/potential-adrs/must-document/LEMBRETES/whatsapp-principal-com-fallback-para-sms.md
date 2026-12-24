> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: WhatsApp (Cloud API da Meta) como canal principal com fallback para SMS

**ID**: C15  
**Módulo**: LEMBRETES  
**Categoria**: Arquitetura / Integração  
**Prioridade**: Deve documentar (pontuação: 115)  
**Data da decisão (proposta)**: 2023-09-12 (Slack #arquitetura (anúncio) e commit)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Após piloto em 40 clínicas (faltas de 18% para 11%), o WhatsApp virou o canal principal. Só vai para paciente com aceita_whatsapp; sem aceite ou com falha, sai SMS. Integração direta com a Cloud API e template aprovado na Meta.

## Por que pode merecer uma ADR

- **Impacto**: Segunda integração externa, com consentimento no cadastro.
- **Trade-offs**: Dependência de template aprovado pela Meta; manter dois provedores.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 174d1ba | 2023-09-05 | Marcos Teixeira | feat: canal de whatsapp pela cloud api |
| e1dc55f | 2023-09-06 | Beatriz Nogueira | feat: opt-in de whatsapp no cadastro do paciente |
| 16d93d2 | 2023-09-12 | Marcos Teixeira | feat: whatsapp como canal principal com fallback para sms |
| 0e38e8f | 2023-09-19 | Marcos Teixeira | test: fallback dos canais de lembrete |

### Rastros

- contexto/slack/arquitetura.md (2023-09-12)

### Arquivos no HEAD

- [`app/Lembretes/CanalComFallback.php`](../../../../../../../app/Lembretes/CanalComFallback.php) (linhas 32-59): cadeia de fallback
- [`config/lembretes.php`](../../../../../../../config/lembretes.php) (linhas 7-7): ordem dos canais
- [`app/Lembretes/Canais/WhatsAppCloud.php`](../../../../../../../app/Lembretes/Canais/WhatsAppCloud.php) (linhas 19-22): exige opt-in

`app/Lembretes/CanalComFallback.php:32`

```php
    public function enviar(Paciente $paciente, string $mensagem): void
    {
        $ultimaFalha = null;

        foreach ($this->canais as $canal) {
            if (! $canal->aceita($paciente)) {
                continue;
            }

            try {
                $canal->enviar($paciente, $mensagem);

                return;
            } catch (Throwable $e) {
                $ultimaFalha = $e;

                Log::warning("Falha ao enviar lembrete por {$canal->nome()}", [
                    'paciente_id' => $paciente->id,
                    'erro' => $e->getMessage(),
                ]);
            }
        }

        throw new FalhaNoEnvioDoLembrete(
            "Nenhum canal conseguiu enviar o lembrete do paciente {$paciente->id}.",
            0,
            $ultimaFalha
        );
```

`config/lembretes.php:7`

```php
    'canais' => ['whatsapp', 'sms'],
```

`app/Lembretes/Canais/WhatsAppCloud.php:19`

```php
    public function aceita(Paciente $paciente): bool
    {
        return $paciente->aceita_whatsapp && ! empty($paciente->telefone);
    }
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2020-03-12 (8aad430)
- Última alteração: 2023-09-12 (16d93d2, "feat: whatsapp como canal principal com fallback para sms")
- Commits que os tocaram: 7

## Alternativas registradas nas fontes

- Ficar só com SMS: descartada (caro por mensagem e menos lido).
- BSP intermediário: descartada (dois avaliados; custo adicional por mensagem e mais um intermediário com dados de paciente).

## Needs Input

- Opt-in pelo app: prometido para a próxima versão, mas não há rota da API para isso no HEAD.

## Relações propostas

- C05 (amends, depends on)

## Notas

O WhatsApp chega como mais uma implementação de CanalLembrete.
