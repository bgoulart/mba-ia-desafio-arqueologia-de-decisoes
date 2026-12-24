# ADR-014: WhatsApp como canal principal, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends [ADR-006: SMS via Twilio como canal de lembrete](./ADR-006-sms-via-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-005: Canais de lembrete atrás de uma interface](./ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
  - relates to [ADR-016: Retirar o e-mail dos canais de lembrete](./ADR-016-remocao-do-canal-de-e-mail.md)

## Contexto

O WhatsApp era pedido pelas clínicas desde 2020. Um piloto em 40 clínicas, em julho e agosto de 2023, reduziu as faltas de 18% para 11%.

## Opções consideradas

- Ficar só no SMS. Descartada porque o SMS é o cenário dos 18% do piloto, é caro por mensagem e é muito menos lido.
- WhatsApp como canal principal com SMS de fallback (adotada).

## Decisão

Enviar por WhatsApp a quem marcou o aceite; sem aceite, ou se a mensagem falhar, enviar SMS. Vale para todas as clínicas.

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11%.
- A mudança quase não mexeu no job.

### Negativas

- O WhatsApp depende do aceite do paciente, que na data do anúncio só podia ser registrado no painel.
- O SMS só é acionado quando o erro aparece no momento do envio: o sistema não acompanha a confirmação de entrega do WhatsApp.

## Evidências

### Commits

- `e1dc55f` (2023-09-06): aceite de WhatsApp no cadastro
- `16d93d2` (2023-09-12): cadeia WhatsApp e SMS
- `0e38e8f` (2023-09-19): testes do fallback

### Arquivos

- `app/Lembretes/CanalComFallback.php`: tenta os canais em ordem
- `config/lembretes.php`: ordem dos canais

### Rastros

- `contexto/slack/geral.md` (2023-09-12): anúncio, números e regra
