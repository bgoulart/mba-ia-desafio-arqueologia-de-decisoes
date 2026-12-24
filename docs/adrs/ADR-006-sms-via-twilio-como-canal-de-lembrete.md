# ADR-006: SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-005: Canais de lembrete atrás de uma interface](./ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
  - amended by [ADR-014: WhatsApp como canal principal, com SMS de fallback](./ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md)

## Contexto

As clínicas relatavam que o paciente não lia e-mail; uma delas mediu 22% de faltas em fevereiro de 2020. Muitas pediam SMS e várias pediam WhatsApp.

## Opções consideradas

- Manter só e-mail, melhorando texto e horário, com um segundo envio. Descartada porque o paciente não abria o e-mail e o problema não era o horário.
- WhatsApp oficial. Adiada por ser burocrático na época.
- SMS por provedor externo, Twilio (adotada).
- Needs Input: que outros provedores de SMS foram comparados.

## Decisão

Enviar lembretes por SMS usando a Twilio, escolhida por ter API simples e número brasileiro. O canal era único para todas as clínicas, escolhido por variável de ambiente.

## Consequências

### Positivas

- O SMS pôde ser feito rápido e foi para produção nas três parceiras em 16/03/2020.

### Negativas

- Cada mensagem tem custo.
- O envio passou a depender de um terceiro: em março de 2024, a instabilidade do provedor deixou jobs presos e repetidos.
- Segundo relato de 2023, o paciente lê muito menos SMS que WhatsApp.

## Evidências

### Commits

- `8aad430` (2020-03-12): adiciona o canal SMS com a Twilio

### Arquivos

- `app/Lembretes/Canais/SmsTwilio.php`: chamada à API da Twilio
- `config/lembretes.php`: credenciais do canal

### Rastros

- `contexto/slack/arquitetura.md` (2020-03-10): contexto, alternativas e decisão
- `contexto/slack/arquitetura.md` (2024-03-12): instabilidade do provedor
- `contexto/slack/geral.md` (2023-09-12): custo e leitura do SMS
