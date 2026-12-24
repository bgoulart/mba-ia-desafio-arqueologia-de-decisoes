# Especificação técnica: Mapeamento de fontes e evidências

## 1. Visão geral

**O quê:** produzir, em `docs/adrs/mapeamento/`, o inventário conferido das três fontes (código no HEAD, histórico do git e rastros), a linha do tempo por tema, as divergências, as lacunas, as mudanças desfeitas, o retrato do HEAD e o registro de erros da IA.

**Por quê:** as etapas seguintes só podem afirmar o que aqui estiver ancorado em um commit, em um arquivo ou em um rastro. Cada item recebe um identificador estável e um estado (`provado`, `relatado` ou `lacuna`) para ser citado sem reinterpretação.

**Escopo**

Incluído:
- Leitura das três fontes, começando por `contexto/LEIA-ME.md`.
- Registro de cobertura: todos os commits até o base `683762f`, todos os arquivos de rastros e todas as áreas do código.
- Inventário por tema, em ordem de data, com trecho literal do rastro quando houver.
- Divergências, lacunas e mudanças desfeitas (commit de entrada e commit de saída).
- Retrato do HEAD: pessoas, componentes, containers, integrações, modelo de dados e interfaces.
- Uso de `adr-map` e `adr-identify` como rascunho, com conferência no git antes de qualquer item entrar no inventário.
- Criação de `erros-da-ia.md`, que as etapas seguintes continuam a preencher.

Saídas (Provides):
- Inventário de evidências, divergências e lacunas, para a triagem (F02).
- Retrato do HEAD, para o HLD (F05) e o C4 (F06).

Entradas (Consumes): nenhuma.

Excluído:
- Decidir o que vira ADR, avaliar pelos 3 Es ou redigir ADRs.
- Executar a aplicação ou alterar código, configuração, testes e rastros.

## 2. Impacto na arquitetura

Nada muda no sistema. A funcionalidade só acrescenta documentos em `docs/adrs/mapeamento/`.

```mermaid
graph TD
    H["Histórico do git até 683762f"] --> C["commits.md"]
    T["Rastros: contexto/, docs/ARQUITETURA.md, docs/postmortems/"] --> F["fontes.md"]
    K["Código no HEAD"] --> F
    K --> R["retrato-head.md"]
    P["adr-map e adr-identify"] --> D["rascunho/"]
    D --> G["Conferência no git e nas fontes"]
    C --> G
    F --> G
    G --> I["inventario.md"]
    G --> V["divergencias-e-lacunas.md"]
    G --> M["mudancas-desfeitas.md"]
    G --> E["erros-da-ia.md"]
    G --> R
```

## 3. Decisões técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Custo aceito |
|---|---|---|---|
| Formato do inventário | Markdown com um bloco por item e campos fixos, verificáveis por `grep` | Tabelas ou JSON | Mais linhas, em troca de trechos legíveis e conferência por comando |
| Granularidade | Um item por afirmação: o fato e o motivo são itens distintos | Um item por tema | Mais itens, sem misturar o provado com o relatado |
| Cobertura do histórico | Livro com uma linha por commit até o base | Só os commits relevantes | 163 linhas, em troca de cobertura conferível |
| Rascunho dos plugins | Saída isolada em `rascunho/` por `--output-dir` | Diretório padrão `docs/adrs/` | O rascunho fica versionado ao lado do material conferido |

## 4. Componentes

Todos os arquivos são novos e ficam em `docs/adrs/mapeamento/`.

| Arquivo | Finalidade | Responsabilidades |
|---|---|---|
| `fontes.md` | Mapa das fontes | Lista cada arquivo de rastro com o que cobre e suas limitações; lista as áreas do código; registra o base e a contagem de commits |
| `commits.md` | Cobertura do histórico | Uma linha por commit até `683762f`: hash, data, assunto e tema (ou `sem tema`) |
| `inventario.md` | Evidências por tema | Itens `EV-NNN` agrupados por tema e ordenados por data |
| `divergencias-e-lacunas.md` | O que não fecha | Itens `DIV-NN` (fontes que discordam) e `LAC-NN` (o que falta saber) |
| `mudancas-desfeitas.md` | Adotado e depois removido | Itens `REV-NN` com commit de entrada e de saída |
| `retrato-head.md` | Sistema de hoje | Itens `HEAD-PESSOA-NN`, `HEAD-COMP-NN`, `HEAD-CONT-NN`, `HEAD-INT-NN`, `HEAD-DADOS-NN` e `HEAD-IF-NN` |
| `erros-da-ia.md` | Erros percebidos na conferência | Entradas `ERR-NN` com afirmação da IA, evidência que a desmente, correção e etapa |
| `rascunho/` | Saída bruta dos plugins | `mapping.md`, `potential-adrs-index.md` e `potential-adrs/`, cada arquivo marcado no topo como rascunho não conferido |

## 5. Contratos dos documentos

Não há API. O contrato entre esta etapa e as seguintes é o formato dos itens. Os valores entre `<>` são marcadores, não fatos.

**Item de evidência (`inventario.md`)**

```markdown
## Tema: <nome do tema>

### EV-<NNN>: <afirmação em uma frase>
- estado: relatado
- data: <AAAA-MM-DD>
- commits: nenhum
- caminhos: nenhum
- rastro: `<arquivo de rastro>` (linha <N>): "<trecho literal de uma linha>"
```

**Divergência e lacuna (`divergencias-e-lacunas.md`)**

```markdown
### DIV-<NN>: <assunto>
- estado: relatado
- versoes: <EV-NNN> x <EV-NNN>
- diferenca: <o que cada fonte afirma>

### LAC-<NN>: <pergunta em aberto>
- estado: lacuna
- falta: <o que precisa ser sabido>
- procurado: <fontes consultadas>
- relacionados: <EV-NNN>
```

**Mudança desfeita (`mudancas-desfeitas.md`)**

```markdown
### REV-<NN>: <o que foi adotado e removido>
- estado: provado
- entrada: `<hash>` (<AAAA-MM-DD>)
- saida: `<hash>` (<AAAA-MM-DD>)
- caminhos: `<caminho>`
```

**Entrada do retrato (`retrato-head.md`)**

```markdown
### HEAD-CONT-<NN>: <nome>
- estado: provado
- tecnologia: <tecnologia ou protocolo>
- caminhos: `<caminho no HEAD>`
- relacoes: <identificadores com que se comunica e por qual protocolo>
```

**Regras de preenchimento**
- `provado` exige ao menos um commit ou um arquivo de código ou configuração que demonstre a afirmação. Arquivo de rastro não prova fato.
- `relatado` é o que só os rastros dizem, incluindo o que `docs/ARQUITETURA.md` descreve sobre 2019 e o código não confirma.
- `lacuna` é o que nenhuma fonte responde, ou o que a leitura do código não confirma.
- Hashes aparecem entre crases, na forma curta de `git log --abbrev=7`.
- Caminhos são relativos à raiz, entre crases, no campo `caminhos`.
- Cada trecho de rastro ocupa uma linha e é cópia literal, com erros de digitação.

## 6. Modelo de dados

Não há banco nem migração. As entidades são os itens descritos acima.

| Campo | Vale para | Obrigatório | Valores |
|---|---|---|---|
| identificador | todos os itens | sim | prefixo do tipo e sequência, sem reuso |
| `estado` | todos os itens | sim | `provado`, `relatado`, `lacuna` |
| `data` | `EV` | sim | AAAA-MM-DD do commit (data de autor) ou do rastro |
| `commits` | `EV` | sim | hashes ou `nenhum` |
| `caminhos` | `EV`, `REV`, `HEAD` | sim | caminhos ou `nenhum` |
| `rastro` | `EV` | quando houver | arquivo, linha e trecho |
| `entrada`, `saida` | `REV` | sim | hash e data |

As linhas de `commits.md` e `fontes.md` são registro de cobertura, não itens, e não levam `estado`.

## 7. Estratégia de testes

Não há testes unitários. As conferências são comandos rodados na raiz do repositório; salvo indicação, o esperado é saída vazia.

| Conferência | Comando ou leitura |
|---|---|
| `conferir_estados` | Em cada um de `inventario.md`, `divergencias-e-lacunas.md`, `mudancas-desfeitas.md` e `retrato-head.md`, o resultado de `grep -cE '^### (EV\|DIV\|LAC\|REV\|HEAD)-'` é igual ao de `grep -cE '^- estado: (provado\|relatado\|lacuna)$'` |
| `conferir_hashes` | comando 1 abaixo |
| `conferir_caminhos` | comando 2 abaixo |
| `conferir_commits` | comando 3 abaixo |
| `conferir_rastros` | comando 4 abaixo |
| `conferir_nomes` | `find docs/adrs/mapeamento -iname 'ADR-*.md'` |
| `conferir_trechos` | Para cada campo `rastro`, `grep -nF -- '<trecho>' <arquivo>` devolve a linha citada |
| `conferir_provados` | Leitura: o commit ou arquivo de cada item `provado` sustenta a frase do título |
| `conferir_retrato` | Leitura: cada entrada do retrato existe no HEAD e nenhuma mudança desfeita aparece nele |

```bash
# 1. hashes
M=docs/adrs/mapeamento
{ grep -rhoE '`[0-9a-f]{7,40}`' $M --exclude=erros-da-ia.md | tr -d '`'
  grep -rhoE '\b[0-9a-f]{7,40}\b' $M --exclude=erros-da-ia.md | grep '[a-f]' | grep '[0-9]'
} | sort -u | while read -r h; do git cat-file -e "$h" 2>/dev/null || echo "hash inexistente: $h"; done

# 2. caminhos
grep -rh '^- caminhos:' $M --exclude-dir=rascunho --exclude=erros-da-ia.md | grep -oE '`[^`]+`' | tr -d '`' | sort -u |
  while read -r p; do [ -n "$(git log main --oneline -- "$p")" ] || echo "caminho inexistente: $p"; done

# 3. cobertura do histórico
diff <(git log --abbrev=7 --format=%h 683762f | sort) \
     <(grep -oE '^\| `[0-9a-f]{7,}`' $M/commits.md | grep -oE '[0-9a-f]{7,}' | sort)

# 4. cobertura dos rastros
git ls-tree -r --name-only 683762f -- contexto docs/ARQUITETURA.md docs/postmortems |
  while read -r f; do grep -qF "$f" $M/fontes.md || echo "rastro ausente: $f"; done
```

## Premissas e decisões assumidas

Não houve entrevista. Cada item abaixo vem da Auto-Accept Policy e pode ser revisto.

| # | Premissa | Linha da política |
|---|---|---|
| 1 | Complexidade `medium`; a funcionalidade não tem blocos Core e Full, então o escopo é o inteiro | Technical decisions with a clear recommendation |
| 2 | Nomes dos arquivos, prefixos de identificador e formato dos itens definidos nesta especificação | Description too vague |
| 3 | A linha do tempo por tema é a ordenação por data dentro de cada tema de `inventario.md`, sem arquivo separado | Description too vague |
| 4 | "Histórico completo" vai até o base `683762f` (163 commits); commits posteriores são deste trabalho e não são fonte | Partial PRD specifications |
| 5 | Em "`provado` (commit ou arquivo)", arquivo significa código ou configuração, nunca rastro | Partial PRD specifications |
| 6 | A data de um commit é a data de autor | Partial PRD specifications |
| 7 | "Todo hash do inventário" vale para toda a pasta, inclusive `rascunho/`; hash inventado por plugin é removido e registrado. Só `erros-da-ia.md` fica fora, e nele o hash inexistente é escrito após o prefixo `inexistente:` | Partial PRD specifications |
| 8 | O retrato do HEAD também usa `estado`: `provado` quando o código mostra, `lacuna` quando a leitura não confirma; pessoas entram porque o C1 precisa delas | Partial PRD specifications |
| 9 | Plugins rodam com `--output-dir=docs/adrs/mapeamento/rascunho` e, no `adr-map`, `--context-dir=contexto`; o plugin `adrs-management` é dependência da produção, não do repositório | Feature requires new technology |
| 10 | Superfícies do contrato: `## Document` (extensão documentada, código `DOC`, verificada por inspeção de arquivos e comandos) e `## CLI` para o que é comportamento de comando git. Não há `## Service` | Contract surface set ambiguous |
| 11 | Quality gates aplicáveis: `restricao-de-escopo` e `historico-intacto`; `pint` e `phpunit` ficam fora porque o código não muda | Quality gates clarification |
| 12 | Os insumos estáticos são os próprios rastros do repositório, lidos onde estão; não há pasta de fixtures | No codebase patterns found |
| 13 | Cada fase do plano fecha em pelo menos um commit próprio; a alteração local do `.gitignore` não entra | Partial PRD specifications |

**Rastreabilidade com o PRD:** Capabilities de F01 formam o escopo, os componentes e as regras de preenchimento; Experience define o fluxo de conferência e o registro de erros; Provides define as saídas; as seções 7 e 8 definem as exclusões e a ausência de dependências.
