# Contract: Índice e linha do tempo

*Gerado pela spec-writer. Edições manuais são sobrescritas na regeneração.*

## Prerequisites

Estas condições descrevem o ambiente em que os itens deste contrato são exercitados. Produzi-las faz parte da entrega, junto com o próprio documento: um contrato cujos pré-requisitos ainda não foram atendidos não está reprovado, está em construção. Depois da entrega, uma condição ausente interrompe a execução dos itens até ser restaurada.

**Runtime services:**
- git disponível no terminal, sobre um clone completo (sem `--depth`) com a branch `main`
- um leitor de arquivos de texto
- um navegador com acesso ao fork no GitHub, usado só por `DOC-RELACOES-04`

**Static inputs:**
- `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` — de 8 a 16 ADRs de F03, numeradas de 001 sem buracos, com título, status, data e relações nos metadados. Used by: DOC-LINHA-01, DOC-LINHA-02, DOC-LINHA-03, DOC-RELACOES-02, DOC-RELACOES-03.
- registro de triagem de F02, em `docs/adrs/triagem/triagem-de-candidatos.md` — lista aprovada com os candidatos descartados, cada um com evidência e avaliação dos 3 Es. Used by: DOC-DESCARTES-02.

**Configuration:**
- os comandos são executados na raiz do repositório
- o repositório tem o commit base `683762f`

**External dependencies:**
- GitHub, para a renderização do Mermaid depois do push feito pelo usuário. Used by: DOC-RELACOES-04.

## Quality gates

Cada gate precisa passar para a funcionalidade ser considerada pronta.

- **restricao-de-escopo** — `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` — saída vazia.
- **historico-intacto** — `git merge-base --is-ancestor 683762f main` — código de saída 0.

## Coverage Manifest

| PRD Acceptance Criterion | Covered by |
|---|---|
| Todas as ADRs aparecem em ordem, com número, título, status, data e link. | DOC-LINHA-01, DOC-LINHA-02, DOC-LINHA-03 |
| O Mermaid renderiza no GitHub e coincide com os metadados, sem faltas nem sobras. | DOC-RELACOES-01, DOC-RELACOES-02, DOC-RELACOES-03, DOC-RELACOES-04 |
| Há pelo menos 4 descartes, cada um com evidência e justificativa pelos 3 Es. | DOC-DESCARTES-01, CLI-DESCARTES-01, CLI-DESCARTES-02 |
| Os descartes de F02 aparecem no índice (F04). | DOC-DESCARTES-02 |
| Número, título, status, data, link e relações no índice (F04) são iguais aos das ADRs (F03). | DOC-LINHA-02, DOC-LINHA-03, DOC-RELACOES-02, DOC-RELACOES-03 |

## CLI

**Verification mode:** Executar o comando git na raiz do repositório e conferir a saída e o código de saída.

### Candidatos descartados

**Common given:** `docs/adrs/README.md` existe e tem a lista de candidatos descartados.

#### `CLI-DESCARTES-01` — hashes dos descartes existem
- given: (default)
- when: executar `git cat-file -e <hash>` para cada hash citado na lista
- then:
  - cada execução termina com código 0

#### `CLI-DESCARTES-02` — caminhos dos descartes existem
- given: (default)
- when: executar `git log main --oneline -- <caminho>` para cada caminho citado na lista
- then:
  - nenhuma execução tem saída vazia

## Document

**Verification mode:** Inspecionar `docs/adrs/README.md` e compará-lo com os arquivos do repositório.

### Linha do tempo

**Common given:** `docs/adrs/README.md` existe e as ADRs estão em `docs/adrs/`.

#### `DOC-LINHA-01` — todas as ADRs, em ordem
- given: (default)
- when: comparar a linha do tempo com os arquivos `docs/adrs/ADR-*.md`
- then:
  - cada arquivo de ADR tem exatamente uma entrada
  - nenhuma entrada fica sem arquivo correspondente
  - as entradas seguem a ordem crescente de número
  - as datas, lidas nessa ordem, nunca retrocedem

#### `DOC-LINHA-02` — campos iguais aos das ADRs
- given: (default)
- when: comparar cada entrada com a ADR correspondente
- then:
  - o número é o do nome do arquivo
  - o título é o da ADR
  - o status é o dos metadados, em inglês
  - a data é a dos metadados, no formato AAAA-MM-DD

#### `DOC-LINHA-03` — links válidos
- given: (default)
- when: resolver o link de cada entrada a partir de `docs/adrs/`
- then:
  - todo link aponta para um arquivo existente
  - o arquivo apontado é o da ADR daquela entrada

### Relações

**Common given:** `docs/adrs/README.md` existe e as ADRs declaram suas relações nos metadados.

#### `DOC-RELACOES-01` — um diagrama Mermaid bem formado
- given: (default)
- when: ler os blocos cercados do índice
- then:
  - há um bloco `mermaid` com o diagrama de relações
  - o bloco declara um grafo
  - os rótulos com pontuação estão entre aspas
  - toda aresta liga dois nós que correspondem a ADRs existentes

#### `DOC-RELACOES-02` — nenhuma relação falta
- given: (default)
- when: procurar no diagrama cada par de ADRs com relação nos metadados
- then:
  - todo par relacionado tem ao menos uma seta
  - o rótulo da seta é um termo de relação declarado para o par, ou o inverso dele
  - o sentido da seta concorda com o termo do rótulo

#### `DOC-RELACOES-03` — nenhuma seta sobra
- given: (default)
- when: procurar nos metadados a relação correspondente a cada seta do diagrama
- then:
  - toda seta tem uma relação declarada entre as duas ADRs

#### `DOC-RELACOES-04` — renderização no GitHub
- given: (default), e o usuário já fez o push da `main`
- when: abrir `docs/adrs/README.md` no GitHub
- then:
  - o diagrama aparece desenhado
  - nenhuma mensagem de erro do Mermaid é exibida
- notes: manual review only; depende do push, que é feito pelo usuário

### Candidatos descartados

**Common given:** `docs/adrs/README.md` existe e o registro de triagem de F02 está no repositório.

#### `DOC-DESCARTES-01` — quantidade, evidência e justificativa
- given: (default)
- when: ler a lista de candidatos descartados
- then:
  - há pelo menos 4 candidatos
  - cada candidato cita um hash de commit ou um rastro
  - cada candidato avalia os 3 Es: estrutural, evidente e estável
  - cada justificativa nomeia o E que não é atendido

#### `DOC-DESCARTES-02` — descartes iguais aos da triagem
- given: (default)
- when: comparar a lista com os descartes do registro de triagem de F02
- then:
  - todo descarte da triagem aparece no índice
  - o índice não traz descarte ausente da triagem
  - as evidências de cada candidato concordam com as da triagem
  - a avaliação dos 3 Es de cada candidato concorda com a da triagem
