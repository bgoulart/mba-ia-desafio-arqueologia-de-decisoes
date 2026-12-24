# ADR-005: Canais de lembrete atrás de uma interface

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - relates to [ADR-016: Retirar o e-mail dos canais de lembrete](./ADR-016-remocao-do-canal-de-e-mail.md)

## Contexto

Ao decidir enviar SMS, já se previa que um dia haveria WhatsApp, e a CEO pediu que isso ficasse preparado. O job chamava o envio de e-mail diretamente.

## Opções consideradas

- Interface de canal, com o e-mail como uma das implementações (adotada).
- Job chamando o provedor direto. Rejeitada na mesma conversa, para que um canal futuro seja só mais uma implementação.

## Decisão

Criar a interface CanalLembrete, para o job não chamar o provedor diretamente. O e-mail vira uma implementação e o SMS outra; um canal futuro é mais uma.

## Consequências

### Positivas

- O WhatsApp entrou como mais uma implementação, quase sem mexer no job.

### Negativas

- Needs Input: que custo de indireção ou limitação da interface o time aceitou.

## Evidências

### Commits

- `850b301` (2020-03-10): cria a interface e o canal de e-mail

### Arquivos

- `app/Lembretes/CanalLembrete.php`: a interface
- `app/Lembretes/FabricaDeCanais.php`: montagem atual dos canais

### Rastros

- `contexto/slack/arquitetura.md` (2020-03-10): decisão e motivo
- `contexto/slack/geral.md` (2023-09-12): o WhatsApp reaproveita a interface
