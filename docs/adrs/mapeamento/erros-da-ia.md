# Erros da IA

Erros que de fato aconteceram neste trabalho. Formato: `ERR-NN`, com o que a IA afirmou, a evidência, a correção e a etapa. Hash inventado, quando houver, é escrito com o prefixo `inexistente:`.

### ERR-01: critério de verificação mais fraco que o do enunciado
- afirmação da IA: o PRD exigia, em cada ADR, ao menos 1 hash e 1 caminho existentes.
- evidência: o `README.md` do enunciado exige que todos os hashes e caminhos citados existam.
- correção: critério reescrito no PRD e nos specs da F03 e da F08.
- etapa: PRD

### ERR-02: rastro atribuído ao canal errado
- afirmação da IA: o rascunho do plugin cita `contexto/slack/arquitetura.md` (2023-09-12) como fonte do anúncio do WhatsApp.
- evidência: esse arquivo não tem mensagem em 2023-09; o anúncio está em `contexto/slack/geral.md`.
- correção: as ADRs do WhatsApp citam o arquivo certo; o rascunho fica marcado como não verificado.
- etapa: rascunho do plugin (mapeamento)

### ERR-03: plano de ata registrado como implementado
- afirmação da IA: a primeira versão da ADR-013 dizia que os jobs carregam a clínica, copiando a ata de 2022-05-20.
- evidência: o commit `827b1b7` removeu a clínica do job `app/Jobs/EnviarLembreteAgendamento.php`.
- correção: a ADR-013 registra a diferença entre o plano e o código.
- etapa: ADRs

### ERR-04: estado anterior apresentado como alternativa avaliada
- afirmação da IA: a primeira versão da ADR-009 listava "Permanecer na VPS" entre as opções consideradas.
- evidência: `contexto/slack/arquitetura.md` (2021-06-07) só anuncia o fim da migração; nenhuma fonte registra avaliação.
- correção: a opção foi trocada por `Needs Input`.
- etapa: ADRs

### ERR-05: confiança no balanceador afirmada sem valer no HEAD
- afirmação da IA: o rascunho do plugin e a primeira versão da ADR-009 apresentavam `app/Http/Middleware/TrustProxies.php` como prova de que a aplicação confia no balanceador.
- evidência: o commit `69b2887` definiu a lista como `'*'`, mas o commit `40d1dc9` a deixou vazia; no HEAD a propriedade não tem valor.
- correção: a ADR-009 descreve a mudança e o HLD registra o ponto como risco.
- etapa: rascunho do plugin e ADRs

### ERR-06: candidato sugerido pelo plugin omitido da triagem
- afirmação da IA: a triagem foi apresentada como a lista completa dos candidatos avaliados.
- evidência: o rascunho do `adr-analyzer` propunha o evento de mudança de status (commits `8aad4ed`, `9c5c3ab`, `3f24942`), que não constava como selecionado nem como descartado.
- correção: registrado como descartado C-27.
- etapa: triagem
