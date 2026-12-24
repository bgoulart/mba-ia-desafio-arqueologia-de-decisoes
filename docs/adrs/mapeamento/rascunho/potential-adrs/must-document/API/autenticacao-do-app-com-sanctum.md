> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Autenticação do app com tokens opacos do Laravel Sanctum, um por dispositivo

**ID**: C07  
**Módulo**: API  
**Categoria**: Segurança  
**Prioridade**: Deve documentar (pontuação: 115)  
**Data da decisão (proposta)**: 2021-02-17 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

O app autentica o paciente por e-mail, senha e slug da clínica e recebe um token opaco guardado no banco. Sanctum foi preferido a JWT porque revogar é apagar a linha e é pacote oficial do Laravel.

## Por que pode merecer uma ADR

- **Impacto**: Define como todo cliente da API se autentica.
- **Trade-offs**: Consulta ao banco por requisição em troca de revogação simples.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 4381c6b | 2021-03-02 | Beatriz Nogueira | feat(api): instala sanctum |
| e75f608 | 2021-03-04 | Beatriz Nogueira | feat(api): login do paciente por token |
| 9356b12 | 2022-07-12 | Beatriz Nogueira | fix(api): tenant identificado pelo dono do token |

### Rastros

- contexto/slack/arquitetura.md (2021-02-17 e 2021-02-18)

### Arquivos no HEAD

- [`app/Http/Controllers/Api/V1/AuthController.php`](../../../../../../../app/Http/Controllers/Api/V1/AuthController.php) (linhas 24-43): emissão do token
- [`routes/api.php`](../../../../../../../routes/api.php) (linhas 11-11): proteção das rotas

`app/Http/Controllers/Api/V1/AuthController.php:24`

```php
        $tenant = Tenant::where('slug', $dados['clinica'])->first();

        if ($tenant) {
            $contexto->definir($tenant);
        }

        $paciente = $tenant ? Paciente::where('email', $dados['email'])->first() : null;

        if (! $paciente || ! $paciente->senha || ! Hash::check($dados['senha'], $paciente->senha)) {
            return response()->json(['message' => 'Credenciais inválidas.'], 422);
        }

        $token = $paciente->createToken($dados['dispositivo'] ?? 'app');

        return response()->json([
            'token' => $token->plainTextToken,
            'tipo' => 'Bearer',
            'paciente' => [
                'id' => $paciente->id,
                'nome' => $paciente->nome,
```

`routes/api.php:11`

```php
    Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2023-07-11 (40d1dc9, "chore: upgrade para laravel 10 e php 8.2")
- Commits que os tocaram: 10

## Alternativas registradas nas fontes

- JWT com tymon/jwt-auth, com blacklist ou refresh: descartada por dificultar revogação (equivaleria a reinventar sessão) e ser dependência de terceiro.

## Needs Input

- Política de expiração e revogação de tokens: config/sanctum.php tem expiration null e não há rota de logout na API.

## Relações propostas

- C06 (relates to)
- C13 (amended by): a identificação da clínica deixa de vir do cabeçalho.

## Notas

O login do painel (sessão, 4cef92a) é o padrão do framework e não gerou candidato próprio.
