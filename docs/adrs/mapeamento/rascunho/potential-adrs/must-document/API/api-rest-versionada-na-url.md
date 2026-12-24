> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: API REST versionada na URL (/api/v1) no mesmo monólito para o app do paciente

**ID**: C06  
**Módulo**: API  
**Categoria**: Arquitetura  
**Prioridade**: Deve documentar (pontuação: 145)  
**Data da decisão (proposta)**: 2021-02-17 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Para o app do paciente, o time criou uma API REST em routes/api.php com a versão na URL. O motivo registrado: app de loja não permite atualização forçada, então o contrato não pode quebrar; mudança grande vira /api/v2 com a v1 viva. Em 2023 o app 3.0 ainda usava a v1.

## Por que pode merecer uma ADR

- **Impacto**: Cria a segunda interface pública do sistema, com compatibilidade retroativa obrigatória.
- **Trade-offs**: Manter versões antigas em troca de não quebrar apps instalados.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| c1f87bc | 2021-03-09 | Beatriz Nogueira | feat(api): horários livres do profissional |
| 5d1b376 | 2021-03-11 | Beatriz Nogueira | feat(api): agendamentos do paciente |
| b267361 | 2021-03-17 | Beatriz Nogueira | feat(api): cancelamento pelo app |
| 4f09b9c | 2021-03-23 | Beatriz Nogueira | test(api): endpoints da v1 |
| 09c6423 | 2024-01-16 | Beatriz Nogueira | feat(api): reagendamento pelo app |

### Rastros

- contexto/slack/arquitetura.md (2021-02-17, 2023-08-01)
- docs/ARQUITETURA.md (plano de GraphQL)

### Arquivos no HEAD

- [`routes/api.php`](../../../../../../../routes/api.php) (linhas 8-17): rotas versionadas
- [`app/Http/Resources/AgendamentoResource.php`](../../../../../../../app/Http/Resources/AgendamentoResource.php) (linhas 12-19): contrato de saída

`routes/api.php:8`

```php
Route::prefix('v1')->group(function () {
    Route::post('/auth/token', [AuthController::class, 'store']);

    Route::middleware(['auth:sanctum', 'tenant'])->group(function () {
        Route::get('/horarios', [HorarioController::class, 'index']);
        Route::get('/agendamentos', [AgendamentoController::class, 'index']);
        Route::post('/agendamentos', [AgendamentoController::class, 'store']);
        Route::delete('/agendamentos/{id}', [AgendamentoController::class, 'destroy'])->whereNumber('id');
    });
});
```

`app/Http/Resources/AgendamentoResource.php:12`

```php
        return [
            'id' => $this->id,
            'inicio' => $this->inicio->format('Y-m-d H:i'),
            'fim' => $this->fim->format('Y-m-d H:i'),
            'status' => $this->status,
            'link_teleconsulta' => $this->link_teleconsulta,
            'convenio' => $this->convenio,
            'profissional' => [
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2023-07-13 (9e96e89, "fix: tipos de retorno depois do upgrade")
- Commits que os tocaram: 13

## Alternativas registradas nas fontes

- Versão no cabeçalho: descartada porque a URL é mais fácil de ver no log e rotear.
- GraphQL: previsto em docs/ARQUITETURA.md (2019). Não é citado na discussão de 2021.

## Needs Input

- Por que o GraphQL previsto em 2019 não foi adotado.

## Relações propostas

- C07 (relates to)
- C01 (relates to)

## Notas

O reagendamento (09c6423) entrou como parâmetro reagendar_de do POST, sem criar rota nova.
