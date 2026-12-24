# Especificação: F05. HLD do estado atual

**Complexidade:** simple
**Dependências (PRD Seção 8):** F01 (retrato do HEAD), F03 (ADRs)
**Consumidores:** F06, F07, F08

## 1. Visão geral técnica

**O quê:** escrever `docs/HLD.md`, o retrato da arquitetura da Horalis como ela está no HEAD, em 10 seções. O retrato parte do que a F01 registrou, é reconferido no código e liga cada escolha descrita à ADR vigente produzida pela F03.

**Por quê:** quem chega ao projeto precisa localizar componentes e fluxos sem tratar como atual o que já mudou. O `docs/ARQUITETURA.md` é a visão de 2019 e serve só de contraste, nunca de fonte do estado atual.

**Método:** somente leitura. A aplicação não é executada. O que a leitura não confirma é declarado como não confirmado. O código, a configuração, os testes e os rastros não são alterados.

**Escopo incluído:**
- As 10 seções do HLD, em pt-BR.
- Retrato do HEAD conferido no código, com todos os containers que existem hoje.
- Links para as ADRs vigentes das escolhas descritas.
- Riscos e problemas encontrados, reunidos na seção de riscos.
- Contrato de saída para a F06: listas de pessoas, sistemas externos, containers, componentes e tecnologias.
- Integração com F01 (correspondência com o retrato do HEAD) e com F03 (concordância com as ADRs).

**Escopo excluído:**
- Diagramas C4 (F06), índice e linha do tempo (F04), `README.md` (F07) e verificação consolidada (F08).
- Alterar ADRs ou o mapeamento. Um erro encontrado neles volta para a funcionalidade de origem.
- Correção de bugs, refatoração, execução da aplicação e decisões novas.

## 2. Impacto na arquitetura

Nenhum código muda. Os artefatos afetados são documentos.

```mermaid
graph TD
    A["Retrato do HEAD (F01) em docs/adrs/mapeamento/"] --> D["docs/HLD.md"]
    B["ADRs (F03) em docs/adrs/"] --> D
    C["Código e configuração no HEAD"] --> D
    D --> E["F06: diagramas C4"]
    D --> F["F07: README"]
    D --> G["F08: verificação final"]
    D -.-> H["docs/adrs/mapeamento/erros-da-ia.md"]
```

## 3. Decisões técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Trade-off |
|---|---|---|---|
| Fonte do estado atual | O código no HEAD decide. O retrato da F01 é o roteiro e cada item é reconferido | Copiar o retrato da F01 sem reler o código | Mais leitura, em troca de não herdar erros do mapeamento |
| Divergência entre retrato e código | O HLD segue o código, a divergência é registrada em `erros-da-ia.md` e o usuário é avisado para corrigir a F01 | Seguir o retrato | A F01 pode precisar de um ajuste posterior |
| Forma da lista para a F06 | Tabelas nas seções 2 e 3, com nomes que a F06 reutiliza sem alterar | Anexo separado | O HLD fica um pouco mais tabular |
| Diagramas no HLD | Nenhum. Os fluxos são listas numeradas e os diagramas são os C4 da F06 | Mermaid no HLD | Leitura menos visual, sem um segundo desenho para divergir do C4 |

## 4. Componentes

### Artefatos

| Caminho | Novo/Modificado | Propósito | Responsabilidades |
|---|---|---|---|
| `docs/HLD.md` | Novo | Retrato do HEAD | 10 seções, listas para o C4, links para ADRs, riscos |
| `docs/adrs/mapeamento/erros-da-ia.md` | Modificado (criado pela F01) | Registro contínuo de erros da IA | Recebe os erros percebidos na conferência do HLD, com evidência e correção |

### Pontos de leitura no HEAD

Lista mínima de onde procurar. Ela não antecipa o que será encontrado.

| Seção do HLD | Onde ler |
|---|---|
| Arquitetura geral | `docker-compose.yml`, `docker/`, `config/` |
| Componentes | `app/`, `composer.json` |
| Fluxo de requisição | `routes/`, `app/Http/`, `app/Console/`, `app/Jobs/`, `app/Events/`, `app/Listeners/` |
| Modelo de dados | `database/migrations/`, `app/Models/` |
| Interfaces públicas | `routes/web.php`, `routes/api.php`, `app/Http/Resources/`, `app/Console/Commands/` |
| Escalabilidade | `docker-compose.yml`, `config/queue.php`, `config/cache.php`, `config/session.php` |
| Segurança | `config/auth.php`, `config/sanctum.php`, `config/hashing.php`, `app/Http/Middleware/`, `app/Providers/` |
| Observabilidade | `config/logging.php`, `config/sentry.php`, `app/Exceptions/` |
| Riscos | Todo o código lido, `tests/`, divergências e lacunas da F01 |

## 5. Contratos: estrutura do documento

Não há API. O contrato desta funcionalidade é a forma do `docs/HLD.md`.

### Títulos das seções (nível 2, nesta ordem)

1. `## 1. Objetivo técnico`
2. `## 2. Arquitetura geral`
3. `## 3. Componentes`
4. `## 4. Fluxo de requisição`
5. `## 5. Modelo de dados`
6. `## 6. Interfaces públicas`
7. `## 7. Escalabilidade`
8. `## 8. Segurança`
9. `## 9. Observabilidade`
10. `## 10. Riscos`

### Listas fornecidas à F06

| Lista | Local | Colunas |
|---|---|---|
| Pessoas | Seção 2, `### Pessoas` | Nome, como usa o sistema, evidência |
| Sistemas externos | Seção 2, `### Sistemas externos` | Nome, propósito, tecnologia ou protocolo, evidência |
| Containers | Seção 2, `### Containers` | Nome, responsabilidade, tecnologia, evidência |
| Relações entre os itens acima | Seção 2, `### Relações` | Origem, destino, tecnologia ou protocolo, evidência |
| Componentes do container da aplicação | Seção 3 | Nome, responsabilidade, tecnologia, evidência |

### Regras de escrita

- **Evidência:** cada linha de tabela e cada afirmação sobre o sistema aponta um caminho existente no HEAD, entre crases e relativo à raiz. Hash de commit é opcional e, quando citado, precisa existir.
- **ADR vigente:** ADR com status `Accepted`. O link é relativo a `docs/`, no formato `[ADR-NNN](adrs/ADR-NNN-titulo-em-kebab-case.md)`, e fica junto da descrição da escolha. Não há link para ADR `Proposed`, `Rejected`, `Deprecated` ou `Superseded`.
- **Emenda:** quando a ADR vigente foi emendada e as duas continuam `Accepted`, o HLD descreve o resultado em vigor e linka as duas.
- **Motivos e consequências:** o HLD só repete o que a ADR linkada afirma, inclusive a fonte adotada em caso de divergência. Onde a ADR traz `Needs Input`, o HLD omite o motivo ou o declara como `Needs Input`, dizendo o que falta saber.
- **Não confirmado:** afirmação que a leitura não confirma começa com `Não confirmado:` e diz o que seria preciso para confirmar.
- **Passado:** as seções 1 a 9 descrevem só o presente. Algo removido ou substituído aparece apenas na seção 10, identificado como removido, e somente quando deixou resíduo com risco.
- **Ambiente:** o que o `docker-compose.yml` define é o ambiente de desenvolvimento. Serviço que só substitui localmente algo externo é identificado como tal. O que as fontes não mostram sobre produção é `Não confirmado:`.
- **Riscos:** tabela com risco, evidência e impacto. Problema encontrado vai só para a seção 10, sem correção no código e sem decisão proposta.

### Exemplo de forma (conteúdo fictício)

```markdown
| Nome | Responsabilidade | Tecnologia | Evidência |
|---|---|---|---|
| <componente> | <o que faz> | <tecnologia lida no código> | `<caminho/no/head>` |

<escolha descrita> ([ADR-NNN](adrs/ADR-NNN-titulo.md)).

Não confirmado: <afirmação>; falta <o que confirmaria>.
```

## 6. Modelo de dados

Não se aplica: a funcionalidade não cria nem altera dados. A seção 5 do HLD descreve o modelo existente, lido das migrations em ordem cronológica (o estado final, não o inicial) e conferido com os models: entidades, campos relevantes para a arquitetura, relações e isolamento dos dados. Não é um dicionário de colunas.

## 7. Estratégia de testes

Testes unitários não se aplicam. As conferências são comandos e leitura, na raiz do repositório.

| Conferência | Como | Resultado esperado |
|---|---|---|
| Seções | `grep -n '^## ' docs/HLD.md` | As 10, na ordem |
| Caminhos citados | Para cada caminho entre crases, `git cat-file -e HEAD:<caminho>` | Todos com código 0 |
| Hashes citados | `git cat-file -e <hash>` | Todos com código 0 |
| Links | Extrair `](...)` e testar cada destino a partir de `docs/` | Todos os arquivos existem |
| Status das ADRs linkadas | Ler os metadados de cada destino | Todas `Accepted` |
| ADRs vigentes sem link | Percorrer as ADRs `Accepted` e procurar no HLD a escolha correspondente | Nenhuma escolha descrita sem link |
| Containers | `docker compose config --services` contra a seção 2 | Todo serviço representado |
| Interfaces | Ler `routes/` e os comandos contra a seção 6 | Sem faltas nem sobras |
| Modelo de dados | Ler as migrations contra a seção 5 | Sem entidade faltando ou já removida |
| Itens removidos | Percorrer as mudanças desfeitas da F01 e as afirmações de `docs/ARQUITETURA.md` | Nenhuma aparece como atual se não existe no HEAD |
| Frase por frase | Reler cada afirmação contra a evidência apontada | Sem afirmação sem prova |

## Premissas e defaults aplicados

Modo lote, sem entrevista. Cada linha registra um default da Auto-Accept Policy, para revisão posterior.

| # | Premissa | Linha da política |
|---|---|---|
| P1 | Escopo completo da F05; o PRD não separa Core e Full | Escopo |
| P2 | "ADR vigente" é a de status `Accepted` | Especificação parcial do PRD |
| P3 | Títulos das seções numerados, como na seção 5 desta especificação | Especificação parcial do PRD |
| P4 | As listas para a F06 ficam nas seções 2 e 3, em tabelas | Recomendação clara |
| P5 | Sem diagramas no HLD | Recomendação clara |
| P6 | O fluxo de requisição cobre ao menos o painel, a API do app do paciente e o caminho assíncrono dos lembretes, os três citados no PRD e no enunciado | Especificação parcial do PRD |
| P7 | A F01 entrega o retrato do HEAD em `docs/adrs/mapeamento/`; os nomes dos arquivos são os que a F01 definir | Especificação parcial do PRD |
| P8 | Pessoas, escalabilidade, segurança e observabilidade não estão no `Provides` da F01 e são levantadas pela F05 direto no código | Especificação parcial do PRD |
| P9 | O contract usa a extensão `## Document` (código `DOC`), verificada por inspeção de arquivos e comandos, e `## CLI` (código `CLI`) para comandos git e docker. Não há `## Service` | Recomendação clara (superfície de documentação) |
| P10 | `docker compose config --services` só lê o arquivo de composição; nenhum contêiner é iniciado | Recomendação clara |
| P11 | Quality gates: `restricao-de-escopo` e `historico-intacto`. `compilacao-c4` pertence à F06 e F08; pint e phpunit ficam fora porque o código não muda | Recomendação clara |
| P12 | A etapa gera um commit próprio na `main`, no padrão `docs: ...`, sem rebase, squash ou push | Padrão mais frequente no repositório |

## Rastreabilidade do PRD

| Bloco do PRD | Onde está nesta especificação |
|---|---|
| Consumes (F01, F03) | Seções 2, 4 e 5 |
| Provides | Seção 5 (listas para a F06) e `docs/HLD.md` |
| Capabilities | Seções 1 e 5 |
| Experience | Seções 1, 4 e 7 |
