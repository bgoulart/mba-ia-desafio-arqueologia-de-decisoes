# Horalis: Arqueologia de Decisões

## 1. Resumo Executivo

A Horalis é um SaaS de agendamento para clínicas, no ar desde 2019: um monólito em PHP 8.2 com Laravel 10, painel em Blade e uma API versionada para o app do paciente. As decisões que moldaram o sistema nunca foram registradas. Quem tomou boa parte delas já saiu, e o que resta é o código, o histórico do git e rastros incompletos (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`).

Este produto é o conjunto documental que reconstrói essas decisões e retrata a arquitetura de hoje: entre 8 e 16 ADRs em formato MADR, um índice com linha do tempo e grafo de relações, o HLD do estado atual, os diagramas C4 dos níveis 1 a 3 e um README que conta como a IA foi conduzida. Ele atende a tech lead, o time, os agentes de IA que trabalham no código e o avaliador do desafio.

O valor central é separar o que está provado do que só parece plausível. Toda afirmação aponta para um commit, um arquivo ou um rastro; o que as fontes não respondem fica marcado como Needs Input. A produção usa os plugins `adrs-management` como rascunho, seguidos de conferência afirmação por afirmação. O usuário aprova a lista de candidatos antes da escrita das ADRs e revisa a entrega final.

## 2. Problema e Oportunidade

### O problema

**Decisões sem registro**
- Nenhuma decisão de 6 anos e meio de sistema foi registrada como decisão.
- O CTO fundador e a primeira desenvolvedora saíram da empresa.
- Para parte das escolhas, a resposta do time atual é "sempre foi assim".

**Agentes de IA sem contexto confiável**
- Cada sessão nova começa sem saber nada do projeto.
- Os agentes tratam como vigente o que já mudou.
- Eles propõem mudanças sem saber por que o sistema é como é.

**Fontes incompletas e divergentes**
- O histórico (163 commits no base) prova o que mudou e quando, mas não diz por quê.
- Os rastros dizem por quê, mas têm lacunas e nem sempre concordam.
- O documento de arquitetura é de 2019 e pode não refletir o HEAD.

**IA que preenche lacunas**
- A IA completa o que falta com o que soa razoável.
- Um hash ou caminho inventado reprova o critério de evidências inteiro.

### A oportunidade

- **Decisões sem registro** se tornam ADRs datadas, com ciclo de vida e evidências.
- **Agentes sem contexto** passam a ler um índice, um HLD e um C4 que retratam só o que existe hoje.
- **Fontes divergentes** ficam expostas na própria ADR, com a fonte adotada e a justificativa.
- **Lacunas** viram Needs Input, dizendo o que falta saber, em vez de texto plausível.

## 3. Público-Alvo

### Usuários principais

**Camila Rocha, tech lead**
- Precisa saber por que o sistema é como é antes de aprovar mudanças.
- Precisa distinguir o que está provado do que ninguém sabe.
- Precisa de uma lista clara do que perguntar a quem ainda pode responder.

**Desenvolvedores e agentes de IA do time**
- Chegam sem conhecimento prévio do projeto.
- Precisam saber quais decisões estão vigentes e quais foram substituídas.
- Precisam de um retrato do HEAD, sem componentes que já deixaram de existir.

**Avaliador do desafio**
- Clona o fork completo e verifica hashes, caminhos, datas e restrições.
- Compara as ADRs com uma lista interna não divulgada.
- Renderiza o Mermaid no GitHub e compila os `.puml`.

### Perfil comum

Todos leem a documentação sem ter participado das decisões. Por isso cada afirmação precisa ser verificável no próprio repositório, sem depender da memória de ninguém.

## 4. Objetivos

### Objetivos do produto

1. **Reconstruir** as decisões arquiteturais de 2019 a 2025 como ADRs rastreáveis.
2. **Eliminar** afirmações sem prova.
3. **Organizar** as decisões em um índice que mostre tempo, relações e descartes.
4. **Retratar** a arquitetura do HEAD em HLD e C4.
5. **Documentar** a condução da IA de forma reproduzível.

### Métricas de sucesso

| Objetivo | Métrica | Condição de medição |
|---|---|---|
| 1 | De 8 a 16 ADRs, numeradas sem buracos e em ordem de data | Listagem de `docs/adrs/ADR-*.md` |
| 2 | 100% dos hashes e caminhos citados existem | `git cat-file -e <hash>` e `git log main --oneline -- <caminho>` |
| 3 | 100% das ADRs no índice, 100% das relações no Mermaid e no mínimo 4 candidatos descartados | Conferência do índice contra os metadados |
| 4 | 10 seções no HLD e 3 arquivos `.puml` com `-checkonly` retornando 0 | Leitura do HLD e execução do PlantUML |
| 5 | No mínimo 2 prompts e 2 erros da IA documentados | Leitura do `README.md` |

## 5. Histórias de Usuário

### F01. Mapeamento de fontes e evidências
- Como tech lead, quero um inventário das fontes para saber de onde cada informação pode vir.
- Como autor, quero uma linha do tempo de commits e rastros por tema para datar cada decisão.
- Como autor, quero as divergências e lacunas anotadas para não preenchê-las na escrita.

### F02. Triagem de candidatos
- Como autor, quero cada candidato avaliado pela regra dos 3 Es para decidir o que vira ADR.
- Como usuário responsável pela entrega, quero aprovar a lista antes da escrita para corrigir o recorte cedo.

### F03. ADRs reconstruídas
- Como desenvolvedor, quero uma ADR por decisão para entender contexto, opções e consequências.
- Como agente de IA, quero o status e as relações para não tratar como vigente o que foi substituído.
- Como tech lead, quero Needs Input explícito para saber o que ainda precisa ser perguntado.

### F04. Índice e linha do tempo
- Como leitor novo, quero uma porta de entrada em ordem cronológica.
- Como leitor, quero um diagrama das relações para ver o que substituiu o quê.
- Como avaliador, quero ver o que foi descartado e por quê.

### F05. HLD do estado atual
- Como desenvolvedor, quero o retrato do HEAD para localizar componentes e fluxos.
- Como tech lead, quero os riscos reunidos em um lugar, separados das ADRs.

### F06. Diagramas C4
- Como leitor, quero ver pessoas e sistemas externos (C1), containers (C2) e componentes da aplicação (C3).
- Como avaliador, quero que os três arquivos compilem sem erro.

### F07. README do processo
- Como avaliador, quero saber ferramentas, ordem de trabalho, prompts e erros da IA.
- Como leitor, quero saber onde está cada parte e em que ordem ler.

### F08. Verificação final
- Como usuário responsável pela entrega, quero todos os critérios de aceite conferidos antes do push.

## 6. Funcionalidades

### F01. Mapeamento de fontes e evidências

**Provides:**
- Inventário de evidências (hash, data, caminhos, trecho de rastro por tema), divergências e lacunas (usado por F02)
- Retrato do HEAD: componentes, containers, integrações, modelo de dados e interfaces (usado por F05, F06)

**Capabilities:**
- Cobre as três fontes: código no HEAD, histórico completo do git e os rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`).
- Começa por `contexto/LEIA-ME.md`.
- Trata `docs/ARQUITETURA.md` como a visão de 2019, não como o estado atual.
- Registra mudanças desfeitas (adotadas e depois removidas), com o commit de entrada e o de saída.
- Usa `adr-map` e `adr-identify` como rascunho; todo item é conferido no git antes de entrar no inventário.
- Saídas em `docs/adrs/mapeamento/`, sem arquivos no padrão `ADR-NNN-*.md`.

**Experience:** a IA lê as fontes, monta o inventário por tema e marca cada item como `provado` (commit ou arquivo), `relatado` (só rastro) ou `lacuna`. Erros da IA percebidos na conferência vão para `docs/adrs/mapeamento/erros-da-ia.md`, com a evidência e a correção. Esse registro continua em todas as etapas seguintes.

### F02. Triagem de candidatos

**Consumes:**
- F01: inventário de evidências, divergências e lacunas

**Provides:**
- Lista aprovada de decisões (título, data, janela, evidências, relações previstas) (usado por F03)
- Candidatos descartados com evidência e justificativa pelos 3 Es (usado por F04, F07)

**Capabilities:**
- Cada candidato é avaliado nos 3 Es: estrutural, evidente e estável.
- Aplica os critérios do curso de quando não usar ADR.
- Seleciona de 8 a 16 decisões e pelo menos 4 descartes.
- Separa decisões distintas: uma ADR nunca junta duas.
- A janela de cada decisão vai do primeiro registro nas fontes até o último commit que a implementa.

**Experience:** a lista é apresentada em uma tabela (candidato, veredito, 3 Es, evidências, data proposta). O usuário aprova, corta ou acrescenta. A escrita das ADRs só começa depois da aprovação.

### F03. ADRs reconstruídas

**Consumes:**
- F02: lista aprovada de decisões

**Provides:**
- Metadados das ADRs (número, título, status, data, link, relações) (usado por F04, F05)
- Motivos, consequências e marcações Needs Input (usado por F05)
- Arquivos das ADRs (usado por F07, F08)

**Capabilities:**
- Arquivos `docs/adrs/ADR-NNN-titulo-em-kebab-case.md`, a partir de 001, sem buracos, em ordem de data.
- Metadados: status (Proposed, Accepted, Rejected, Deprecated ou Superseded) e data AAAA-MM-DD.
- Relações com os termos `supersedes`, `superseded by`, `amends`, `amended by`, `depends on` e `relates to`, com link.
- Seções: contexto, opções consideradas, decisão, consequências positivas, consequências negativas e evidências.
- Cada ADR cita pelo menos 1 hash de commit e 1 caminho de arquivo, e os rastros de onde saiu o porquê.
- A data coincide com a de um commit ou rastro citado na própria ADR.
- Motivos, alternativas e consequências vêm das fontes. O que não vem é marcado `Needs Input`, dizendo o que falta saber.
- Divergência de motivo é registrada com a fonte adotada e a razão.
- Substituição e emenda aparecem nas duas ADRs do par; a substituída fica `Superseded`.
- Não registra decisões novas nem opinião sobre as antigas.
- Texto em pt-BR; status, termos de relação e `Needs Input` em inglês.

**Experience:** `adr-generate` produz o rascunho e `adr-link` propõe as relações. O pós-processo então corrige o formato (status, datas, marcação), acrescenta os commits e confere frase por frase. Relação proposta pelo plugin sem fonte que a sustente é removida.

**Error Handling:**
- Hash que falha em `git cat-file -e`: a citação é removida e a afirmação volta para conferência. Mensagem: "hash inexistente: <hash> em <ADR>".
- Caminho com `git log main --oneline -- <caminho>` vazio: mesmo tratamento. Mensagem: "caminho inexistente: <caminho> em <ADR>".
- Motivo sem fonte: substituído por `Needs Input`. Mensagem: "afirmação sem fonte em <ADR>, seção <seção>".
- Data sem commit ou rastro correspondente: a ADR não é aceita até a data ter prova.
- Renumeração após inclusão ou corte: todos os links entre ADRs são refeitos e conferidos.

### F04. Índice e linha do tempo

**Consumes:**
- F02: candidatos descartados com evidência e justificativa pelos 3 Es
- F03: metadados das ADRs (número, título, status, data, link, relações)

**Provides:**
- Índice das decisões (usado por F07, F08)

**Capabilities:**
- `docs/adrs/README.md` com a linha do tempo de todas as ADRs: número, título, status, data e link.
- Um diagrama Mermaid de relações que renderiza no GitHub.
- Toda relação dos metadados tem ao menos uma seta por par, e não há seta sem relação.
- No mínimo 4 candidatos descartados, cada um com hash ou rastro e a justificativa pelos 3 Es.

**Experience:** o leitor vê primeiro a linha do tempo, depois o grafo e por último os descartes. A renderização do Mermaid é conferida antes do aceite.

### F05. HLD do estado atual

**Consumes:**
- F01: retrato do HEAD (componentes, containers, integrações, modelo de dados, interfaces)
- F03: metadados das ADRs, motivos, consequências e marcações Needs Input

**Provides:**
- Lista de pessoas, sistemas externos, containers, componentes e tecnologias (usado por F06)
- Documento `docs/HLD.md` (usado por F07, F08)

**Capabilities:**
- 10 seções: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos.
- Retrata o HEAD, conferido no código; nada removido aparece como atual.
- Inclui todos os containers que existem hoje.
- Linka a ADR vigente de cada escolha descrita.
- Riscos e problemas encontrados ficam na seção de riscos; o código não é alterado.

**Experience:** cada seção é escrita a partir do código. A aplicação não é executada. O que a leitura não confirma é declarado como não confirmado.

### F06. Diagramas C4

**Consumes:**
- F01: retrato do HEAD (containers, integrações, componentes)
- F05: lista de pessoas, sistemas externos, containers, componentes e tecnologias

**Provides:**
- Arquivos `.puml` (usado por F07, F08)

**Capabilities:**
- `docs/c4/horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml`, com a biblioteca C4 do PlantUML.
- C1: pessoas e sistemas externos de hoje. C2: todos os containers, com tecnologia ou protocolo em cada relação. C3: componentes do container da aplicação.
- Os três retratam o mesmo sistema do HLD.
- Rótulos em pt-BR.
- Nada é instalado na máquina: Java e PlantUML rodam só dentro do Docker.
- A compilação usa um contêiner descartável com Java; o `plantuml.jar` das releases oficiais é baixado dentro dele, sem ficar no host nem no repositório. O download é confirmado com o usuário.
- Nenhum `Dockerfile` ou script de compilação é adicionado ao repositório.

**Experience:** o C1 é compilado assim que fica pronto, antes de seguir para C2 e C3. O gerador de C4 recebe o retrato do HEAD no lugar de um FDD.

### F07. README do processo

**Consumes:**
- F02: candidatos descartados com evidência e justificativa
- F03: arquivos das ADRs
- F04: índice das decisões
- F05: documento `docs/HLD.md`
- F06: arquivos `.puml`

**Provides:**
- `README.md` da raiz (usado por F08)

**Capabilities:**
- Substitui o `README.md` atual e mantém um link para o enunciado original.
- Lista as ferramentas de IA e o papel de cada uma.
- Descreve a ordem de investigação e de produção.
- Mostra no mínimo 2 prompts realmente usados, em blocos de código.
- Descreve no mínimo 2 erros reais da IA, com evidência e correção, tirados de `erros-da-ia.md`.
- Explica onde está cada parte e a ordem de leitura.

**Experience:** o README é escrito depois das demais partes, a partir do que de fato aconteceu. Se houver menos de 2 erros registrados, isso é informado ao usuário; nenhum erro é inventado.

### F08. Verificação final

**Consumes:**
- F03: arquivos das ADRs
- F04: índice das decisões
- F05: documento `docs/HLD.md`
- F06: arquivos `.puml`
- F07: `README.md` da raiz

**Capabilities:**
- Confere todos os critérios de aceite da Seção 9.
- Restrições do git, com base `683762f`: `git merge-base --is-ancestor 683762f main` e o `git diff --stat` excluindo os quatro caminhos permitidos.
- Um commit por etapa, por cima do histórico, sem rebase, squash ou force push.
- A alteração local do `.gitignore` não é commitada.
- O push é feito pelo usuário.

**Experience:** o resultado é um relatório com aprovado ou reprovado por critério. Cada falha volta para a funcionalidade de origem e a verificação é repetida.

**Error Handling:**
- Arquivo alterado fora dos caminhos permitidos: a entrega é bloqueada. Mensagem: "fora do escopo: <arquivo>".
- `-checkonly` diferente de 0: o diagrama volta para F06 com a saída do erro.
- Commit base que não é ancestral da `main`: o trabalho para e o usuário é avisado, sem reescrever histórico.

## 7. Fora de Escopo

**Outros documentos**
- RFC, FDD, LLD e engineering guidelines.
- PRD como parte da entrega avaliada. Este PRD é um artefato intermediário de planejamento em `docs/adrs/prd/`.
- O nível 4 do C4.

**Código e operação**
- Corrigir bugs, refatorar ou mudar código, configuração, testes ou rastros.
- Executar a aplicação.
- Atualização automática da documentação.

**Sistema**
- O funcionamento interno do app mobile, tratado só como cliente da API.

**Conteúdo**
- Decisões novas ou opiniões sobre as antigas dentro das ADRs.

## 8. Grafo de Dependências

| # | Funcionalidade | Prioridade | Dependências |
|---|---|---|---|
| F01 | Mapeamento de fontes e evidências | 1 | None |
| F02 | Triagem de candidatos | 1 | F01 |
| F03 | ADRs reconstruídas | 1 | F02 |
| F04 | Índice e linha do tempo | 1 | F02, F03 |
| F05 | HLD do estado atual | 1 | F01, F03 |
| F06 | Diagramas C4 | 1 | F01, F05 |
| F07 | README do processo | 1 | F02, F03, F04, F05, F06 |
| F08 | Verificação final | 1 | F03, F04, F05, F06, F07 |

### Ondas de execução

Funcionalidades da mesma onda podem ser feitas em paralelo. Uma onda começa depois que todas as anteriores terminam.

- **Onda 1**: F01
- **Onda 2**: F02
- **Onda 3**: F03
- **Onda 4**: F04, F05
- **Onda 5**: F06
- **Onda 6**: F07
- **Onda 7**: F08

### Níveis de prioridade
- **1** = Essencial: a entrega não funciona sem
- **2** = Importante: adiciona valor significativo
- **3** = Desejável: melhoria incremental

```mermaid
graph TD
  F01[Mapeamento] --> F02[Triagem]
  F02 --> F03[ADRs]
  F02 --> F04[Índice]
  F03 --> F04
  F01 --> F05[HLD]
  F03 --> F05
  F01 --> F06[C4]
  F05 --> F06
  F02 --> F07[README]
  F03 --> F07
  F04 --> F07
  F05 --> F07
  F06 --> F07
  F03 --> F08[Verificação]
  F04 --> F08
  F05 --> F08
  F06 --> F08
  F07 --> F08
```

## 9. Critérios de Aceite

### F01. Mapeamento de fontes e evidências
- [ ] O inventário cobre código, histórico e todos os arquivos de rastros.
- [ ] Cada item está marcado como `provado`, `relatado` ou `lacuna`.
- [ ] Todo hash do inventário passa em `git cat-file -e`.
- [ ] Nenhum arquivo de `docs/adrs/mapeamento/` segue o padrão `ADR-NNN-*.md`.

### F02. Triagem de candidatos
- [ ] Cada candidato tem avaliação dos 3 Es e evidência.
- [ ] Há de 8 a 16 selecionados e pelo menos 4 descartados.
- [ ] O usuário aprovou a lista antes da primeira ADR.

### F03. ADRs reconstruídas
- [ ] De 8 a 16 arquivos no padrão de nome, numerados de 001 sem buracos, em ordem de data.
- [ ] Cada ADR tem status válido, data AAAA-MM-DD e todas as seções.
- [ ] Cada ADR trata de uma única decisão.
- [ ] Cada ADR cita pelo menos 1 hash e 1 caminho, e todos os hashes e caminhos citados existem.
- [ ] A data de cada ADR coincide com um commit ou rastro citado e cai na janela da decisão.
- [ ] Lacunas aparecem como `Needs Input`, com o que falta saber.
- [ ] Divergências aparecem com a fonte adotada e a justificativa.
- [ ] Relações têm link; substituição e emenda aparecem nos dois lados; a substituída está `Superseded`.

### F04. Índice e linha do tempo
- [ ] Todas as ADRs aparecem em ordem, com número, título, status, data e link.
- [ ] O Mermaid renderiza no GitHub e coincide com os metadados, sem faltas nem sobras.
- [ ] Há pelo menos 4 descartes, cada um com evidência e justificativa pelos 3 Es.

### F05. HLD do estado atual
- [ ] As 10 seções estão presentes.
- [ ] Nada removido aparece como atual e nenhum container atual fica de fora.
- [ ] Toda escolha descrita que tem ADR vigente a linka, e os links funcionam.

### F06. Diagramas C4
- [ ] Há um `.puml` por nível, com o nível no nome e a biblioteca C4.
- [ ] `-checkonly` sobre `docs/c4/*.puml` retorna 0.
- [ ] Toda relação do C2 informa tecnologia ou protocolo.
- [ ] Nenhum nível mostra o que deixou de existir.

### F07. README do processo
- [ ] Lista ferramentas e papéis, e a ordem de trabalho.
- [ ] Tem pelo menos 2 prompts em blocos de código.
- [ ] Tem pelo menos 2 erros reais da IA, com evidência e correção.
- [ ] Explica a localização e a ordem de leitura.

### F08. Verificação final
- [ ] `git merge-base --is-ancestor 683762f main` retorna 0.
- [ ] `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista arquivos.
- [ ] Todos os critérios de F01 a F07 foram conferidos e o relatório foi entregue ao usuário.
- [ ] Nenhum push foi feito pela IA.

### Integração entre funcionalidades
- [ ] Todo candidato de F02 aponta para itens do inventário, das divergências ou das lacunas de F01.
- [ ] Cada decisão aprovada em F02 tem exatamente uma ADR em F03, e não há ADR fora da lista.
- [ ] Os descartes de F02 aparecem no índice (F04).
- [ ] Número, título, status, data, link e relações no índice (F04) são iguais aos das ADRs (F03).
- [ ] Componentes, containers, integrações, modelo de dados e interfaces do HLD (F05) correspondem ao retrato do HEAD (F01).
- [ ] Links, motivos e consequências citados no HLD (F05) concordam com as ADRs (F03), sem apresentar Needs Input como resposta.
- [ ] Containers e componentes dos `.puml` (F06) correspondem ao retrato de F01 e à lista do HLD (F05).
- [ ] Os descartes (F02) citados no README (F07) coincidem com os do índice.
- [ ] Os caminhos para ADRs, índice, HLD e C4 no README (F07) abrem os arquivos produzidos por F03 a F06.
- [ ] A verificação (F08) lê as versões finais das ADRs, do índice, do HLD, dos `.puml` e do README.
