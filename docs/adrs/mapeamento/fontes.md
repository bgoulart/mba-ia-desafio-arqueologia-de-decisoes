# Fontes

Base: `683762f`, 163 commits.

## Rastros

| Arquivo | O que cobre | Limitações |
|---|---|---|
| `contexto/LEIA-ME.md` | o que foi exportado | avisa que o material é incompleto e impreciso |
| `contexto/atas/2019-04-02-kickoff-tecnico.md` | kickoff de 2019: stack e isolamento | comentários laterais não exportados |
| `contexto/atas/2022-05-20-reuniao-tenancy.md` | reunião de 2022 sobre multi-tenancy | export de Notion com comentários convertidos |
| `contexto/emails/2022-05-03-dpo-criptografia.md` | orientação da DPO e resposta de 2022 | anexos removidos |
| `contexto/slack/arquitetura.md` | canal #arquitetura, 2019 a 2025 | mensagens apagadas não aparecem; threads achatadas |
| `contexto/slack/geral.md` | canal #geral, 2022 em diante | recorte; histórico anterior não exportado |
| `docs/ARQUITETURA.md` | arquitetura em julho de 2019 | desatualizado: não descreve o HEAD |
| `docs/postmortems/2022-04-12-deploy-travado.md` | incidente do deploy de 2022 | escrito antes das decisões que motivou |

## Código

| Área | Origina no retrato |
|---|---|
| `app/Agenda` | HEAD-COMP |
| `app/Anexos` | HEAD-COMP, HEAD-INT |
| `app/Console` | HEAD-COMP, HEAD-CONT |
| `app/Criptografia` | HEAD-COMP |
| `app/Events` | HEAD-COMP |
| `app/Exceptions` | HEAD-INT (Sentry) |
| `app/Http` | HEAD-COMP, HEAD-IF |
| `app/Jobs` | HEAD-COMP |
| `app/Lembretes` | HEAD-COMP, HEAD-INT |
| `app/Listeners` | HEAD-COMP |
| `app/Models` | HEAD-DADOS |
| `app/Providers` | HEAD-COMP |
| `app/Rules` | fora: regra de validação local |
| `app/Tenancy` | HEAD-COMP |
| `.dockerignore` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `.editorconfig` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `.env.example` | HEAD-INT |
| `.gitattributes` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `.gitignore` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `README.md` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `artisan` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `bootstrap` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `composer.json` | tecnologias |
| `composer.lock` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `config` | HEAD-COMP, HEAD-INT |
| `contexto` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `database` | HEAD-DADOS |
| `docker` | HEAD-CONT |
| `docker-compose.yml` | HEAD-CONT |
| `docs` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `lang` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `phpunit.xml` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `pint.json` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `public` | HEAD-CONT (nginx) |
| `resources` | HEAD-COMP (views Blade) |
| `routes` | HEAD-IF |
| `storage` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
| `tests` | fora: fonte, apoio de desenvolvimento ou configuração de ferramenta |
