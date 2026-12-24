# Spec: Índice e linha do tempo

## 1. Visão geral técnica

**O quê:** o documento `docs/adrs/README.md`, porta de entrada das decisões, com três blocos nesta ordem: linha do tempo das ADRs, diagrama Mermaid das relações e lista dos candidatos descartados.

**Por quê:** o índice é uma visão derivada. Ele não cria informação: repete os metadados das ADRs (F03) e os descartes aprovados na triagem (F02). Qualquer diferença entre o índice e essas fontes é erro do índice ou problema a devolver à funcionalidade de origem.

**Escopo incluído:**
- Linha do tempo de todas as ADRs, com número, título, status, data e link.
- Um diagrama Mermaid com as relações declaradas nos metadados.
- Lista de todos os descartes de F02 (no mínimo 4), cada um com hash ou rastro e a justificativa pelos 3 Es.
- Entrada consumida de F02: descartes com evidência e justificativa. Entrada consumida de F03: número, título, status, data, link e relações.
- Saída fornecida a F07 e F08: o índice.

**Fora do escopo:** escrever ou corrigir ADRs, refazer a triagem, registrar decisões ou opiniões novas, gerar o índice por script versionado ou mantê-lo atualizado automaticamente.

## 2. Impacto na arquitetura

Nenhum código, configuração, teste ou rastro muda.

```mermaid
graph TD
  F02["F02: registro de triagem"] -->|descartes| IDX["docs/adrs/README.md"]
  F03["F03: docs/adrs/ADR-*.md"] -->|metadados| IDX
  GIT["Histórico git e rastros"] -->|conferência das evidências| IDX
  IDX --> F07["F07: README da raiz"]
  IDX --> F08["F08: verificação final"]
```

## 3. Decisões técnicas

| Decisão | Escolha | Alternativa considerada | Compromisso aceito |
|---|---|---|---|
| Origem dos dados | Extrair número, título, status, data e relações dos próprios arquivos `ADR-*.md` | Reaproveitar a lista aprovada de F02 | A lista de F02 traz valores previstos; vale o que está na ADR |
| Arestas do grafo | Uma aresta por par e por relação canônica (`supersedes`, `amends`, `depends on`, `relates to`) | Desenhar também `superseded by` e `amended by` | As inversas ficam implícitas na seta direta; o diagrama fica menor |
| Nós do grafo | Todas as ADRs, inclusive as sem relação | Só as ADRs com relação | Pode haver nós isolados |
| Descartes | Listar todos os de F02, em tabela | Listar só 4 | Tabela mais longa |
| Geração | Documento escrito e conferido por comandos de leitura, sem script no repositório | Script gerador | A renumeração de ADRs exige refazer o índice e repetir as conferências |

### Premissas (defaults da Auto-Accept Policy)

| Premissa | Linha da política |
|---|---|
| F04 não tem blocos Core/Full: o escopo é a funcionalidade inteira | Sem divisão de escopo no PRD |
| Superfícies do contract: `## CLI` (conferência de evidências com git) e a extensão documentada `## Document` (código DOC, inspeção de arquivos). Não há `## Service` | Superfícies ambíguas; o produto é documentação |
| Quality gates incluídos: `restricao-de-escopo` e `historico-intacto`. `compilacao-c4` não se aplica; pint e phpunit ficam fora porque o código não muda | Gates detectados |
| Não há testes unitários: a estratégia de testes descreve conferências | Especificação parcial |
| O formato exato dos metadados das ADRs é o definido por F03; o índice lê esse formato sem redefini-lo | Especificação parcial |
| O título no índice é o título principal da ADR, sem o prefixo numérico, caso ele exista | Especificação parcial |
| O registro de triagem é `docs/adrs/triagem/triagem-de-candidatos.md`, definido pela spec de F02; o PRD não o fixa | Especificação parcial |
| Nas arestas, a origem é a ADR que declara `supersedes`, `amends` ou `depends on`; em `relates to`, a origem é a ADR de maior número | Detalhe omitido no PRD |
| A renderização no GitHub é conferida visualmente pelo usuário depois do push feito por ele; antes disso vale a conferência de sintaxe. Nada é baixado nem instalado | Detalhe omitido no PRD |

### Rastreabilidade do PRD

| Bloco do PRD (F04) | Onde está nesta spec |
|---|---|
| Consumes e Provides | Seções 1 e 2 |
| Capabilities | Seções 3 e 5 |
| Experience | Seções 1 e 5 (ordem de leitura) e 7 (renderização) |

O PRD não define Error Handling para F04; o tratamento abaixo é premissa.

### Tratamento de erros

| Situação | Ação |
|---|---|
| Relação declarada em só um lado de um par de substituição ou emenda | Parar e devolver a F03; não escolher um lado |
| Menos de 4 descartes, ou descarte sem hash ou rastro, ou sem justificativa pelos 3 Es | Parar e devolver a F02; não completar o texto |
| Hash ou caminho de descarte que não existe no git | Remover a citação e devolver a F02 |
| ADR incluída, cortada ou renumerada depois do índice | Refazer tabela, grafo e links e repetir todas as conferências |
| Erro da IA percebido na conferência | Anotar em `docs/adrs/mapeamento/erros-da-ia.md`, com evidência e correção |

## 4. Componentes

| Caminho | Novo/Alterado | Finalidade | Responsabilidades |
|---|---|---|---|
| `docs/adrs/README.md` | Novo | Índice das decisões | Linha do tempo, grafo de relações e descartes |
| `docs/adrs/mapeamento/erros-da-ia.md` | Alterado, só se houver erro | Registro de erros da IA | Evidência e correção de cada erro |

Somente leitura: `docs/adrs/ADR-*.md`, o registro de triagem de F02, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/` e o histórico git.

## 5. Contratos do documento

**Ordem das partes:** título, parágrafo curto de apresentação, `## Linha do tempo`, `## Relações entre decisões`, `## Candidatos descartados`.

**Linha do tempo:** tabela com as colunas `Número`, `Título`, `Status`, `Data`, `Link`, uma linha por ADR, em ordem de número (que é a ordem de data). Status em inglês, data em AAAA-MM-DD, link relativo ao arquivo da ADR.

**Grafo:** um único bloco cercado `mermaid`, do tipo `graph`. Identificador de nó no formato `ADRNNN`; rótulo entre aspas com número e título, sem aspas internas. O rótulo da aresta é o termo de relação em inglês. Sem diretivas `click`, HTML em rótulos ou configuração de tema. Uma frase junto ao diagrama diz como ler o sentido das setas.

**Descartes:** tabela com as colunas `Candidato`, `Evidência`, `Estrutural`, `Evidente`, `Estável`, `Por que ficou de fora`. Os três Es são avaliados em cada linha e a justificativa nomeia o que falhou. A evidência é um hash de commit ou o caminho de um rastro. Se a triagem tiver descartado um candidato que atende aos 3 Es, o caso volta para F02.

## 7. Estratégia de testes

Não há código: cada conferência é um comando ou uma leitura.

| Conferência | Alvo | Como | Esperado |
|---|---|---|---|
| `conferir_cobertura` | Linha do tempo | Comparar os arquivos `docs/adrs/ADR-*.md` com as linhas da tabela | Mesmos números, sem faltas nem sobras |
| `conferir_campos` | Linha do tempo | Ler título, status e data de cada ADR e comparar | Valores idênticos |
| `conferir_links` | Índice | Testar a existência de cada destino relativo | Todos existem |
| `conferir_relacoes` | Grafo | Montar o conjunto de relações das ADRs e o das arestas e comparar nos dois sentidos | Conjuntos equivalentes |
| `conferir_sintaxe_mermaid` | Grafo | Ler o bloco contra as regras da seção 5 | Sem violações |
| `conferir_render_github` | Grafo | Usuário abre o índice no GitHub depois do push | Diagrama desenhado, sem erro |
| `conferir_descartes` | Descartes | Comparar com o registro de triagem de F02 | Mesmos candidatos, evidências e vereditos |
| `conferir_evidencias` | Descartes | `git cat-file -e <hash>` e `git log main --oneline -- <caminho>` | Saída 0 e saída não vazia |
