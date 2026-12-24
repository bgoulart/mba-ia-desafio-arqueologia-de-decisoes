> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Na API, a clínica é identificada pelo dono do token e não por cabeçalho do cliente

**ID**: C13  
**Módulo**: TENANCY  
**Categoria**: Segurança  
**Prioridade**: Considerar (pontuação: 95)  
**Data da decisão (proposta)**: 2022-07-12 (commit)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

No modelo de schemas, o app enviava X-Clinica porque o token ficava no schema da clínica. 827b1b7 manteve o cabeçalho num middleware novo (IdentificarTenantPorCabecalho) e 9356b12 o removeu duas semanas depois: a clínica passa a vir do paciente dono do token. O mesmo commit adiciona teste de isolamento entre clínicas na API.

## Por que pode merecer uma ADR

- **Impacto**: O cliente deixa de poder escolher a clínica em requisições autenticadas.
- **Trade-offs**: O login ainda recebe o slug da clínica no corpo.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 827b1b7 | 2022-06-28 | Rafael Lima | refactor: remove schema por clínica |
| 9356b12 | 2022-07-12 | Beatriz Nogueira | fix(api): tenant identificado pelo dono do token |
| e5cb391 | 2024-09-10 | Camila Rocha | test: middleware de tenant |

### Rastros

- contexto/slack/arquitetura.md (2021-02-18, cabeçalho X-Clinica)
- contexto/atas/2022-05-20-reuniao-tenancy.md (middleware identifica pelo usuário ou token)

### Arquivos no HEAD

- [`routes/api.php`](../../../../../../../routes/api.php) (linhas 11-11): autenticação antes do middleware tenant
- [`app/Http/Middleware/IdentificarTenant.php`](../../../../../../../app/Http/Middleware/IdentificarTenant.php) (linhas 21-23): clínica vem de tenant_id do usuário

`routes/api.php:11`

```php
    Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
```

`app/Http/Middleware/IdentificarTenant.php:21`

```php
        $tenant = Tenant::find($usuario->tenant_id);

        abort_if(! $tenant, 403);
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2023-07-11 (40d1dc9, "chore: upgrade para laravel 10 e php 8.2")
- Commits que os tocaram: 11

## Alternativas registradas nas fontes

- Manter o cabeçalho X-Clinica (estado anterior).

## Needs Input

- Se houve incidente ou revisão que motivou 9356b12 (só há a mensagem do commit).

## Relações propostas

- C07 (amends)
- C12 (relates to)

## Notas

A ata já previa identificar pelo token. O avaliador pode tratá-lo como parte de C12; é o candidato mais provável a ser consolidado.
