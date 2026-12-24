# ADR-008: Tokens opacos do Sanctum para autenticar o app

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-007: API REST versionada na URL para o app do paciente](./ADR-007-api-rest-versionada-na-url.md)
  - relates to [ADR-013: Schema único com coluna de clínica e escopo global](./ADR-013-schema-unico-com-coluna-tenant-id.md)

## Contexto

O paciente passaria a entrar no sistema pelo app. Era preciso poder derrubar o acesso, por exemplo quando o paciente perde o celular.

## Opções consideradas

- JWT com pacote de terceiro. Descartada porque revogar exigiria lista de bloqueio ou token curto com renovação, reinventando sessão sobre JWT.
- Sanctum, com token opaco guardado no banco (adotada).

## Decisão

Autenticar o app com Laravel Sanctum, um token por dispositivo. Revogar é apagar a linha, e a biblioteca é oficial do Laravel.

## Consequências

### Positivas

- A revogação é apagar o registro do token.
- Há uma dependência de terceiro a menos.

### Negativas

- Enquanto havia um schema por clínica, a tabela de tokens ficava no schema da clínica, e o app precisava enviar o identificador da clínica em um cabeçalho. Após a unificação, a API passou a identificar a clínica pelo dono do token.

## Evidências

### Commits

- `4381c6b` (2021-03-02): instala o Sanctum
- `e75f608` (2021-03-04): login do paciente por token
- `9356b12` (2022-07-12): a clínica passa a ser identificada pelo dono do token

### Arquivos

- `app/Http/Controllers/Api/V1/AuthController.php`: emissão do token
- `config/sanctum.php`: configuração do Sanctum

### Rastros

- `contexto/slack/arquitetura.md` (2021-02-17): alternativas e motivo
- `contexto/slack/arquitetura.md` (2021-02-18): token no schema da clínica e cabeçalho
