# Triagem de candidatos: especificação técnica

## 1. Visão Geral

**O que:** transformar o inventário de evidências, as divergências e as lacunas produzidos pela F01 em uma lista de candidatos a ADR, avaliados um a um, com veredito, aprovada pelo usuário antes da escrita da primeira ADR.

**Por que:** a F03 precisa de um recorte fechado (uma decisão por ADR, com data, janela, evidências e relações previstas), e a F04 e a F07 precisam dos descartes com evidência e justificativa. Corrigir o recorte depois que as ADRs existem obriga a renumerar e refazer links.

**Escopo incluído:**
- Consumo do inventário, das divergências e das lacunas da F01.
- Avaliação de cada candidato pelos 3 Es (estrutural, evidente, estável) e pelos critérios de quando não usar ADR.
- Separação de decisões distintas.
- Seleção de 8 a 16 decisões e de pelo menos 4 descartes.
- Data proposta, janela e relações previstas de cada decisão selecionada.
- Apresentação em tabela, aprovação pelo usuário e registro dessa aprovação.
- Saída para a F03 (lista aprovada: título, data, janela, evidências, relações previstas) e para a F04 e a F07 (descartes com evidência e justificativa pelos 3 Es).

**Escopo excluído:** redação das ADRs, numeração `ADR-NNN`, índice, HLD, C4 e README.

## 2. Impacto na Arquitetura

O produto é documentação. Nenhum código, configuração, teste ou rastro é alterado.

```mermaid
graph TD
  F01["Saídas da F01 em docs/adrs/mapeamento/"] --> AV["Avaliação: 3 Es e critérios de exclusão"]
  FONTES["Código, histórico do git e rastros"] --> AV
  AV --> LISTA["docs/adrs/triagem/triagem-de-candidatos.md"]
  LISTA --> AP["Aprovação do usuário"]
  AP -->|"ajustes"| AV
  AP -->|"aprovada"| F03["F03: ADRs"]
  LISTA --> F04["F04: índice"]
  LISTA --> F07["F07: README"]
  AV --> ERROS["docs/adrs/mapeamento/erros-da-ia.md"]
```

## 3. Decisões Técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Custo aceito |
|---|---|---|---|
| Formato da entrega | Um único arquivo com tabela geral, detalhamento e registro de aprovação | Um arquivo por candidato | Arquivo mais longo |
| Origem dos candidatos | Todo candidato aponta para itens da F01; candidato novo só entra depois de registrado no inventário e conferido no git | Admitir candidatos direto na triagem | Retorno à F01 quando faltar item |
| Regra de seleção | Selecionado exige os 3 Es atendidos; descarte contado exige ao menos um E não atendido | Pontuação numérica do plugin | Sem ordenação por nota |
| Corte sem falha nos 3 Es | Vai para a lista "Fora do recorte", que não conta entre os descartes | Forçar uma justificativa pelos 3 Es | Mais uma lista no arquivo |
| Registro da aprovação | Seção no próprio arquivo, com data e resposta do usuário transcrita, commitada antes de qualquer ADR | Aprovação apenas na conversa | Um commit próprio da etapa antes da F03 |

## 4. Componentes

| Caminho | Novo/Modificado | Propósito | Responsabilidades |
|---|---|---|---|
| `docs/adrs/triagem/triagem-de-candidatos.md` | Novo | Lista de candidatos e aprovação | Vereditos, evidências, relações previstas, descartes, registro de aprovação |
| `docs/adrs/mapeamento/erros-da-ia.md` | Modificado | Registro contínuo de erros da IA (criado pela F01) | Acrescentar os erros percebidos na triagem, com evidência e correção |

## 5. Contratos de Entrada e Saída

Não há API. Os contratos são documentos.

**Entrada (F01):** inventário de evidências (hash, data, caminhos, trecho de rastro por tema), divergências e lacunas, em `docs/adrs/mapeamento/`, cada item marcado como `provado`, `relatado` ou `lacuna`. A triagem referencia cada item pelo identificador que a F01 lhe der; se a F01 não der identificadores, pelo nome do arquivo mais o título do item.

**Saída para a F03:** as linhas com veredito `selecionado` e o respectivo detalhamento, válidas somente após o registro de aprovação.

**Saída para a F04 e a F07:** a seção de descartes.

## 6. Estrutura do Documento

`triagem-de-candidatos.md` tem, nesta ordem:

1. **Critérios aplicados:** definição dos 3 Es e dos critérios de exclusão, com a origem de cada um.
2. **Tabela de candidatos**, ordenada pela data proposta:

| Coluna | Conteúdo |
|---|---|
| ID | `C-NN`, estável: não é reaproveitado após corte |
| Candidato | Título de uma única decisão |
| Veredito | `selecionado`, `descartado` ou `fora do recorte` |
| Estrutural, Evidente, Estável | `sim` ou `não`, cada um com motivo em uma frase |
| Data proposta | AAAA-MM-DD, igual à data de um commit ou rastro citado |
| Evidências | Hashes, caminhos e rastros |

3. **Selecionados:** para cada um, itens da F01, janela (início e fim, cada um com sua fonte), evidências com pelo menos 1 hash e 1 caminho, relações previstas (termo, ID alvo, evidência) ou "nenhuma", e referência às divergências e lacunas que a ADR terá de expor.
4. **Descartados:** itens da F01, hash ou rastro, E(s) não atendido(s), justificativa e, quando houver, o critério de exclusão aplicado.
5. **Fora do recorte:** candidatos que atendem os 3 Es e não entraram, com o motivo. A seção é omitida se vazia.
6. **Registro de aprovação:** data, resposta do usuário transcrita, ajustes pedidos (cortes, acréscimos, mudanças) e IDs aprovados.

**Regras:**
- **Janela:** começa no primeiro registro da decisão nas fontes (discussão ou commit, o que vier antes) e termina no último commit que a implementa. A data proposta cai dentro dela. Decisão sem commit que a implemente tem a janela encerrada no último rastro que a registra (premissa 8).
- **Data de commit:** data de autoria (`git show -s --format=%as <hash>`).
- **Relações:** apenas `supersedes`, `superseded by`, `amends`, `amended by`, `depends on` e `relates to`; relação sem fonte não entra. Substituição e emenda aparecem nos dois candidatos do par.
- **Decisão única:** um título que junta duas escolhas é dividido. Adoção e abandono posterior, quando registrados em momentos distintos, são avaliados como candidatos separados.
- **Sem motivo nas fontes:** a lacuna é apontada; não há texto explicativo plausível.

**Tratamento de erros:**

| Situação | Ação |
|---|---|
| Hash ou caminho não existe | A citação é removida, o candidato volta à conferência e o erro é registrado em `erros-da-ia.md` |
| Menos de 8 candidatos atendem os 3 Es, ou mais de 16 | O usuário é informado com os números; nenhum candidato é criado ou fundido para ajustar a contagem |
| Menos de 4 descartes legítimos | As fontes são relidas; persistindo, o usuário é informado; nenhum descarte é inventado |
| Candidato acrescentado pelo usuário sem evidência | É conferido nas fontes antes de entrar; sem evidência, o usuário é avisado e ele não entra como selecionado |
| Lista muda depois da aprovação | Nova aprovação, registrada, antes de seguir na F03 |

## 7. Estratégia de Verificação

Não há testes unitários; as conferências são comandos e leitura.

| Conferência | Como | Resultado esperado |
|---|---|---|
| `conferir_hashes` | `git cat-file -e <hash>` para cada hash citado | Código de saída 0 |
| `conferir_caminhos` | `git log main --oneline -- <caminho>` para cada caminho | Saída não vazia |
| `conferir_datas` | `git show -s --format=%as <hash>` ou a data escrita no rastro | Igual à data proposta e aos limites da janela |
| `conferir_contagem` | Contagem das linhas por veredito | 8 a 16 selecionados, ao menos 4 descartados |
| `conferir_rastreio` | Abrir cada item da F01 referenciado | O item existe e trata do candidato |
| `conferir_ordem` | `git ls-tree --name-only <commit-da-aprovação> docs/adrs/` | Nenhum `ADR-NNN-*.md` |

## Premissas

Defaults aplicados sem entrevista (Auto-Accept Policy), para revisão do usuário:

1. **Critérios de "quando não usar ADR"** (linha "Partial PRD specifications"): o PRD e o repositório não transcrevem a lista do curso (capítulo 5, aulas 6 a 8). Até o usuário fornecê-la ou corrigi-la, aplicam-se como aproximação os 3 Es e os "red flags" do plugin `adrs-management`: modelagem de domínio, fluxo de negócio, detalhe de configuração e implementação trivial. A origem é declarada no arquivo e o usuário a confirma na aprovação.
2. **Regras do plugin não adotadas** (linha "Multiple conflicting patterns"): a aprovação automática de tecnologias de base e a consolidação de decisões granulares não valem como regra; todo candidato passa pelos 3 Es, e o PRD proíbe juntar duas decisões.
3. **Local e nome da saída** (linha "Technical decisions"): `docs/adrs/triagem/triagem-de-candidatos.md`.
4. **Formatos** (linha "Partial PRD specifications"): IDs `C-NN`, vereditos, data de autoria do commit e lista "Fora do recorte".
5. **Superfícies do contract** (linha "Contract surface set ambiguous"): extensão `## Document` (código DOC), verificada por inspeção de arquivos e comandos, e `## CLI` para comportamentos de comandos git. Sem `## Service`.
6. **Quality gates** (linha "Quality gates"): `restricao-de-escopo` e `historico-intacto`. Pint e PHPUnit ficam fora porque o código não muda.
7. **Complexidade:** simple.
8. **Janela sem implementação** (linha "Partial PRD specifications"): o PRD só define o fim da janela pelo último commit que implementa; para decisão sem implementação, usa-se o último rastro que a registra.

**Rastreabilidade com o PRD:** Consumes, Provides, Capabilities e Experience da F02 informam as seções 1, 5 e 6; não há blocos Core Scope, Full Scope nem Error Handling, e o tratamento de erros acima é default.
