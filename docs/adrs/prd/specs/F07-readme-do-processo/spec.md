# Spec: README do processo

## 1. Visão geral técnica

**O quê:** substituir o `README.md` da raiz, que hoje contém o enunciado do desafio, por um documento que conta como a IA foi conduzida e como navegar a entrega.

**Por quê:** o README é a porta de entrada do fork. Ele só tem valor se descrever o que de fato aconteceu, com prompts e erros rastreáveis, e se os links abrirem os artefatos produzidos.

**Escopo**

Incluído:
- Substituição do `README.md` da raiz, com um link para o enunciado original.
- Ferramentas de IA usadas e o papel de cada uma.
- Ordem de investigação das fontes e de produção das partes.
- Pelo menos 2 prompts realmente usados, em blocos de código.
- Pelo menos 2 erros reais da IA, com evidência e correção, tirados de `docs/adrs/mapeamento/erros-da-ia.md`.
- Localização de cada parte e ordem sugerida de leitura.
- Entradas consumidas: descartes (F02), arquivos das ADRs (F03), índice (F04), `docs/HLD.md` (F05) e arquivos `.puml` (F06).
- Saída fornecida: `README.md` da raiz, lido pela verificação final (F08).

Excluído:
- Alterar ADRs, índice, HLD ou diagramas.
- Justificar os descartes de novo: a justificativa pelos 3 Es fica no índice.
- A verificação final dos critérios de aceite (F08).
- O push.

## 2. Impacto na arquitetura

Nenhum código, configuração, teste ou rastro muda.

```mermaid
graph TD
    H["Registros das sessões de IA"] --> R["README.md"]
    E["docs/adrs/mapeamento/erros-da-ia.md"] --> R
    G["Histórico do git"] --> R
    I["docs/adrs/README.md (descartes)"] --> R
    A["docs/adrs/ADR-*.md"] --> R
    D["docs/HLD.md"] --> R
    C["docs/c4/*.puml"] --> R
    R --> V["F08: verificação final"]
```

## 3. Decisões técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Contrapartida |
|---|---|---|---|
| Destino do link para o enunciado | Permalink do `README.md` no commit base, no fork: `https://github.com/bgoulart/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md` | Link para o repositório original do curso | O link depende do fork continuar público |
| Origem dos prompts | Texto copiado dos registros das sessões em que foram enviados; cortes marcados com `[...]` | Reescrever de memória ou a partir do PRD | Exige localizar o registro; o avaliador não tem acesso a ele |
| Origem dos erros da IA | Somente entradas de `erros-da-ia.md` | Lembrar erros na hora de escrever | Erro não registrado na época não entra |
| Descartes no README | Só os nomes, iguais aos do índice, com link para o índice | Copiar evidência e justificativa | O leitor precisa abrir o índice para ver o motivo |

## 4. Componentes

| Caminho | Novo/Alterado | Finalidade | Responsabilidades |
|---|---|---|---|
| `README.md` | Alterado (conteúdo substituído) | Porta de entrada da entrega | Processo, prompts, erros, navegação |
| `docs/adrs/mapeamento/erros-da-ia.md` | Alterado somente se surgir erro novo nesta etapa | Registro de erros da IA | Evidência e correção de cada erro |

### Estrutura do `README.md`

Nesta ordem (os títulos podem variar, o conteúdo não):

1. Título e um parágrafo sobre o projeto, com o link para o enunciado original.
2. Ferramentas de IA: tabela com ferramenta e papel. Entra só o que foi de fato usado, inclusive plugins e skills.
3. Como o trabalho foi organizado: ordem em que as fontes foram investigadas e em que cada parte foi produzida, incluindo a aprovação da lista pelo usuário e a conferência afirmação por afirmação, na medida em que ocorreram.
4. Prompts: no mínimo 2, cada um em bloco de código, com uma frase dizendo para que serviu e se foi escrito ou adaptado. A invocação de um comando de plugin sem texto próprio não conta.
5. Erros da IA: no mínimo 2, cada um com o que a IA afirmou ou fez, a evidência que denunciou e a correção.
6. O que ficou fora das ADRs: nomes dos candidatos descartados citados, com link para o índice.
7. Como navegar: links relativos para `docs/adrs/README.md`, para as ADRs, para `docs/HLD.md` e para os três arquivos de `docs/c4/`, com a ordem sugerida de leitura.

### Regras de conteúdo

- Texto em pt-BR.
- Todo hash citado existe (`git cat-file -e <hash>`); todo caminho citado do repositório existe no HEAD ou no histórico da `main`.
- Nenhum link aponta para arquivo não versionado (por exemplo, sob `.claude/`, ignorado localmente).
- Prompts não podem conter segredos nem dados pessoais; o trecho é omitido com `[...]`.
- O README não registra decisões novas nem opinião sobre as antigas.

### Tratamento de erros

| Situação | Tratamento |
|---|---|
| Menos de 2 erros em `erros-da-ia.md` | Informar o usuário; não inventar; o critério de aceite correspondente fica pendente |
| Menos de 2 prompts localizáveis nos registros | Informar o usuário; não reconstruir de memória |
| Link para artefato inexistente ou renomeado | Corrigir o link; se o artefato não existe, a falha volta para a funcionalidade de origem |
| Descarte com nome diferente do índice | O índice prevalece |

## 5. Contratos de API

Não se aplica.

## 6. Modelo de dados

Não se aplica.

## 7. Estratégia de testes

Não há testes unitários: o produto é documentação. As conferências são comandos e leitura.

| Conferência | Como | Resultado esperado |
|---|---|---|
| `conferir_blocos_de_prompt` | Ler o README e comparar cada bloco com o registro da sessão | 2 ou mais prompts, sem alteração além dos cortes marcados |
| `conferir_erros` | Comparar cada erro descrito com `erros-da-ia.md` | 2 ou mais, todos presentes no registro |
| `conferir_links` | Para cada link relativo, `test -e <destino>`; para cada âncora, localizar o título | Todos resolvem |
| `conferir_link_do_enunciado` | Abrir o permalink e comparar com `git show 683762f:README.md` | Mesmo texto |
| `conferir_hashes_e_caminhos` | `git cat-file -e <hash>` e `git log main --oneline -- <caminho>` | Sem erro e sem saída vazia |
| `conferir_descartes` | Comparar os nomes com a lista do índice | Todos constam no índice com o mesmo nome |
| `conferir_escopo` | Gates do `contract.md` após o commit | Passam |

## Premissas e defaults aplicados (Auto-Accept Policy)

| # | Premissa | Linha da política |
|---|---|---|
| 1 | Complexidade `trivial`: um documento, sem código. Seções 5 e 6 não se aplicam | Descrição vaga / boas práticas |
| 2 | Não há blocos Core/Full no PRD: escopo completo | Escopo |
| 3 | Permalink do fork no commit base como destino do link do enunciado (`origin/main` aponta para esse commit) | Especificação parcial |
| 4 | Prompts vêm dos registros das sessões, que ficam fora do repositório; o PRD não define onde são guardados | Especificação parcial |
| 5 | Os descartes são citados por nome, com a justificativa só no índice | Especificação parcial |
| 6 | O PRD não lista `erros-da-ia.md` no `Consumes` de F07, mas o arquivo vem de F01, dentro do fecho de dependências | Especificação parcial |
| 7 | Os dois critérios de integração que citam F07 entram no Coverage Manifest desta funcionalidade, que é a consumidora e tem F02 a F06 no fecho | Recomendação da spec-writer |
| 8 | Superfícies: extensão documentada `## Document` (código `DOC`), verificada por inspeção de arquivos e comandos, e `## CLI` para o comportamento de comandos git. Sem `## Service` | Conjunto de superfícies |
| 9 | Quality gates incluídos: `restricao-de-escopo` e `historico-intacto`. `compilacao-c4` não se aplica; pint e phpunit ficam fora porque o código não muda | Gates detectados |
| 10 | Issue no GitHub não criada | Criação de issue |

### Rastreabilidade ao PRD

| Bloco do PRD (F07) | Onde está nesta spec |
|---|---|
| Consumes / Provides | Seções 1 e 2 |
| Capabilities | Seções 1 e 4 |
| Experience | Seção 4 (tratamento de erros) |
