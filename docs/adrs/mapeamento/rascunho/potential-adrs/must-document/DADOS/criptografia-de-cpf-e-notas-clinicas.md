> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Criptografia em nível de campo de CPF e notas clínicas, com hash HMAC para busca

**ID**: C11  
**Módulo**: DADOS  
**Categoria**: Segurança  
**Prioridade**: Deve documentar (pontuação: 125)  
**Data da decisão (proposta)**: 2022-05-03 (e-mail da DPO)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

A DPO orientou que, se os dados das clínicas fossem unificados, CPF e notas clínicas fossem gravados criptografados pela aplicação, com hash com chave para a busca por CPF, antes da unificação. Rafael aceitou em 2022-05-04; o código entrou entre 2022-05-10 e 2022-05-17.

## Por que pode merecer uma ADR

- **Impacto**: Afeta modelos, busca e gestão de chaves (APP_KEY e CPF_HASH_KEY).
- **Trade-offs**: Não há busca parcial nem ordenação por CPF; perda das chaves inutiliza os dados.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 1be1d22 | 2022-05-10 | Rafael Lima | feat: criptografia de cpf e notas clínicas |
| 98ff77d | 2022-05-12 | Juliana Prado | feat: busca de paciente por cpf com hash |
| 1896d92 | 2022-05-17 | Rafael Lima | chore: comando para criptografar dados existentes |
| 0b019de | 2022-05-24 | Marcos Teixeira | test: criptografia de campos e busca por cpf |

### Rastros

- contexto/emails/2022-05-03-dpo-criptografia.md
- contexto/atas/2022-05-20-reuniao-tenancy.md (Condição para a migração)

### Arquivos no HEAD

- [`app/Models/Paciente.php`](../../../../../../../app/Models/Paciente.php) (linhas 35-54): cast encrypted e cálculo do cpf_hash
- [`app/Models/Agendamento.php`](../../../../../../../app/Models/Agendamento.php) (linhas 52-52): notas clínicas criptografadas
- [`app/Criptografia/HashCpf.php`](../../../../../../../app/Criptografia/HashCpf.php) (linhas 7-16): HMAC-SHA256 com chave própria

`app/Models/Paciente.php:35`

```php
    protected $casts = [
        'cpf' => 'encrypted',
        'data_nascimento' => 'date',
        'senha' => 'hashed',
        'aceita_whatsapp' => 'boolean',
    ];

    protected static function booted(): void
    {
        static::saving(function (Paciente $paciente) {
            if ($paciente->isDirty('cpf')) {
                $paciente->cpf_hash = HashCpf::gerar($paciente->cpf);
            }
        });
    }

    public function agendamentos(): HasMany
    {
        return $this->hasMany(Agendamento::class);
    }
```

`app/Models/Agendamento.php:52`

```php
        'notas_clinicas' => 'encrypted',
```

`app/Criptografia/HashCpf.php:7`

```php
    public static function gerar(?string $cpf): ?string
    {
        $digitos = preg_replace('/\D/', '', (string) $cpf);

        if ($digitos === '') {
            return null;
        }

        return hash_hmac('sha256', $digitos, (string) config('app.cpf_hash_key'));
    }
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-16 (f29ed12)
- Última alteração: 2025-04-15 (c068e49, "fix: lembrete para agendamento confirmado")
- Commits que os tocaram: 19

## Alternativas registradas nas fontes

- Só criptografia em repouso do banco gerenciado: descartada pela DPO por não proteger contra consultas e acesso pela aplicação.

## Needs Input

- Confirmação de que o comando de conversão rodou em todos os schemas antes da unificação (ação em aberto na ata).
- Gestão e rotação das chaves.
- Se RIPD e restrição de acesso ao banco, também recomendados, foram feitos.

## Relações propostas

- C12 (relates to): C12 depende desta decisão (depends on declarado em C12).

## Notas

O comando app/Console/Commands/CriptografarDadosPacientes.php continua no HEAD.
