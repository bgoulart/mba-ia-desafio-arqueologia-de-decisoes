# Plano de implementação: HLD do estado atual

**Prerequisites:**
- Clone completo do repositório, na branch `main`, com o commit base `683762f` como ancestral.
- `git` e Docker Compose disponíveis para comandos de leitura.
- F01 concluída, com o retrato do HEAD em `docs/adrs/mapeamento/`.
- F03 concluída, com as ADRs em `docs/adrs/`.

### Fase 1: Levantamento

**1. Base de entrada** - Ler o retrato do HEAD, as divergências, as lacunas e as mudanças desfeitas da F01, e montar a lista das ADRs vigentes com suas escolhas, motivos, consequências e marcações `Needs Input`.

**2. Conferência no código** - Reconferir o retrato nos pontos de leitura da seção 4 da especificação e levantar o que a F01 não fornece. Divergências e itens não confirmados ficam anotados.

### Fase 2: Escrita

**3. Estrutura e listas** - Criar o documento com as 10 seções e preencher objetivo técnico, arquitetura geral e componentes, incluindo as listas que a F06 consome (seção 5 da especificação).

**4. Comportamento e dados** - Escrever fluxo de requisição, modelo de dados e interfaces públicas a partir do código.

**5. Qualidades e riscos** - Escrever escalabilidade, segurança e observabilidade, e reunir na seção de riscos os problemas encontrados, sem alterar o código.

**6. Ligação com as ADRs** - Inserir os links das ADRs vigentes junto das escolhas descritas e ajustar motivos e consequências para que concordem com elas.

### Fase 3: Conferência e entrega

**7. Conferência** - Executar as conferências da seção 7 da especificação, reler o documento afirmação por afirmação e registrar em `erros-da-ia.md` os erros da IA, com evidência e correção.

**8. Commit da etapa** - Rodar os quality gates e criar um commit só com os arquivos desta etapa, deixando o `.gitignore` de fora.
