# ADR-015: Integrar o WhatsApp direto pela Cloud API da Meta

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - depends on [ADR-014: WhatsApp como canal principal, com SMS de fallback](./ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md)

## Contexto

Para enviar lembretes por WhatsApp era preciso escolher entre a API da Meta e um provedor intermediário, que um integrante do time supunha ser o caminho mais comum.

## Opções consideradas

- Contratar um BSP, provedor intermediário. Dois foram olhados e descartados.
- Cloud API da Meta direta (adotada).

## Decisão

Chamar a Cloud API da Meta diretamente. Os BSPs cobravam por mensagem além do que a Meta já cobra e seriam mais um intermediário guardando dado de paciente.

## Consequências

### Positivas

- A integração é um modelo aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

### Negativas

- Needs Input: que capacidades de um BSP o time abriu mão e que custo de operação assumiu.

## Evidências

### Commits

- `174d1ba` (2023-09-05): canal WhatsApp pela Cloud API

### Arquivos

- `app/Lembretes/Canais/WhatsAppCloud.php`: chamada à Graph API

### Rastros

- `contexto/slack/geral.md` (2023-09-12): alternativas e motivo
