> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Monólito Laravel com telas renderizadas no servidor (Blade)

**ID**: C01  
**Módulo**: BASE  
**Categoria**: Arquitetura / Tecnologia  
**Prioridade**: Deve documentar (pontuação: 145)  
**Data da decisão (proposta)**: 2019-04-02 (ata de kickoff)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

A Horalis nasceu como um único projeto PHP/Laravel, com telas Blade e sem front-end separado. A ata registra os motivos: o time (Rafael e Juliana) dominava PHP e Laravel, o prazo de três meses não comportava stack nova nem dois projetos, e as telas eram formulários e listagens. O commit c5c258b criou o projeto em Laravel 5.8 e o 92b00f0 removeu o front-end do skeleton no mesmo dia (2019-04-01, um dia antes da ata).

## Por que pode merecer uma ADR

- **Impacto**: Define a forma de construção de todo o sistema: painel, API, jobs e comandos vivem no mesmo código e na mesma imagem.
- **Trade-offs**: Simplicidade e prazo em troca de interface pouco dinâmica; o app do paciente exigiu depois uma API dentro do mesmo monólito.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| c5c258b | 2019-04-01 | Rafael Lima | projeto inicial (laravel 5.8) |
| 92b00f0 | 2019-04-01 | Rafael Lima | remove frontend do skeleton, vamos de blade puro |
| 40d1dc9 | 2023-07-11 | Rafael Lima | chore: upgrade para laravel 10 e php 8.2 |

### Rastros

- contexto/atas/2019-04-02-kickoff-tecnico.md (seção 2)
- docs/ARQUITETURA.md (Visão geral e Próximos passos)

### Arquivos no HEAD

- [`composer.json`](../../../../../../../composer.json) (linhas 9-10): framework principal (hoje ^10.10)
- [`routes/web.php`](../../../../../../../routes/web.php) (linhas 21-26): painel servido pelo próprio monólito em Blade

`composer.json:9`

```json
        "laravel/framework": "^10.10",
        "laravel/sanctum": "^3.3",
```

`routes/web.php:21`

```php
Route::middleware(['auth', 'tenant'])->group(function () {
    Route::redirect('/', '/agenda');

    Route::get('/agenda', [AgendaController::class, 'index'])->name('agenda');

    Route::get('/agendamentos/novo', [AgendamentoController::class, 'create'])->name('agendamentos.create');
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2024-09-24 (4e03756, "chore(deps): sentry-laravel 4")
- Commits que os tocaram: 34

## Alternativas registradas nas fontes

- Back-end Node com SPA React: descartada na ata porque ninguém tinha experiência real e o prazo não comportava.
- GraphQL para o app e agenda como microsserviço: aparecem como próximos passos em docs/ARQUITETURA.md (2019), nunca implementados. O abandono não tem explicação nas fontes.

## Needs Input

- Por que a ideia de separar a agenda em microsserviço em 2020 foi abandonada.

## Relações propostas

- C06 (relates to): a API REST foi colocada no mesmo monólito.

## Notas

O Eloquent (ORM) veio junto com o framework. Nenhuma fonte registra uma escolha separada de ORM, por isso foi consolidado aqui e não virou candidato próprio. Upgrades de versão (5f57d55, 2069974, 9cae2ef, 40d1dc9) não são decisões novas.
