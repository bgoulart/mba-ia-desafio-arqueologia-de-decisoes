> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Schema único com coluna tenant_id e escopo global na aplicação

**ID**: C12  
**Módulo**: TENANCY  
**Categoria**: Arquitetura  
**Prioridade**: Deve documentar (pontuação: 150)  
**Data da decisão (proposta)**: 2022-05-20 (ata de multi-tenancy)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Depois do deploy de 2022-04-12, o time substituiu o schema por clínica (C03) por um schema único com tenant_id, trait BelongsToTenant e middleware. A migração rodou em uma janela de sábado concluída em 2022-06-27.

## Por que pode merecer uma ADR

- **Impacto**: É a regra de isolamento de todo o acesso a dados.
- **Trade-offs**: Migration única e sem estado misto, em troca de isolamento lógico: consulta fora do escopo pode vazar dados.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 396964c | 2022-06-07 | Rafael Lima | feat: escopo global de tenant nos models |
| e75b0d0 | 2022-06-08 | Rafael Lima | feat: middleware IdentificarTenant |
| 08fab1a | 2022-06-09 | Marcos Teixeira | feat: tabelas da clínica no schema public com tenant_id |
| f60eb60 | 2022-06-14 | Rafael Lima | chore: comando para copiar os dados dos schemas |
| f61f605 | 2022-06-21 | Marcos Teixeira | test: isolamento entre clínicas |
| 827b1b7 | 2022-06-28 | Rafael Lima | refactor: remove schema por clínica |

### Rastros

- contexto/atas/2022-05-20-reuniao-tenancy.md
- docs/postmortems/2022-04-12-deploy-travado.md
- contexto/emails/2022-05-03-dpo-criptografia.md
- contexto/slack/geral.md (2023-10-17)
- contexto/slack/arquitetura.md (2022-06-27)

### Arquivos no HEAD

- [`app/Tenancy/TenantScope.php`](../../../../../../../app/Tenancy/TenantScope.php) (linhas 11-18): escopo global (só age com tenant ativo)
- [`app/Tenancy/BelongsToTenant.php`](../../../../../../../app/Tenancy/BelongsToTenant.php) (linhas 9-26): preenchimento do tenant_id
- [`app/Http/Middleware/IdentificarTenant.php`](../../../../../../../app/Http/Middleware/IdentificarTenant.php) (linhas 15-28): tenant a partir do usuário autenticado

`app/Tenancy/TenantScope.php:11`

```php
    public function apply(Builder $builder, Model $model): void
    {
        $contexto = app(TenantContext::class);

        if ($contexto->ativo()) {
            $builder->where($model->qualifyColumn('tenant_id'), $contexto->id());
        }
    }
```

`app/Tenancy/BelongsToTenant.php:9`

```php
trait BelongsToTenant
{
    public static function bootBelongsToTenant(): void
    {
        static::addGlobalScope(new TenantScope);

        static::creating(function (Model $model) {
            $contexto = app(TenantContext::class);

            if (! $model->tenant_id && $contexto->ativo()) {
                $model->tenant_id = $contexto->id();
            }
        });
    }

    public function tenant(): BelongsTo
    {
        return $this->belongsTo(Tenant::class);
```

`app/Http/Middleware/IdentificarTenant.php:15`

```php
    public function handle(Request $request, Closure $next): Response
    {
        $usuario = $request->user();

        abort_if(! $usuario, 401);

        $tenant = Tenant::find($usuario->tenant_id);

        abort_if(! $tenant, 403);

        $this->contexto->definir($tenant);

        return $next($request);
    }
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2022-06-07 (396964c)
- Última alteração: 2023-01-10 (97ab0bf, "style: aplica o pint em todo o código")
- Commits que os tocaram: 3

## Alternativas registradas nas fontes

- (a) Schema por clínica com migrations em paralelo: descartada, o tempo continua crescendo e há estado misto.
- (b) Um banco por clínica: descartada, piora migração, custo e conexões.
- (c) Row Level Security: descartada pelo risco com conexões reaproveitadas e falta de domínio do time.

## Divergência entre fontes

Motivo da mudança. A ata de 2022-05-20 diz que o motivo é o deploy e que a economia de RDS "não foi motivo da escolha". Em contexto/slack/geral.md (2023-10-17), Helena afirma que a unificação foi para economizar no RDS e Thiago responde que sim. Adotar a ata e o postmortem: são contemporâneos da decisão, enquanto o Slack é memória de 17 meses depois.

## Needs Input

- Nada pendente sobre motivo e alternativas.

## Relações propostas

- C03 (supersedes)
- C11 (depends on)
- C13 (relates to)

## Notas

Diferença entre plano e código: a ata previa jobs carregando tenant_id no payload; o job atual recebe só o id do agendamento, não define o TenantContext e o escopo global fica inativo no worker e nos comandos, que filtram tenant_id manualmente ou buscam por id. Levar aos riscos do HLD. O comando tenants:criar foi removido em 827b1b7 e não há substituto no HEAD.
