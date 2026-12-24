# ADR-016: Retirar o e-mail dos canais de lembrete

- **Status:** Accepted
- **Data:** 2023-12-05
- **Relações:**
  - relates to [ADR-005: Canais de lembrete atrás de uma interface](./ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
  - relates to [ADR-014: WhatsApp como canal principal, com SMS de fallback](./ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md)

## Contexto

O e-mail era o canal previsto no MVP. Com a chegada do SMS, passou a ser uma das opções de configuração. Em setembro de 2023, a configuração de canal único foi trocada pela lista WhatsApp e SMS, e o código do e-mail ficou sem uso até ser removido.

## Opções consideradas

- Remover o canal de e-mail (adotada).
- Needs Input: se manter o e-mail, por exemplo como fallback, foi considerado.

## Decisão

Retirar o e-mail dos lembretes e apagar o canal. Needs Input: por que o e-mail foi retirado. O commit e os rastros não registram o motivo.

## Consequências

### Positivas

- Needs Input: que benefício se esperava com a remoção.

### Negativas

- Os canais que restaram exigem telefone: paciente sem telefone não tem por onde receber o lembrete.

## Evidências

### Commits

- `16d93d2` (2023-09-12): a lista de canais passa a ser WhatsApp e SMS
- `5b4aca3` (2023-12-05): apaga o canal de e-mail

### Arquivos

- `app/Lembretes/Canais/EmailCanal.php`: canal removido
- `config/lembretes.php`: lista atual de canais

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): e-mail no escopo do MVP
- `contexto/slack/arquitetura.md` (2020-03-10): e-mail passa a ser uma implementação
