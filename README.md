# Arqueologia de decisões: Horalis

Reconstrução das decisões de arquitetura do Horalis a partir do código, do histórico do git e dos rastros deixados pelo time, com o retrato do sistema atual em um HLD e em diagramas C4. O [enunciado original do desafio](https://github.com/bgoulart/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md) está no commit base.

## Onde está cada parte, em ordem de leitura

1. [Índice das ADRs](docs/adrs/README.md): linha do tempo, relações e candidatos descartados.
2. ADRs em [docs/adrs/](docs/adrs/): 16 registros, de `ADR-001` a `ADR-016`.
3. [HLD](docs/HLD.md): o sistema como está no HEAD, com os riscos.
4. Diagramas: [contexto](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml).
5. Bastidores: [mapeamento das fontes](docs/adrs/mapeamento/inventario.md), [triagem](docs/adrs/triagem/triagem-de-candidatos.md), [conferência das ADRs](docs/adrs/conferencia/conferencia-das-adrs.md) e [erros da IA](docs/adrs/mapeamento/erros-da-ia.md).

## Ferramentas de IA e seus papéis

| Ferramenta | Papel |
|---|---|
| Claude Code com o modelo Claude Sonnet 5.6 | conduziu o trabalho: leu o código e os rastros, escreveu os documentos e rodou as conferências |
| skill `prd-writer` | PRD do trabalho, em `docs/adrs/prd/` |
| skill `spec-writer` | spec, plano e contrato de cada uma das oito funcionalidades |
| plugin `adrs-management`, agente `adr-analyzer` | rascunho de mapeamento e candidatos, usado como contraprova |
| plugin `adrs-management`, agente `adr-generator` | rascunho de três decisões (unificação do banco, AWS e WhatsApp), usado como contraprova |

As ADRs foram escritas direto das fontes, e não a partir do `adr-generator`; o `adr-link` e o gerador de C4 não foram usados. A execução foi delegada à IA. A lista de candidatos foi aprovada pelo autor **depois** de as ADRs estarem escritas, e os textos **não passaram por revisão humana**.

## Ordem de trabalho

1. PRD e specs.
2. Investigação das fontes: rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), histórico até `683762f` e código; inventário com cada item marcado como provado, relatado ou lacuna.
3. Triagem dos candidatos pelos 3 Es (estrutural, evidente, estável).
4. ADRs e conferência de hashes, caminhos, datas e relações.
5. Índice e linha do tempo.
6. HLD, só por leitura de código; a aplicação não foi executada.
7. Diagramas C4, compilados com PlantUML dentro do Docker.
8. Este README e a verificação final.

## Prompts usados

Os textos abaixo são os que foram enviados, copiados do registro da sessão. `[...]` marca caminhos locais cortados. Os prompts do autor são curtos porque o detalhe de cada etapa veio das skills (`prd-writer` e `spec-writer`) e das specs que elas geraram; os prompts longos aos agentes foram escritos pela IA.

### Escritos pelo autor

**Definir o trabalho.** O enunciado inteiro entra como contexto, e a skill conduz uma entrevista antes de escrever o PRD:

```text
/prd-writer @README.md
```

**Dimensionar antes de gerar.** Pedir o tamanho do plano antes das specs:

```text
/spec-writer das features, mas antes responda quantas waves e quantas features
```

**Restringir o ambiente.** Levou a compilação dos diagramas para um contêiner descartável:

```text
Não quero instalar Java na máquina, tem que ficar tudo dentro do docker
```

**Delegar a execução.** A partir daqui a IA seguiu sem parar para aprovação, o que explica a lista de candidatos ter sido aprovada depois das ADRs:

```text
Então faça todas as features, tens permissão para fazer todas essas features
```

**Cobrar a conferência contra a fonte.** A pergunta fez a IA reler o enunciado em vez do próprio PRD, e descobrir que o critério que ela marcava como reprovado não vinha dele:

```text
De acordo com o enunciado, tudo foi feito?
```

### Escritos pela IA para os agentes

**Mapeamento e candidatos**, enviado ao `adr-analyzer`:

```text
Repositório: [...] (Laravel 10, sistema de agendamento). Faça o mapeamento (fase 1) e, em seguida, a identificação de ADRs potenciais (fase 2) para todos os módulos, sem pedir confirmação. Fontes: código, histórico git até 683762f e os rastros em contexto/, docs/ARQUITETURA.md e docs/postmortems/. Grave TUDO apenas em docs/adrs/mapeamento/rascunho/ (use como output-dir), nada fora dali. Escreva em pt-BR. Não faça commit. Na resposta final, liste os candidatos com os hashes que você usou, em no máximo 40 linhas.
```

**Contraprova de uma decisão**, enviado ao `adr-generator` (o mesmo modelo serviu para a unificação do banco e para a AWS):

```text
Gere um ADR em pt-BR a partir do arquivo [...]/whatsapp-principal-com-fallback-para-sms.md (--language=pt-BR, --output-dir=[...]). Repositório: [...] (só leitura: não altere, não crie e não commite nada dentro dele; escreva apenas na pasta de saída). Não leia docs/adrs/ADR-*.md. Retorne o caminho do arquivo gerado.
```

A proibição de ler as ADRs já escritas manteve o rascunho independente: foi ele que apontou que o SMS só entra quando o erro aparece no envio, sem confirmação de entrega, e o ponto entrou na ADR-014.

## Erros da IA

Todos estão no [registro](docs/adrs/mapeamento/erros-da-ia.md). Três deles:

1. **Rastro no canal errado.** O rascunho do plugin citava `contexto/slack/arquitetura.md` (2023-09-12) como fonte do anúncio do WhatsApp. Evidência: esse arquivo não tem mensagem em 2023-09; o anúncio está em `contexto/slack/geral.md`. Correção: as ADRs citam o arquivo certo e o rascunho está marcado como não verificado.
2. **Plano de ata tratado como implementado.** A primeira versão da ADR-013 dizia que os jobs carregam a clínica, copiando a ata de 2022-05-20. Evidência: o commit `827b1b7` removeu a clínica do job `app/Jobs/EnviarLembreteAgendamento.php`. Correção: a ADR-013 registra a diferença entre o plano e o código.
3. **Confiança no balanceador que não existe no HEAD.** O rascunho do plugin e a primeira versão da ADR-009 apresentavam `app/Http/Middleware/TrustProxies.php` como prova disso. Evidência: o commit `69b2887` definiu a lista como `'*'`, e o commit `40d1dc9` a deixou vazia. Correção: a ADR-009 descreve a mudança e o HLD registra o risco.

## Candidatos que não viraram ADR

O [índice](docs/adrs/README.md#candidatos-avaliados-que-não-viraram-adr) justifica cada descarte:

- Busca de pacientes com Scout e Meilisearch
- Upgrades de versão de PHP e Laravel
- Trocar php-cs-fixer pelo Pint
- API GraphQL e agenda em microsserviço, previstas em 2019
- Timeout, tentativas e backoff do job de lembrete
- Comparar o horário do lembrete no fuso da clínica
- Deploy com migration fora do horário comercial
- Monitoramento de erros com Sentry
- Extrair a disponibilidade para um serviço
- Identificar a clínica da API por cabeçalho após a unificação
- Evento de mudança de status do agendamento com listeners
