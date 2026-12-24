# Plano de implementação: ADRs reconstruídas

**Pré-requisitos:**
- F01 concluída: inventário de evidências, divergências e lacunas em `docs/adrs/mapeamento/`
- F02 concluída: lista de decisões aprovada pelo usuário
- Clone completo do repositório, com o commit base `683762f` na `main`
- Plugin `adrs-management` do marketplace `fullcycle-claude-marketplace`
- O `.gitignore` modificado localmente fica fora dos commits; sem rebase, squash ou push

### Stage 1: Rascunhos

**1. Insumos por decisão** - Conferir que a lista está aprovada e completa e montar, para cada decisão, um insumo com as evidências já verificadas no inventário. Decisão incompleta volta para a F02.

**2. Geração dos rascunhos** - Produzir um rascunho por decisão com o `adr-generate`, na área não versionada definida no spec.

### Stage 2: Redação conferida

**3. Conversão para o modelo** - Reescrever cada rascunho no modelo do spec, retirando o que o plugin acrescentou sem fonte e corrigindo status, data e marcação de lacunas.

**4. Evidências e datas** - Acrescentar commits, arquivos e rastros a cada ADR e ancorar a data em uma dessas evidências, dentro da janela da decisão.

**5. Conferência frase por frase** - Confrontar cada afirmação com a fonte citada, marcar lacunas como Needs Input, registrar divergências e anotar os erros da IA com evidência e correção.

### Stage 3: Numeração e relações

**6. Ordenação e numeração** - Ordenar as ADRs por data, atribuir os números e gravar os arquivos finais em `docs/adrs/`.

**7. Relações** - Comparar as relações previstas na F02 com as propostas do `adr-link`, manter apenas as sustentadas por fonte e gravá-las com link e status coerentes.

### Stage 4: Fechamento

**8. Conferência do conjunto** - Aplicar todas as conferências do spec ao conjunto final, corrigir as falhas e repetir até não restar pendência.

**9. Registro e commit** - Concluir o registro de conferência e versionar as ADRs, o registro e os erros da IA, por cima do histórico.
