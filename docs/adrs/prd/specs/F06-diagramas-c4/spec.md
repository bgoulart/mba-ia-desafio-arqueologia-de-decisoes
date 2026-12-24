# Especificação técnica: F06. Diagramas C4

## 1. Visão geral

**O quê.** Três diagramas PlantUML com a biblioteca C4, um por nível, que retratam a Horalis no HEAD: `docs/c4/horalis-c1.puml` (contexto), `docs/c4/horalis-c2.puml` (containers) e `docs/c4/horalis-c3.puml` (componentes do container da aplicação).

**Por quê.** O avaliador compila os três arquivos com `-checkonly` e os confere contra o estado atual. Os diagramas precisam mostrar o mesmo sistema do HLD, e a compilação precisa acontecer sem instalar Java ou PlantUML na máquina.

**Complexidade.** simple: três arquivos de documentação, sem API, sem modelo de dados e com uma ferramenta externa usada só para conferência.

**Escopo incluído**
- Os três arquivos `.puml`, com rótulos em pt-BR.
- Geração do rascunho com o plugin `diagrams-generator`, recebendo o retrato do HEAD no lugar de um FDD, seguida de conferência elemento por elemento.
- Compilação com `-checkonly` em contêiner Docker descartável, começando pelo C1.
- Registro em `docs/adrs/mapeamento/erros-da-ia.md` dos erros da IA percebidos na conferência.
- Entradas consumidas: retrato do HEAD (F01) e lista de pessoas, sistemas externos, containers, componentes e tecnologias (F05).
- Saída fornecida: os arquivos `.puml` (usados por F07 e F08).

**Fora do escopo**
- Nível 4 do C4.
- Imagens renderizadas (PNG, SVG) e o relatório de análise que o plugin gera.
- `Dockerfile`, script de compilação ou `plantuml.jar` no repositório.
- Alterar código, configuração, rastros, o retrato do HEAD ou o HLD.
- Executar a aplicação.

## 2. Impacto na arquitetura

O código da Horalis não muda. O fluxo é documental:

```mermaid
graph TD
    A["Retrato do HEAD (F01)"] --> C["Entrada do gerador de C4"]
    B["docs/HLD.md (F05)"] --> C
    C --> D["Rascunho dos .puml"]
    D --> E["Conferência contra o HEAD e o HLD"]
    E --> F["docs/c4/horalis-c1.puml, c2 e c3"]
    F --> G["-checkonly em contêiner descartável"]
    G -->|"código diferente de 0"| E
    E -->|"divergência no HLD ou no retrato"| H["Devolver a F05 ou F01"]
```

## 3. Decisões técnicas e premissas

### 3.1 Decisões

| Decisão | Abordagem escolhida | Alternativa considerada | O que se aceita |
|---|---|---|---|
| Entrada do gerador | Retrato do HEAD (F01) e HLD (F05) passados juntos, em pt-BR | Escrever um FDD intermediário | O agente foi escrito para FDD; a saída exige conferência integral |
| Inclusão da biblioteca | `!include <C4/C4_Context>`, `<C4/C4_Container>` e `<C4/C4_Component>`, embutidas no `plantuml.jar` | Inclusão por URL do C4-PlantUML | A versão da biblioteca é a que vem no jar |
| Ambiente de compilação | Imagem Java oficial com tag fixa, contêiner removido ao fim; o jar é baixado dentro dele | Imagem pronta do PlantUML; Java no host | O jar é baixado de novo a cada contêiner criado |
| Autoridade em caso de divergência | O código no HEAD decide; a correção é feita no documento de origem (F05 ou F01) antes de o diagrama ser aceito | Corrigir só o `.puml` | Uma divergência pode reabrir uma etapa anterior |
| Geração de imagens do plugin | Desativada (`--no-images`) | Gerar PNG | Sem pré-visualização gráfica; a conferência é pela leitura do fonte |

### 3.2 Premissas (defaults aplicados sem entrevista)

| # | Premissa | Regra que a produziu |
|---|---|---|
| P1 | Não há blocos Core/Full na PRD; o escopo é a funcionalidade inteira. | Descrição sem divisão de escopo |
| P2 | Imagem de compilação `eclipse-temurin:21-jre`. Se não tiver `curl`, usa-se outra ferramenta de download presente nela. | Detalhe técnico omitido na PRD |
| P3 | O jar é o `plantuml.jar` da release estável mais recente de `github.com/plantuml/plantuml/releases`; a versão obtida com `-version` é anotada na entrega da etapa, para o README (F07). | Detalhe técnico omitido na PRD |
| P4 | A PRD pede que o download seja confirmado com o usuário. A confirmação cobre o jar e também a imagem Java, caso ela ainda não exista na máquina, informando nome, origem e tamanho. Ela é pedida antes da primeira execução e informa que cada novo contêiner repete o download do jar. | Recomendação aplicada |
| P5 | Durante a etapa, um mesmo contêiner pode ser reaproveitado entre as compilações de C1, C2 e C3, para baixar o jar uma vez só; ele é removido ao fim. O gate usa um contêiner novo. | Recomendação aplicada |
| P6 | O plugin também produz um nível 4 e um arquivo `.md` de análise. Nenhum dos dois é mantido em `docs/c4/`. | PRD Seção 7 (nível 4 fora) |
| P7 | Rótulos, descrições e títulos são em pt-BR; nomes de tecnologias, produtos e protocolos ficam como são. Textos fixos gerados pela biblioteca, como a legenda, não são traduzidos. | Detalhe técnico omitido na PRD |
| P8 | O C3 detalha o container que atende o painel e a API. Se houver outros processos com o mesmo código, o tratamento é o mesmo do HLD (F05). | Recomendação aplicada |
| P9 | Elementos que só existem no ambiente de desenvolvimento, se houver, são apresentados como o HLD os apresentar, sem virar sistema externo de produção. | Recomendação aplicada |
| P10 | O contract usa a extensão `## Document` (código `DOC`), verificada por inspeção de arquivos e comandos de leitura, e `## CLI` (código `CLI`) para o comportamento de comandos git e docker. Não há `## Service`. | Superfície ambígua: o produto é documentação |
| P11 | Não há testes unitários; a estratégia de testes são conferências. | Produto é documentação |
| P12 | Quality gates: `restricao-de-escopo`, `historico-intacto` e `compilacao-c4`. `pint` e `phpunit` ficam fora porque o código não muda. | Inclusão automática dos gates aplicáveis |
| P13 | O critério de integração "Containers e componentes dos `.puml` (F06) correspondem ao retrato de F01 e à lista do HLD (F05)" entra no contract da F06: a F06 é a dona e tudo o que ele exige está no fecho de dependências. | Recomendação aplicada |
| P14 | Não se cria issue no GitHub. | Flag `create-issue` ausente |

### 3.3 Rastreabilidade com a PRD

| Bloco da PRD | Onde está nesta especificação |
|---|---|
| F06 Consumes e Provides | Seção 1 |
| F06 Capabilities | Seções 4 e 5 |
| F06 Experience | Seções 2 e 5; `plan.md` |
| Error Handling de F08 sobre `-checkonly` | Seção 6 |

## 4. Componentes

| Arquivo | Novo/Modificado | Finalidade | Responsabilidades |
|---|---|---|---|
| `docs/c4/horalis-c1.puml` | Novo | Contexto | Horalis como sistema, pessoas e sistemas externos de hoje, sem detalhe interno |
| `docs/c4/horalis-c2.puml` | Novo | Containers | Todos os containers de hoje, com tecnologia; cada relação com tecnologia ou protocolo |
| `docs/c4/horalis-c3.puml` | Novo | Componentes | Componentes do container da aplicação e suas relações com os demais elementos |
| `docs/adrs/mapeamento/erros-da-ia.md` | Modificado | Registro de erros | Cada erro com a evidência que o denunciou e a correção |

## 5. Regras de construção

**Comuns aos três níveis**
- Cada arquivo é autônomo: um bloco `@startuml horalis-cN` / `@enduml`, `!pragma charset UTF-8`, um `!include` da biblioteca C4 do nível, título em pt-BR com o nível e legenda.
- Um elemento que aparece em mais de um nível usa o mesmo alias e o mesmo nome em todos, iguais aos termos do HLD.
- Todo elemento tem origem no HLD e no retrato do HEAD e foi conferido no código ou na configuração. Nada entra por inferência do gerador.
- O que foi removido do sistema não aparece, nem como nota ou elemento esmaecido. A lista de mudanças desfeitas do inventário (F01) serve de lista de exclusão.
- O que o HLD declara como não confirmado não é apresentado como certo.

**C1**: pessoas e sistemas externos com que a Horalis se relaciona hoje; o app do paciente aparece apenas como cliente da API, sem funcionamento interno, na posição que o HLD lhe der.

**C2**: todos os containers que existem hoje, conferidos contra o retrato do HEAD e o `docker-compose.yml`. Toda relação (`Rel` e variantes) preenche o parâmetro de tecnologia com o protocolo ou a tecnologia realmente usados.

**C3**: um `Container_Boundary` do container da aplicação com seus componentes. Componentes correspondem a agrupamentos do código com responsabilidade própria, os mesmos do HLD, e não a uma classe por caixa.

**Correspondência com o HLD**: os conjuntos de pessoas, sistemas externos, containers e componentes dos `.puml` são os mesmos da lista do HLD, sem faltas nem sobras.

## 6. Tratamento de falhas

| Situação | Tratamento |
|---|---|
| `-checkonly` com código diferente de 0 | O diagrama é corrigido usando a saída do erro e recompilado antes de seguir |
| Menos de três arquivos em `docs/c4/*.puml` | A compilação não é aceita, mesmo com código 0 |
| Elemento do rascunho sem fonte | Removido e registrado em `erros-da-ia.md` |
| Elemento do código ausente no HLD ou no retrato, ou o inverso | A divergência é relatada e devolvida a F05 ou F01; o diagrama só é aceito depois de resolvida |
| Usuário não autoriza o download | A etapa para na compilação e o usuário é avisado; o gate não é dado como aprovado |
| Docker indisponível ou download falho | Mesmo tratamento; nada é instalado no host como alternativa |

## 7. Estratégia de conferência

| Conferência | Alvo | Como é feita | Resultado esperado |
|---|---|---|---|
| Arquivos e inclusão | `docs/c4/` | Listagem e busca por `!include <C4/` | Três `.puml`, um por nível, cada um com a biblioteca |
| Compilação | Os três `.puml` | Comando do gate `compilacao-c4` | Código 0, com três arquivos analisados |
| Protocolos do C2 | `horalis-c2.puml` | Leitura de cada linha de relação | Quarto parâmetro preenchido em todas |
| Fontes | Todos os elementos e relações | Tabela de trabalho elemento, arquivo do HEAD que o sustenta, item do HLD | Nenhuma linha sem arquivo |
| Remoções | Os três níveis | Busca pelos nomes das mudanças desfeitas do inventário | Nenhuma ocorrência como elemento atual |
| Coerência | `.puml`, HLD e retrato | Comparação dos conjuntos de nomes | Iguais |
| Isolamento | Host e repositório | `git status`, `git ls-files` e `docker ps -a` | Sem jar, `Dockerfile` novo, script ou contêiner remanescente |

A tabela de trabalho é temporária e não entra no repositório.
