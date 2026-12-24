# Implementation Plan: README do processo

**Prerequisites:**
- F02 a F06 concluídas (e F01, pelo fecho de dependências)
- `docs/adrs/mapeamento/erros-da-ia.md` atualizado até a última etapa
- Acesso aos registros das sessões de IA usadas no trabalho
- git e o histórico completo do repositório

### Stage 1: Levantamento

**1. Fatos do processo** - Reunir, a partir dos registros das sessões, do histórico do git e dos artefatos produzidos, as ferramentas usadas, a ordem de trabalho, os prompts candidatos e os erros registrados. Se faltarem prompts ou erros para o mínimo, avisar o usuário antes de escrever (ver spec, seção 4).

### Stage 2: Escrita e conferência

**2. README da raiz** - Substituir o conteúdo do `README.md` seguindo a estrutura e as regras de conteúdo da spec.

**3. Conferência** - Conferir prompts, erros, links, hashes, caminhos e descartes contra as suas fontes e corrigir o que divergir.

**4. Commit da etapa** - Registrar a etapa em um único commit por cima do histórico, sem incluir o `.gitignore` local e sem push.
