# Plano de implementação: Diagramas C4

**Pré-requisitos:**
- F01 e F05 concluídas: retrato do HEAD em `docs/adrs/mapeamento/` e `docs/HLD.md`.
- Docker em funcionamento e acesso à rede.
- Plugin `diagrams-generator` instalado.
- Autorização do usuário para os downloads (premissa P4 do `spec.md`).

### Etapa 1: Contexto e ambiente de compilação

**1. Entrada do gerador** - Reunir o retrato do HEAD e as listas do HLD em uma entrada única para o gerador de C4, com a indicação do que foi removido do sistema e não pode aparecer.

**2. Rascunho** - Executar o gerador sem imagens, com saída em `docs/c4/`, e descartar o nível 4 e o relatório de análise.

**3. C1** - Conferir cada pessoa, sistema externo e relação contra o HEAD e o HLD, corrigir o rascunho e gravar o arquivo com o nome definido no `spec.md`.

**4. Compilação do C1** - Pedir a confirmação do download, preparar o contêiner descartável e compilar o C1 antes de seguir, conforme as Seções 3 e 6 do `spec.md`.

### Etapa 2: Containers e componentes

**5. C2** - Conferir containers, tecnologias e protocolos, garantir que nenhum container atual fique de fora e compilar o arquivo.

**6. C3** - Conferir os componentes do container da aplicação contra o código e o HLD e compilar o arquivo.

### Etapa 3: Fechamento

**7. Coerência entre os níveis** - Comparar os três diagramas entre si, com o HLD e com o retrato do HEAD, devolvendo à origem o que divergir e registrando os erros da IA.

**8. Compilação final e limpeza** - Compilar os três juntos, remover o contêiner e as sobras do gerador, confirmar os quality gates e encerrar a etapa em um commit próprio.
