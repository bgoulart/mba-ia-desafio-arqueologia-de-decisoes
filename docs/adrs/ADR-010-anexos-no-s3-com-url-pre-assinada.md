# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-009: Hospedar a produção na AWS no lugar da VPS](./ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011: Sessões do painel no Redis](./ADR-011-sessoes-no-redis.md)

## Contexto

Com a segunda instância da aplicação, um anexo enviado a uma instância dava erro 404 ao ser aberto pela outra, porque ficava no disco local do servidor.

## Opções consideradas

- Anexos no S3, com download por URL pré-assinada (adotada).
- Needs Input: se outra forma de compartilhar arquivos entre instâncias foi considerada. A segunda instância foi retirada só de forma temporária.

## Decisão

Guardar os anexos no S3 e entregá-los por URL pré-assinada que expira em poucos minutos, sem que o arquivo fique público. O bucket tem bloqueio de acesso público e criptografia, e a aplicação só pode ler e gravar.

## Consequências

### Positivas

- Upload e download passaram a funcionar alternando entre instâncias.
- O arquivo nunca fica público.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos do disco local.
- O ambiente de desenvolvimento passou a precisar de um serviço que simula o S3.

## Evidências

### Commits

- `72295a3` (2021-08-10): disco s3 e serviço local no compose
- `1eec607` (2021-08-11): anexos no S3 com URL temporária
- `220dd2e` (2021-08-12): comando para copiar os arquivos antigos

### Arquivos

- `app/Anexos/ArmazenamentoAnexos.php`: gravação e URL temporária de 10 minutos
- `config/filesystems.php`: disco s3

### Rastros

- `contexto/slack/arquitetura.md` (2021-08-10): problema e decisão
- `contexto/slack/arquitetura.md` (2021-08-18): cópia dos arquivos e teste
