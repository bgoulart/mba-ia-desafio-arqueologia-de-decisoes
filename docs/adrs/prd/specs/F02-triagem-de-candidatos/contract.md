# Contract: Triagem de candidatos

*Gerado pelo spec-writer. Edições manuais são sobrescritas na regeneração.*

## Prerequisites

Estas condições descrevem o ambiente em que os itens são exercitados. Produzi-las faz parte da entrega, junto com os documentos; uma condição ainda não satisfeita indica trabalho em andamento. Depois da entrega, qualquer condição ausente interrompe a conferência até ser restaurada.

**Runtime services:**
- Git disponível na linha de comando, em um clone completo (sem `--depth`)

**Persistent state:**
- a branch `main` contém o commit base `683762f` e o histórico anterior a ele. Usado por: CLI-EVIDENCE-01, CLI-EVIDENCE-02, DOC-DATE-01
- a etapa de triagem está em um commit da `main`, referido como "commit da aprovação": o primeiro que contém o registro de aprovação. Usado por: CLI-APPROVAL-01

**Static inputs:**
- `docs/adrs/triagem/triagem-de-candidatos.md` — critérios, tabela de candidatos, selecionados, descartados e registro de aprovação. Usado por: DOC-EVAL-01, DOC-EVAL-02, DOC-SELECT-01, DOC-SELECT-02, DOC-SINGLE-01, DOC-TRACE-01, DOC-DATE-01, DOC-REL-01, DOC-APPROVAL-01, DOC-APPROVAL-02, CLI-EVIDENCE-01, CLI-EVIDENCE-02
- `docs/adrs/mapeamento/` — inventário de evidências, divergências e lacunas da F01. Usado por: DOC-TRACE-01

**External dependencies:**
- resposta do usuário responsável pela entrega sobre a lista apresentada. Usado por: DOC-APPROVAL-01, DOC-APPROVAL-02

## Quality gates

Cada gate deve passar para a funcionalidade ser considerada pronta.

- **restricao-de-escopo** — `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` — a saída é vazia.
- **historico-intacto** — `git merge-base --is-ancestor 683762f main` — o código de saída é 0.

## Coverage Manifest

| PRD Acceptance Criterion | Covered by |
|---|---|
| Cada candidato tem avaliação dos 3 Es e evidência. | DOC-EVAL-01, DOC-EVAL-02, CLI-EVIDENCE-01, CLI-EVIDENCE-02 |
| Há de 8 a 16 selecionados e pelo menos 4 descartados. | DOC-SELECT-01, DOC-SELECT-02 |
| O usuário aprovou a lista antes da primeira ADR. | DOC-APPROVAL-01, CLI-APPROVAL-01 |
| Todo candidato de F02 aponta para itens do inventário, das divergências ou das lacunas de F01. | DOC-TRACE-01 |

## CLI

**Verification mode:** Executar o comando git no repositório com os valores citados nos documentos; conferir a saída padrão e o código de saída.

### Evidências

**Common given:** os hashes e caminhos citados em `docs/adrs/triagem/triagem-de-candidatos.md` foram extraídos.

#### `CLI-EVIDENCE-01` — hashes existem
- given: (default)
- when: executar `git cat-file -e <hash>` para cada hash citado
- then:
  - toda execução termina com código 0

#### `CLI-EVIDENCE-02` — caminhos existem
- given: (default)
- when: executar `git log main --oneline -- <caminho>` para cada caminho citado
- then:
  - toda execução tem saída não vazia

### Aprovação

#### `CLI-APPROVAL-01` — aprovação precede as ADRs
- given: o commit da aprovação está identificado
- when: executar `git ls-tree --name-only <commit-da-aprovação> docs/adrs/`
- then:
  - nenhum nome listado segue o padrão `ADR-NNN-*.md`
  - todo commit da `main` que adiciona um arquivo desse padrão, se existir, é descendente do commit da aprovação

## Document

**Verification mode:** Ler os arquivos indicados e confrontar o conteúdo com as fontes do repositório.

### Avaliação

**Common given:** a triagem está registrada em `docs/adrs/triagem/triagem-de-candidatos.md`.

#### `DOC-EVAL-01` — 3 Es por candidato
- given: (default)
- when: ler a tabela de candidatos
- then:
  - toda linha tem `sim` ou `não` em Estrutural, Evidente e Estável
  - cada avaliação traz um motivo específico do candidato
  - toda linha tem um veredito entre `selecionado`, `descartado` e `fora do recorte`
  - toda linha tem ao menos um hash ou rastro como evidência

#### `DOC-EVAL-02` — critérios de exclusão aplicados
- given: (default)
- when: ler os critérios aplicados e os vereditos
- then:
  - cada critério de "quando não usar ADR" aparece com sua origem declarada
  - nenhum candidato `selecionado` se enquadra em um critério de exclusão listado
  - todo candidato excluído por um critério o nomeia

### Seleção

**Common given:** a triagem está registrada em `docs/adrs/triagem/triagem-de-candidatos.md`.

#### `DOC-SELECT-01` — quantidade de selecionados
- given: (default)
- when: contar os candidatos `selecionado`
- then:
  - o total está entre 8 e 16
  - todos têm `sim` nos três Es
  - cada um cita pelo menos 1 hash e 1 caminho

#### `DOC-SELECT-02` — quantidade e justificativa dos descartes
- given: (default)
- when: contar os candidatos `descartado`
- then:
  - o total é de pelo menos 4
  - cada um tem ao menos um E marcado como `não`
  - cada um tem justificativa escrita em termos dos 3 Es
  - cada um cita um hash ou um rastro

### Decisão única

#### `DOC-SINGLE-01` — uma decisão por candidato
- given: a triagem está registrada em `docs/adrs/triagem/triagem-de-candidatos.md`
- when: ler o título e o detalhamento de cada candidato `selecionado`
- then:
  - cada candidato descreve uma única escolha
  - nenhuma escolha aparece em dois candidatos
- notes: julgamento por leitura; exige revisão humana

### Rastreabilidade

#### `DOC-TRACE-01` — candidatos apontam para a F01
- given: a triagem e as saídas da F01 estão disponíveis
- when: seguir as referências de cada candidato até `docs/adrs/mapeamento/`
- then:
  - todo candidato, em qualquer veredito, referencia ao menos um item do inventário, das divergências ou das lacunas
  - toda referência corresponde a um item existente sobre o mesmo assunto

### Janela e relações

**Common given:** os candidatos `selecionado` têm detalhamento na triagem.

#### `DOC-DATE-01` — data e janela sustentadas
- given: (default)
- when: comparar datas e limites de janela com as fontes citadas
- then:
  - a data proposta está em AAAA-MM-DD e é a de um commit ou rastro citado no candidato
  - o início da janela é o primeiro registro citado, discussão ou commit
  - o fim da janela é o último commit citado que implementa a decisão ou, sem implementação, o último rastro citado
  - a data proposta cai dentro da janela
  - a tabela está em ordem de data proposta

#### `DOC-REL-01` — relações previstas
- given: (default)
- when: ler as relações previstas de cada selecionado
- then:
  - todo termo é um de `supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`
  - todo alvo é um candidato `selecionado`
  - toda relação cita a evidência que a sustenta
  - substituição e emenda aparecem nos dois candidatos do par

### Aprovação

**Common given:** a lista foi apresentada ao usuário em tabela com candidato, veredito, 3 Es, evidências e data proposta.

#### `DOC-APPROVAL-01` — aprovação registrada
- given: (default), e o usuário a aprovou
- when: ler o registro de aprovação
- then:
  - há a data da aprovação
  - a resposta do usuário está transcrita
  - os IDs aprovados coincidem com os candidatos `selecionado` e `descartado` da tabela

#### `DOC-APPROVAL-02` — ajustes do usuário aplicados
- given: (default), e o usuário pediu cortes, acréscimos ou mudanças
- when: comparar os pedidos registrados com a tabela final
- then:
  - cada pedido está refletido na tabela ou tem registrado o motivo de não poder ser aplicado
  - todo candidato acrescentado atende DOC-EVAL-01 e DOC-TRACE-01
