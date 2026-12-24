> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Anexos em S3 com download por URL pré-assinada

**ID**: C09  
**Módulo**: ANEXOS  
**Categoria**: Arquitetura / Segurança  
**Prioridade**: Deve documentar (pontuação: 110)  
**Data da decisão (proposta)**: 2021-08-10 (Slack #arquitetura)  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Com duas instâncias atrás do balanceador, um anexo gravado no disco local de uma dava 404 na outra. Os arquivos foram para o S3, com URL temporária e sem acesso público; os existentes foram copiados por comando depois removido (d7a7363).

## Por que pode merecer uma ADR

- **Impacto**: Exames (dado de saúde) passam a viver num serviço externo; a aplicação perde estado em disco.
- **Trade-offs**: O download sai do controle direto da aplicação: quem tiver a URL acessa durante a validade.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 72295a3 | 2021-08-10 | Thiago Fonseca | feat: disco s3 e serviço s3 local no compose |
| 1eec607 | 2021-08-11 | Juliana Prado | feat: anexos no s3 com url temporária |
| 220dd2e | 2021-08-12 | Thiago Fonseca | chore: comando para migrar anexos locais para o s3 |
| 6ac7756 | 2021-08-24 | Juliana Prado | fix: content-type dos anexos |
| d83fcc2 | 2022-09-15 | Thiago Fonseca | fix: ajustes para o flysystem 3 |
| d7a7363 | 2022-08-09 | Thiago Fonseca | chore: remove comandos de migração já executados |
| 23ac85a | 2025-07-08 | Thiago Fonseca | chore(infra): bucket criado na subida do s3 local |

### Rastros

- contexto/slack/arquitetura.md (2021-08-10 a 2021-08-19)
- docs/ARQUITETURA.md (Anexos em disco local, desatualizado)

### Arquivos no HEAD

- [`app/Anexos/ArmazenamentoAnexos.php`](../../../../../../../app/Anexos/ArmazenamentoAnexos.php) (linhas 12-47): disco s3 e validade de 10 minutos

`app/Anexos/ArmazenamentoAnexos.php:12`

```php
class ArmazenamentoAnexos
{
    public const DISCO = 's3';

    public const VALIDADE_MINUTOS = 10;

    public function guardar(Agendamento $agendamento, UploadedFile $arquivo): Anexo
    {
        $caminho = sprintf(
            'tenants/%d/agendamentos/%d/%s.%s',
            $agendamento->tenant_id,
            $agendamento->id,
            Str::uuid(),
            $arquivo->getClientOriginalExtension() ?: 'bin'
        );

        Storage::disk(self::DISCO)->put($caminho, $arquivo->get(), [
            'ContentType' => $arquivo->getMimeType(),
        ]);

        return $agendamento->anexos()->create([
            'tenant_id' => $agendamento->tenant_id,
            'caminho' => $caminho,
            'nome_original' => $arquivo->getClientOriginalName(),
            'tipo' => $arquivo->getMimeType(),
            'tamanho' => $arquivo->getSize(),
        ]);
    }

    public function urlTemporaria(Anexo $anexo): string
    {
        return $this->discoParaUrls()->temporaryUrl(
            $anexo->caminho,
            now()->addMinutes(self::VALIDADE_MINUTOS)
        );
    }
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2021-08-11 (1eec607)
- Última alteração: 2023-01-10 (97ab0bf, "style: aplica o pint em todo o código")
- Commits que os tocaram: 5

## Alternativas registradas nas fontes

- **Needs Input**: nenhuma fonte registra alternativas.

## Needs Input

- Alternativas ao S3 (disco compartilhado, afinidade de sessão) não aparecem nas fontes.
- Validade de 10 minutos: o Slack diz apenas "poucos minutos".

## Relações propostas

- C08 (depends on)
- C10 (relates to)

## Notas

Trocar o MinIO pelo S3Mock no desenvolvimento (23ac85a) não muda a decisão.
