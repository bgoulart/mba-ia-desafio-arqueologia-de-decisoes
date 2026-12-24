> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Lembretes por SMS (Twilio) atrás da interface CanalLembrete

**ID**: C05  
**Módulo**: LEMBRETES  
**Categoria**: Arquitetura / Integração  
**Prioridade**: Deve documentar (pontuação: 110)  
**Data da decisão (proposta)**: 2020-03-10 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Pacientes não liam e-mail e as faltas subiram (22% em fevereiro de 2020 numa parceira). O time adotou SMS por provedor externo (Twilio) e, pensando em WhatsApp, fez o job depender de uma interface CanalLembrete, com um canal global configurado no .env. O e-mail virou uma implementação e foi apagado só em 5b4aca3 (2023-12-05).

## Por que pode merecer uma ADR

- **Impacto**: Define o ponto de extensão dos canais e a primeira integração externa de mensagens.
- **Trade-offs**: Custo por mensagem em troca de alcance; mais uma camada de abstração.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 850b301 | 2020-03-10 | Rafael Lima | interface de canal pros lembretes |
| 8aad430 | 2020-03-12 | Marcos Teixeira | canal de sms (twilio) |
| ecca671 | 2020-03-16 | Marcos Teixeira | config dos lembretes no env |
| 8e6ba6a | 2020-07-08 | Marcos Teixeira | canal log pros lembretes em dev |
| 13eb367 | 2020-09-09 | Marcos Teixeira | corrige telefone sem ddd no sms |
| 5b4aca3 | 2023-12-05 | Juliana Prado | chore: remove canal de e-mail dos lembretes |

### Rastros

- contexto/slack/arquitetura.md (2020-03-10 a 2020-03-16)
- contexto/atas/2019-04-02-kickoff-tecnico.md (e-mail no MVP)

### Arquivos no HEAD

- [`app/Lembretes/CanalLembrete.php`](../../../../../../../app/Lembretes/CanalLembrete.php) (linhas 7-14): contrato dos canais
- [`app/Lembretes/Canais/SmsTwilio.php`](../../../../../../../app/Lembretes/Canais/SmsTwilio.php) (linhas 28-36): chamada HTTP ao Twilio

`app/Lembretes/CanalLembrete.php:7`

```php
interface CanalLembrete
{
    public function nome(): string;

    public function aceita(Paciente $paciente): bool;

    public function enviar(Paciente $paciente, string $mensagem): void;
}
```

`app/Lembretes/Canais/SmsTwilio.php:28`

```php
        Http::asForm()
            ->withBasicAuth($sid, $this->config['token'])
            ->timeout(10)
            ->post("https://api.twilio.com/2010-04-01/Accounts/{$sid}/Messages.json", [
                'From' => $this->config['from'],
                'To' => Telefone::e164($paciente->telefone),
                'Body' => $mensagem,
            ])
            ->throw();
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2020-03-10 (850b301)
- Última alteração: 2023-09-12 (16d93d2, "feat: whatsapp como canal principal com fallback para sms")
- Commits que os tocaram: 6

## Alternativas registradas nas fontes

- Continuar só com e-mail, ajustando texto e horário: descartada (Helena e Rafael).

## Needs Input

- Por que Twilio e não outro provedor, além de "API simples e tem número brasileiro".
- Motivo da remoção do código do canal de e-mail em 5b4aca3 (sem rastro).

## Relações propostas

- C15 (amended by): WhatsApp vira principal e SMS passa a fallback.
- C04 (relates to)

## Notas

Decisão que o avaliador pode separar em duas (interface de canal e provedor de SMS). Mantida única porque foram decididas na mesma conversa como uma só mudança.
