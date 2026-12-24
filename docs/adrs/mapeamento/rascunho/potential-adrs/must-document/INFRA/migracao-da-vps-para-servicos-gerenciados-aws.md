> **Rascunho não verificado.** Saída bruta do plugin adrs-management, mantida só como registro; pode conter erros (ver `erros-da-ia.md`).

# ADR potencial: Hospedagem na AWS com serviços gerenciados no lugar da VPS única

**ID**: C08  
**Módulo**: INFRA  
**Categoria**: Arquitetura / Infraestrutura  
**Prioridade**: Deve documentar (pontuação: 125)  
**Data da decisão (proposta)**: 2021-06-07 (Slack #arquitetura (registro de que terminou na sexta anterior))  
**Data da identificação**: 2026-12-24

---

## O que foi identificado

Produção saiu da VPS única para RDS, ElastiCache, aplicação e worker na AWS, com balanceador. No repositório aparecem a configuração para rodar atrás de balanceador (69b2887) e a remoção dos scripts da VPS (cad4e26). O postmortem descreve duas instâncias, RDS, ElastiCache e pipeline de deploy.

## Por que pode merecer uma ADR

- **Impacto**: Muda topologia, deploy e operação; habilita S3 e escala horizontal.
- **Trade-offs**: Não registrado.
- **3 Es**: estrutural, evidente e estável segundo os fatos acima.

## Evidências

### Commits

| Hash | Data | Autor | Assunto |
|---|---|---|---|
| 69b2887 | 2021-05-11 | Rafael Lima | chore: configuração para rodar atrás do load balancer |
| cad4e26 | 2021-06-08 | Thiago Fonseca | chore: remove script de deploy da vps |
| d93c79b | 2021-06-15 | Thiago Fonseca | feat(infra): scheduler em contêiner próprio |

### Rastros

- contexto/slack/arquitetura.md (2021-06-07)
- contexto/atas/2019-04-02-kickoff-tecnico.md (VPS)
- docs/ARQUITETURA.md (Infraestrutura)
- docs/postmortems/2022-04-12-deploy-travado.md (Contexto da infraestrutura)

### Arquivos no HEAD

- [`app/Http/Middleware/TrustProxies.php`](../../../../../../../app/Http/Middleware/TrustProxies.php) (linhas 15-15): confiança no balanceador
- [`.env.example`](../../../../../../../.env.example) (linhas 7-7): log em stderr

`app/Http/Middleware/TrustProxies.php:15`

```php
    protected $proxies;
```

`.env.example:7`

```
LOG_CHANNEL=stderr
```

### Histórico dos arquivos-chave (até 683762f)

- Primeira alteração: 2019-04-01 (c5c258b)
- Última alteração: 2025-07-08 (23ac85a, "chore(infra): bucket criado na subida do s3 local")
- Commits que os tocaram: 23

## Alternativas registradas nas fontes

- **Needs Input**: nenhuma fonte registra alternativas.

## Needs Input

- Motivo da migração e alternativas (outros provedores, manter VPS).
- Onde está definida a infraestrutura e a pipeline de deploy: não há IaC nem pipeline no repositório.

## Relações propostas

- C09 (relates to)
- C10 (relates to)
- C04 (relates to)

## Notas

A topologia atual de produção não pode ser conferida no código; o docker-compose.yml é só o ambiente de desenvolvimento.
