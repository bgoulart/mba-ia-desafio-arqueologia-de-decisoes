# Plano de implementação: F08. Verificação final

**Pré-requisitos:**
- F01 a F07 concluídas e commitadas na `main`.
- Git e Docker disponíveis; nada de Java instalado no host.
- Autorização do usuário para os downloads da compilação dos diagramas.
- Nenhuma variável de ambiente ou arquivo de configuração.

### Etapa 1: Preparação

**1. Estado do repositório** - Confirmar que os artefatos finais estão commitados na `main` e anotar o commit que será verificado. Se o commit base não for ancestral, parar e avisar o usuário.

**2. Lista de critérios** - Montar o esqueleto do relatório a partir da Seção 9 do PRD, uma linha por critério com o texto literal, conforme as regras da especificação.

### Etapa 2: Conferência

**3. Restrições do git e compilação** - Conferir escopo, histórico, commits, ausência de push e a compilação dos três diagramas, anotando cada saída como evidência.

**4. Critérios por funcionalidade** - Conferir os critérios de F01 a F07 sobre o universo completo de cada um, incluindo todos os hashes, caminhos e links citados.

**5. Critérios de integração** - Cruzar inventário, triagem, ADRs, índice, HLD, C4 e README e registrar cada divergência com os dois trechos em conflito.

### Etapa 3: Relatório

**6. Entrega e correções** - Entregar o relatório ao usuário, devolver cada falha à funcionalidade de origem e repetir a verificação inteira até não restar reprovação.

**7. Fechamento** - Commitar o relatório como a etapa de F08, conferir de novo as restrições do git e informar ao usuário as pendências e que o push é dele.
