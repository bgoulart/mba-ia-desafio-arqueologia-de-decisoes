# ADR-012: Criptografar CPF e notas clínicas por campo

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

A equipe avaliava juntar os dados de todas as clínicas. A DPO respondeu que isso não é proibido pela LGPD, mas retira a proteção que vinha da separação, e que CPF e notas clínicas deveriam ser gravados já criptografados antes da unificação.

## Opções consideradas

- Contar apenas com a criptografia em repouso do banco gerenciado. Rejeitada pela DPO, porque não protege contra acesso pela aplicação nem contra consultas.
- Criptografia por campo na aplicação, com hash com chave para a busca por CPF (adotada).

## Decisão

Gravar CPF e notas clínicas criptografados pela aplicação e manter ao lado um hash do CPF com chave própria para a busca. A recepção busca pacientes por CPF o tempo todo, e o valor criptografado não pode ser pesquisado.

## Consequências

### Positivas

- Quem lê a tabela diretamente não vê o CPF nem as notas.
- A busca por CPF continua funcionando pelo hash.

### Negativas

- O CPF não pode mais ser pesquisado diretamente.
- É preciso guardar chaves separadas do banco.
- Os dados existentes precisaram ser convertidos.

## Evidências

### Commits

- `1be1d22` (2022-05-10): casts de criptografia
- `98ff77d` (2022-05-12): busca por CPF com hash
- `1896d92` (2022-05-17): comando de conversão dos dados existentes

### Arquivos

- `app/Models/Paciente.php`: CPF criptografado e hash
- `app/Models/Agendamento.php`: notas clínicas criptografadas
- `app/Criptografia/HashCpf.php`: HMAC-SHA256 do CPF

### Rastros

- `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-04): orientação da DPO de 03/05 e aceite do CTO em 04/05
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): criptografia como condição da migração
