# Plano de implementação: Triagem de candidatos

**Pré-requisitos:**
- Saídas da F01 em `docs/adrs/mapeamento/`, conferidas e commitadas.
- Git e clone completo do repositório, com o commit base `683762f`.
- Usuário disponível para aprovar a lista.

### Stage 1: Avaliação

**1. Critérios** - Registrar os 3 Es e os critérios de exclusão, com a origem de cada um, conforme a seção 6 e a premissa 1 do spec.

**2. Levantamento de candidatos** - Derivar os candidatos do inventário, das divergências e das lacunas, separando os que juntam mais de uma decisão.

**3. Vereditos** - Avaliar cada candidato nos 3 Es e nos critérios de exclusão e atribuir o veredito, respeitando as contagens do PRD.

### Stage 2: Detalhamento e conferência

**4. Janelas, datas e relações** - Completar o detalhamento dos selecionados e dos descartados conforme o spec.

**5. Conferência nas fontes** - Conferir cada hash, caminho, data e referência, corrigir o que falhar e registrar os erros da IA.

### Stage 3: Aprovação

**6. Apresentação** - Apresentar a tabela ao usuário, apontando os critérios de exclusão usados, e aplicar os cortes e acréscimos pedidos, repetindo a conferência no que mudar.

**7. Registro e commit** - Registrar a aprovação no arquivo e commitar a etapa por cima do histórico, sem o `.gitignore` local e sem push, antes de iniciar a F03.
