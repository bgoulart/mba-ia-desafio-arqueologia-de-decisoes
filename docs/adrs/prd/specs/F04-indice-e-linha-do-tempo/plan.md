# Plano de implementação: Índice e linha do tempo

**Pré-requisitos:**
- F02 concluída, com a lista aprovada e os descartes registrados
- F03 concluída, com as ADRs em `docs/adrs/`, numeração final e relações revisadas
- git e o clone completo do repositório
- Nenhuma variável de ambiente ou configuração

### Stage 1: Coleta

**1. Metadados das ADRs** - Levantar, a partir dos próprios arquivos das ADRs, número, título, status, data, link e relações de cada uma. Inconsistências voltam para F03, conforme o tratamento de erros da spec.

**2. Descartes da triagem** - Reunir os candidatos descartados em F02 com suas evidências e avaliações, confirmando cada hash e caminho no git.

### Stage 2: Escrita do índice

**3. Linha do tempo** - Criar o índice com a apresentação e a tabela cronológica, seguindo os contratos do documento da spec.

**4. Grafo de relações** - Acrescentar o diagrama Mermaid com as relações levantadas, seguindo a seção 5 da spec.

**5. Candidatos descartados** - Acrescentar a tabela de descartes com evidência e justificativa pelos 3 Es.

### Stage 3: Fechamento

**6. Conferência e registro** - Executar as conferências da spec e os quality gates, registrar eventuais erros da IA e fazer um único commit da etapa, sem incluir o `.gitignore` e sem push. Avisar o usuário de que a renderização no GitHub deve ser olhada depois do push dele.
