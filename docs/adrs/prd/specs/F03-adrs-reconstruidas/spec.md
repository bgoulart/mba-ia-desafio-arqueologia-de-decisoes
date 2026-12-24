# F03. ADRs reconstruídas — Especificação técnica

Complexidade: `medium` (vários documentos inter-relacionados, um pipeline com plugins e conferência, nenhum código).

## 1. Visão geral

**O que será feito.** Uma ADR por decisão da lista aprovada na F02, entre 8 e 16 arquivos `docs/adrs/ADR-NNN-titulo-em-kebab-case.md`, numerados a partir de 001 em ordem de data, com status, data, relações e evidências. O `adr-generate` produz o rascunho, o `adr-link` propõe relações e um pós-processo corrige o formato, acrescenta as evidências e confere o texto frase por frase.

**Por quê.** Os rascunhos dos plugins não atendem ao formato pedido: traduzem status e marcação de lacuna, usam outra data, não citam commits, têm teto de referências e propõem relações por semelhança de palavras. Além disso, a IA preenche lacunas com texto plausível. O rascunho é, portanto, matéria-prima; o que vale é a conferência contra código, histórico e rastros.

**Como as fontes são tratadas.** Código, histórico do git e rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`) provam as afirmações. O que não vem deles é marcado `Needs Input`. Este documento não antecipa o conteúdo de nenhuma decisão.

**Escopo incluído**
- Redação das ADRs no modelo da seção 5.
- Ordenação por data, numeração e nomes de arquivo.
- Relações com link, nos dois lados quando for substituição ou emenda.
- Conferência de hashes, caminhos, datas, motivos e relações, com registro.
- Continuação do registro de erros da IA em `docs/adrs/mapeamento/erros-da-ia.md`.
- Entrada consumida (F02): lista aprovada de decisões, com título, data, janela, evidências e relações previstas.
- Saídas fornecidas: metadados das ADRs (F04, F05), motivos, consequências e marcações `Needs Input` (F05), arquivos das ADRs (F07, F08).

**Escopo excluído**
- Selecionar, cortar ou acrescentar decisões (F02, com aprovação do usuário).
- Índice, linha do tempo e grafo (F04), HLD (F05), C4 (F06), README (F07) e verificação final (F08).
- Decisões novas, opiniões sobre as antigas, riscos (vão para o HLD) e qualquer alteração em código, configuração, testes ou rastros.

## 2. Impacto na arquitetura

Componentes afetados (todos documentais):

| Componente | Caminho | Papel |
|---|---|---|
| Lista aprovada | `docs/adrs/triagem/triagem-de-candidatos.md` (premissa P1) | Entrada: define quantas e quais ADRs existem |
| Inventário de evidências | `docs/adrs/mapeamento/` | Entrada indireta (F01): origem das evidências |
| Rascunhos | fora do controle de versão (premissa P4) | Saída do `adr-generate` |
| ADRs | `docs/adrs/ADR-NNN-*.md` | Entrega principal |
| Registro de conferência | `docs/adrs/conferencia/conferencia-das-adrs.md` | Prova de que cada ADR foi conferida |
| Erros da IA | `docs/adrs/mapeamento/erros-da-ia.md` | Insumo da F07 |

```mermaid
graph TD
  A["Lista aprovada (F02)"] --> B["Insumo por decisão"]
  I["Inventário (F01)"] --> B
  B --> C["adr-generate (rascunho)"]
  C --> D["Pós-processo de formato e evidências"]
  F["Código, histórico e rastros"] --> D
  D --> E["Ordenação e numeração"]
  E --> L["adr-link (só relatório)"]
  L --> R["Relações sustentadas por fonte"]
  R --> V["Conferência frase por frase"]
  F --> V
  V --> S["docs/adrs/ADR-NNN-*.md"]
  V --> Q["Registro de conferência e erros da IA"]
```

## 3. Decisões técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Custo aceito |
|---|---|---|---|
| Uso dos plugins | `adr-generate` como rascunho, um insumo por decisão aprovada; `adr-link` com `--report-only` | Deixar os plugins escreverem direto em `docs/adrs/` | Pós-processo manual em todas as ADRs |
| Formato | Modelo MADR próprio em pt-BR (seção 5), sem "Decision Drivers" nem "Pros and Cons" separados | Manter as 7 seções do plugin | Menos comparação entre opções; em troca, menos texto sem fonte |
| Numeração | Atribuída só depois que todas as datas estão provadas | Numerar na geração | Links só podem ser escritos no fim |
| Relações | Partem das relações previstas na F02 e das propostas do `adr-link`; só entram com fonte | Aceitar a detecção por semelhança do plugin | Pode haver menos setas no grafo |

## 4. Componentes

| Caminho | Novo/Alterado | Finalidade | Responsabilidades |
|---|---|---|---|
| `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` (8 a 16) | Novo | Uma decisão cada | Metadados, contexto, opções, decisão, consequências, evidências |
| `docs/adrs/conferencia/conferencia-das-adrs.md` | Novo | Registro da conferência | Uma entrada por ADR; ocorrências e correções; resultado das verificações |
| `docs/adrs/mapeamento/erros-da-ia.md` | Alterado | Erros reais da IA | Erro, evidência que denunciou e correção |

## 5. Contratos dos documentos

Não há API. Os contratos são os formatos de entrada e de saída.

### Entrada: lista aprovada (F02)

Da seção "Selecionados" saem, por decisão: ID `C-NN`, título, data proposta, janela (início e fim, cada um com sua fonte), evidências, relações previstas (termo, ID alvo, evidência) e referências a divergências e lacunas. Sem o "Registro de aprovação" preenchido, a F03 não começa. O ID `C-NN` de cada relação prevista é convertido no número da ADR; o registro de conferência guarda essa correspondência. Decisão sem janela ou sem evidência volta para a F02.

### Saída: modelo da ADR

```markdown
# ADR-NNN: Título da decisão

- **Status:** Accepted
- **Data:** AAAA-MM-DD
- **Relações:**
  - depends on [ADR-NNN: Título](./ADR-NNN-titulo.md)

## Contexto

## Opções consideradas

## Decisão

## Consequências

### Positivas

### Negativas

## Evidências

### Commits

- `<hash de 7 caracteres>` (AAAA-MM-DD): o que o commit mostra

### Arquivos

- `<caminho a partir da raiz>`: o que o arquivo mostra

### Rastros

- `<caminho do rastro>` (AAAA-MM-DD): o que o rastro diz
```

Regras do modelo:

1. **Nome.** `ADR-NNN-` com três dígitos, seguido do título em kebab-case sem acentos. O número do arquivo e o do título coincidem.
2. **Status.** Um entre `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`. Vigente: `Accepted`, inclusive quando emendada. Substituída por outra ADR: `Superseded`. Abandonada sem substituta: `Deprecated`. Recusada: `Rejected`. Proposta sem desfecho nas fontes: `Proposed`.
3. **Relações.** Somente `supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`, cada uma com link relativo. `supersedes`/`superseded by` e `amends`/`amended by` aparecem nas duas ADRs. `relates to` aparece nas duas. `depends on` aparece só na dependente. Sem relação, o campo é omitido. "Used by" e "Related to", usados pelo plugin, não são aceitos.
4. **Data.** Igual à data de um commit (`git log -1 --format=%as <hash>`) ou de um rastro listado em "Evidências", e dentro da janela da decisão.
5. **Marcação em crases.** Dentro das ADRs, crases são reservadas para hashes e caminhos. Caminhos sem número de linha. Assim a extração automática não tem falsos positivos.
6. **Evidências.** No mínimo 1 commit e 1 arquivo. A subseção "Rastros" é omitida quando nenhum rastro trata da decisão.
7. **Lacunas.** `Needs Input: <o que falta saber>`, na seção onde a resposta estaria. Se não houver alternativa nas fontes, "Opções consideradas" traz a opção adotada e um `Needs Input` sobre as alternativas.
8. **Divergência.** Quando as fontes discordam sobre o motivo, a seção "Decisão" traz um parágrafo iniciado por **Divergência entre fontes:** com o que cada fonte diz, a fonte adotada e a razão.
9. **Uma decisão.** Um título, uma escolha. Se o rascunho descrever duas escolhas que poderiam ser revertidas separadamente, a lista volta para a F02.
10. **Tom.** Registra o que foi decidido e por quê. Sem recomendação, avaliação atual ou sugestão de trabalho futuro. Consequências vêm das fontes (rastro, commit posterior ou estado do código); sem fonte, `Needs Input`.

### Tratamento de erros

| Situação | Ação | Mensagem no registro |
|---|---|---|
| Hash falha em `git cat-file -e` | Remover a citação; a afirmação volta para conferência | "hash inexistente: <hash> em <ADR>" |
| `git log main --oneline -- <caminho>` vazio | Idem | "caminho inexistente: <caminho> em <ADR>" |
| Motivo sem fonte | Substituir por `Needs Input` | "afirmação sem fonte em <ADR>, seção <seção>" |
| Data sem commit ou rastro correspondente | A ADR não é aceita até a data ter prova | registrar a ADR como pendente |
| Inclusão ou corte muda a numeração | Refazer e conferir todos os links entre ADRs | registrar a renumeração |

## 6. Modelo de dados

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| número | inteiro de 3 dígitos | Sim | Único, de 001 a no máximo 016, sem buracos, não decrescente em data |
| título | texto | Sim | Uma decisão; igual no H1 e, em kebab-case, no nome |
| status | enumeração | Sim | Os cinco status do curso |
| data | AAAA-MM-DD | Sim | Ancorada em commit ou rastro citado; dentro da janela |
| relações | lista (termo, ADR destino) | Não | Termos fechados; destino existente |
| commits | lista de (hash, data, descrição) | Sim | Ao menos 1; todos existentes |
| arquivos | lista de (caminho, descrição) | Sim | Ao menos 1; todos no HEAD ou no histórico da `main` |
| rastros | lista de (caminho, data, descrição) | Quando houver | Só `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/` |

Os metadados (número, título, status, data, link, relações) são a fonte única para o índice da F04.

## 7. Estratégia de conferência

Testes unitários não se aplicam. As conferências são comandos e leitura, rodados da raiz do repositório em `bash`.

| Conferência | Como | Passa quando |
|---|---|---|
| Conjunto e numeração | `ls docs/adrs/ADR-*.md` | 8 a 16 nomes, de 001 sem buracos |
| Ordem de data | `grep -h '^- \*\*Data:\*\*' docs/adrs/ADR-*.md \| awk '{print $NF}' \| sort -c` | Sem saída |
| Status | `grep -h '^- \*\*Status:\*\*' docs/adrs/ADR-*.md \| sort \| uniq -c` | Só os cinco valores |
| Data ancorada | Para cada ADR, comparar a data com as datas de "Commits" e "Rastros" | Há correspondência, e o commit ou rastro confirma a data |
| Janela | Comparar a data com a janela da lista aprovada | Dentro da janela |
| Lacunas e frases | Leitura frase por frase contra a evidência citada | Cada afirmação tem fonte ou é `Needs Input` |
| Divergências | Cruzar com as divergências do inventário | Cada divergência de motivo está registrada na ADR correspondente |
| Relações | Leitura dos pares e resolução dos links | Termos válidos, links abrem, pares completos |
| Correspondência | Cruzar títulos e decisões com a lista aprovada | Um para um |

Hashes e caminhos:

```bash
grep -ohP '`[^`]+`' docs/adrs/ADR-*.md | tr -d '`' | sort -u | while read -r t; do
  if [[ $t =~ ^[0-9a-f]{7,40}$ ]]; then
    git cat-file -e "$t^{commit}" || echo "hash inexistente: $t"
  else
    [ -n "$(git log main --oneline -- "$t")" ] || echo "caminho inexistente: $t"
  fi
done
```

Passa quando não há saída. A existência não basta: a leitura confere também se o commit e o arquivo sustentam a frase que os cita.

Cenário de ponta a ponta: após qualquer renumeração, rodar de novo todas as conferências sobre o conjunto inteiro.

## Premissas e defaults aplicados

Não houve entrevista. Cada item abaixo pode ser revisto.

| # | Premissa | Origem |
|---|---|---|
| P1 | A lista aprovada é `docs/adrs/triagem/triagem-de-candidatos.md`, caminho definido pelo spec da F02 (o PRD não o fixa). | Especificação parcial do PRD |
| P2 | A aprovação do usuário e a janela de cada decisão estão na própria lista, como define o spec da F02. Janela sem commit de implementação termina no último rastro. | Spec da F02 |
| P3 | Cada decisão aprovada vira um arquivo de insumo para o `adr-generator`, com `--language=pt-BR` e `--output-dir` apontando para a área de rascunho. O agente move o insumo para `done/`; por isso recebe cópias. | Boa prática; comportamento do plugin |
| P4 | Rascunhos, insumos e relatórios dos plugins não são versionados, para que hashes e caminhos não conferidos não entrem na entrega. | Definição vaga |
| P5 | O `adr-link` roda com `--report-only`, apontado para os rascunhos ou para as ADRs; nenhuma relação é gravada por ele. | Recomendação |
| P6 | Modelo próprio substitui as 7 seções do plugin; título no formato "ADR-NNN: Título"; hashes com 7 caracteres. | PRD ("corrige o formato"); histórico usa 7 |
| P7 | Data de commit é a de autor (`%as`). No histórico base ela coincide com a de commit. | Conferido no git |
| P8 | Regras de `relates to` nos dois lados e `depends on` só na dependente. | Especificação parcial |
| P9 | O registro de conferência `conferencia-das-adrs.md` é criado para tornar verificáveis a conferência e as mensagens de erro. Fica fora de `docs/adrs/mapeamento/`, porque a conferência de hashes da F01 varre aquela pasta e o registro pode citar hashes rejeitados. | Definição vaga |
| P10 | Superfícies do contract: extensão documentada `## Document` (código DOC), verificada por inspeção de arquivos e comandos, e `## CLI` para comportamento de comandos git. Não há `## Service`. | Briefing |
| P11 | Quality gates incluídos: restricao-de-escopo e historico-intacto. `compilacao-c4`, pint e phpunit não se aplicam. | Briefing |
| P12 | Nenhuma tecnologia nova; a aplicação não é executada. | PRD seção 7 |
| P13 | A F03 cobre o escopo inteiro; o PRD não separa Core e Full. | PRD |

Rastreabilidade do PRD: "Consumes" e "Provides" informam o escopo (seção 1); "Capabilities" informa o modelo (seção 5); "Experience" informa o fluxo (seções 2 e 3); "Error Handling" informa a tabela de erros (seção 5).
