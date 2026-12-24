# ADR-001: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:**
  - relates to [ADR-007: API REST versionada na URL para o app do paciente](./ADR-007-api-rest-versionada-na-url.md)

## Contexto

O MVP para três clínicas parceiras tinha prazo de três meses, tratado como inegociável. O time era de duas pessoas desenvolvendo. O repositório foi iniciado com Laravel na véspera do kickoff.

## Opções consideradas

- Monólito em PHP com Laravel, telas em Blade, sem front-end separado (adotada).
- Back-end em Node com SPA em React. Descartada no kickoff porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado.

## Decisão

Construir um monólito em PHP com Laravel, com telas renderizadas no servidor em Blade. Os motivos registrados são o domínio do time em PHP e Laravel, a falta de tempo para aprender stack nova ou manter dois projetos, e o fato de as telas do MVP serem formulários e listagens.

## Consequências

### Positivas

- O front-end do esqueleto e o seu build foram removidos logo no início.
- Quando o app do paciente exigiu uma API, ela foi colocada no mesmo monólito.

### Negativas

- Needs Input: que limitações do monólito ou do Blade o time aceitou. No kickoff só há o comentário de que o assunto poderia ser revisto se houvesse app ou front mais rico.

## Evidências

### Commits

- `c5c258b` (2019-04-01): cria o projeto Laravel
- `92b00f0` (2019-04-01): remove o front-end do esqueleto, mantendo Blade puro

### Arquivos

- `composer.json`: dependência do Laravel
- `routes/web.php`: painel servido pela própria aplicação

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): decisão, motivos e alternativa descartada
- `contexto/slack/arquitetura.md` (2021-02-17): a API mora no mesmo monólito
