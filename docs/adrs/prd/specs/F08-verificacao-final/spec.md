# Especificação técnica: F08. Verificação final

## 1. Visão geral

### O que
Uma conferência de ponta a ponta da entrega: todos os critérios de aceite da Seção 9 do PRD (F01 a F08 e os de integração) são verificados sobre as versões finais commitadas na `main`, e o resultado vira um relatório com o veredito de cada critério.

### Por que
As funcionalidades anteriores conferem cada uma a sua parte. Falta conferir o conjunto, depois que tudo está pronto, contra as restrições do git e contra as incoerências que só aparecem entre documentos. O push vem depois e é feito pelo usuário.

### Escopo

**Incluído:**
- Conferência dos critérios de F01 a F07, dos critérios de F08 e dos critérios de integração da Seção 9 do PRD.
- Restrições do git com base em `683762f`.
- Compilação dos três `.puml`.
- Relatório com veredito por critério, entregue ao usuário.
- Devolução de cada falha à funcionalidade de origem e repetição da verificação.

**Entradas (Consumes):**
- F03: arquivos das ADRs.
- F04: índice das decisões.
- F05: `docs/HLD.md`.
- F06: arquivos `.puml`.
- F07: `README.md` da raiz.
- Pela cadeia de dependências, também as saídas de F01 (inventário, divergências, lacunas, retrato do HEAD, registro de erros da IA) e de F02 (lista aprovada e descartes), necessárias para conferir os critérios dessas funcionalidades.

**Saídas (Provides):** o PRD não declara. A funcionalidade entrega o relatório ao usuário.

**Excluído:**
- Corrigir o conteúdo reprovado (cabe à funcionalidade de origem).
- Alterar código, configuração, testes ou rastros.
- Executar a aplicação.
- Fazer push, rebase, squash ou qualquer reescrita de histórico.
- Conferir a lista interna do avaliador, que não é divulgada.

## 2. Impacto na arquitetura

Não há componente de software. A funcionalidade lê o repositório e produz um documento.

```mermaid
graph TD
    PRD["PRD, Seção 9"] --> V["Verificação final"]
    ENT["ADRs, índice, HLD, C4 e README"] --> V
    MAP["Mapeamento e triagem"] --> V
    GIT["Histórico do git"] --> V
    V --> C4["PlantUML em contêiner descartável"]
    C4 --> V
    V --> REL["Relatório de verificação"]
    REL --> U["Usuário"]
    REL -- "reprovado" --> ORI["Funcionalidade de origem"]
    ORI --> V
```

## 3. Decisões técnicas

| Decisão | Abordagem escolhida | Alternativa considerada | Custo aceito |
|---|---|---|---|
| Objeto da conferência | Versões commitadas na `main`, com árvore de trabalho sem diferença nos caminhos da entrega | Conferir a árvore de trabalho | É preciso commitar antes de verificar |
| Forma da conferência | Comandos para o que é mecânico e leitura contra as fontes para o que é semântico, com a evidência anotada nos dois casos | Script no repositório | A repetição é manual; um script fora dos caminhos permitidos violaria a restrição de escopo |
| Destino do relatório | `docs/adrs/verificacao/relatorio-final.md`, além de um resumo na conversa | Só na conversa | Mais um arquivo na entrega |
| Critério que a IA não consegue provar sozinha | Veredito `pendente do usuário`, com o que o usuário precisa fazer | Marcar como `aprovado` | O relatório pode terminar com pendências |
| Casos negativos | Ensaiados em clones descartáveis fora do repositório | Alterar o repositório e reverter | Custo de criar os clones |

## 4. Componentes

| Caminho | Novo/Modificado | Finalidade | Responsabilidades |
|---|---|---|---|
| `docs/adrs/verificacao/relatorio-final.md` | Novo | Relatório de verificação | Commit verificado, veredito e evidência por critério, falhas com a origem, pendências do usuário |

Arquivos apenas lidos:

| Caminho | Origem |
|---|---|
| `docs/adrs/prd/prd-arqueologia-de-decisoes.md` | PRD |
| `docs/adrs/mapeamento/` | F01 |
| Lista aprovada e registro da aprovação, em `docs/adrs/triagem/triagem-de-candidatos.md` | F02 |
| `docs/adrs/ADR-*.md` | F03 |
| `docs/adrs/README.md` | F04 |
| `docs/HLD.md` | F05 |
| `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml` | F06 |
| `README.md` | F07 |

## Requisitos e regras de negócio

### Regras de veredito
- Cada critério da Seção 9 recebe exatamente um veredito: `aprovado`, `reprovado` ou `pendente do usuário`.
- Um veredito sem comando, saída ou trecho que o sustente não é aceito.
- `aprovado` exige que todos os itens do universo do critério tenham sido conferidos (todos os hashes, todos os caminhos, todos os links), não uma amostra.
- O resultado geral é `reprovado` se houver qualquer critério reprovado.
- Um critério cujo artefato não existe é `reprovado`, não omitido.

### Conteúdo do relatório
- Hash do commit verificado e data da conferência.
- Uma linha por critério: funcionalidade, texto literal do PRD, veredito, evidência (comando e resultado, ou arquivo e trecho) e, na falha, a funcionalidade de origem.
- Seção separada com as pendências do usuário.
- Resumo com a contagem por veredito e o resultado geral.

### Conferências mecânicas mínimas
- Ancestralidade e `git diff --stat` com as quatro exclusões.
- `git status --porcelain`: a única alteração local admitida é a do `.gitignore`; arquivos não rastreados fora dos caminhos permitidos também são apontados.
- `git log --oneline 683762f..main`: um commit por etapa; `git rev-list --merges 683762f..main` é informado.
- `git log 683762f..main -- .gitignore` vazio.
- Nas ADRs: quantidade, nomes, numeração, ordem das datas, metadados, seções, links, e todo hash e caminho citado (`git cat-file -e`, `git log main --oneline -- <caminho>`).
- No índice: linhas e setas do Mermaid contra os metadados das ADRs.
- Nos `.puml`: existência dos três arquivos, inclusão da biblioteca C4 e `-checkonly`.
- No README: contagem de blocos de prompt, de erros da IA e abertura dos caminhos citados.

A lista de critérios é lida do PRD no momento da conferência. Na versão atual são 29 de F01 a F07, 4 de F08 e 10 de integração.

### Fluxo de uso
1. A IA confere o estado do repositório e executa as conferências.
2. Entrega o relatório ao usuário, com aprovado ou reprovado por critério.
3. Cada falha volta para a funcionalidade de origem.
4. Após a correção, a verificação é repetida por inteiro e o relatório é substituído.
5. Com o relatório commitado, as restrições do git são conferidas de novo e o resultado é informado ao usuário.
6. O usuário resolve as pendências e faz o push.

## Tratamento de erros

| Situação | Comportamento |
|---|---|
| Arquivo alterado fora dos caminhos permitidos | Entrega bloqueada. Mensagem: "fora do escopo: <arquivo>" |
| `-checkonly` diferente de 0 | O diagrama volta para F06 com a saída do erro |
| Commit base não é ancestral da `main` | O trabalho para e o usuário é avisado, sem reescrever histórico |
| Hash ou caminho citado em ADR não existe | Critério reprovado e devolvido a F03, com as mensagens definidas para F03 no PRD |
| Docker indisponível ou download não autorizado | O critério de compilação fica `pendente do usuário`; nunca `aprovado` |
| Artefato esperado ausente | Critério reprovado, com o caminho que faltou |

## 7. Estratégia de testes

Não há testes unitários: o produto é documentação. As conferências abaixo validam a própria verificação.

| Conferência | Como | O que se espera |
|---|---|---|
| Cobertura do relatório | Comparar as linhas do relatório com as caixas da Seção 9 do PRD | Mesma quantidade e texto literal, sem faltas nem repetições |
| Amostra de reexecução | Rodar de novo os comandos anotados como evidência | Mesmo resultado |
| Fora de escopo | Clone descartável com um arquivo alterado em `app/` e commitado | Bloqueio com "fora do escopo: <arquivo>" |
| Diagrama inválido | Clone descartável com um `.puml` com erro de sintaxe | `-checkonly` diferente de 0 e falha atribuída a F06 |
| Base não ancestral | Clone descartável com histórico órfão | Parada e aviso, sem reescrita |
| Repositório original | `git status` e `git log` antes e depois dos ensaios | Inalterado pelos ensaios |

Os clones ficam fora do repositório e não são commitados.

## Premissas e decisões adotadas sem entrevista

| Premissa | Origem na Auto-Accept Policy | Observação para revisão |
|---|---|---|
| Escopo completo: o PRD não separa Core e Full | Sem blocos de escopo | |
| Complexidade `simple`; seções 5 (contratos de API) e 6 (modelo de dados) omitidas | Regra de escala da skill | |
| Superfícies do contract: `## Document` (DOC), extensão para inspeção de arquivos, e `## CLI` para git e docker; sem `## Service` | Briefing | |
| Relatório em `docs/adrs/verificacao/relatorio-final.md`, commitado como a etapa de F08 | Detalhe ausente no PRD | O PRD diz apenas que o relatório é entregue ao usuário |
| Terceiro veredito `pendente do usuário` | Detalhe ausente no PRD | O PRD fala em aprovado ou reprovado |
| A renderização do Mermaid no GitHub só pode ser confirmada após o push; antes dele, a sintaxe é conferida por leitura e o critério fica `pendente do usuário`, salvo se F04 tiver deixado evidência de renderização | Detalhe ausente no PRD | Ver contradição abaixo |
| Aprovação da lista antes da primeira ADR: provada pelo registro de F02 e pela ordem dos commits; sem registro, fica `pendente do usuário` | Detalhe ausente no PRD | |
| "Nenhum push feito pela IA": `origin/main` em `683762f` e sem "update by push" no reflog; se houver push, a IA pergunta ao usuário quem o fez | Detalhe ausente no PRD | O git não registra quem executou o push |
| "Etapa" é cada entrega de funcionalidade ou artefato de planejamento, em um commit | Detalhe ausente no PRD | Correções após reprovação entram como commits novos |
| Todos os hashes e caminhos das ADRs são conferidos, e não só um de cada | Recomendação | O enunciado e a métrica 2 do PRD exigem 100%; o critério de F03 pede "pelo menos 1" |
| Os critérios do enunciado são lidos por `git show 683762f:README.md`, porque F07 substitui o `README.md` | Recomendação | |
| Compilação com a imagem `eclipse-temurin:21-jre` e o jar da release mais recente, baixado dentro do contêiner; reaproveita o comando de F06 se ele for diferente | Tecnologia nova no repositório | A disponibilidade de `curl` na imagem é conferida na primeira execução; o download é confirmado com o usuário |
| Quality gates incluídos: restricao-de-escopo, historico-intacto e compilacao-c4; pint e phpunit fora, porque o código não muda | Briefing | |

### Pontos do PRD a revisar
- O critério de F04 exige Mermaid que renderiza no GitHub, mas o push é do usuário e acontece depois de F08.
- O critério de F03 foi alinhado ao enunciado: todos os hashes e caminhos citados precisam existir.
- O bloco Consumes e as dependências de F08 citam só F03 a F07, embora F08 confira também os critérios de F01 e F02.

## Rastreabilidade ao PRD

| Bloco do PRD | Onde está nesta especificação |
|---|---|
| Consumes | Escopo (entradas) e Componentes |
| Capabilities | Requisitos e regras de negócio; Decisões técnicas |
| Experience | Fluxo de uso |
| Error Handling | Tratamento de erros |
