# Conferência das ADRs

Conferidas em 2026-12-24 contra o código, o histórico até `683762f` e os rastros.

## Como foi feito

- As ADRs foram escritas a partir da leitura das fontes, no modelo do spec da F03.
- O plugin adrs-management entrou como rascunho e contraprova: `adr-analyzer` sobre o repositório e `adr-generator` só para os candidatos da unificação do banco, da AWS e do WhatsApp. As demais ADRs não passaram pelo gerador.
- `adr-link` não foi usado; as relações vieram das fontes.
- Verificação automática: todo hash e caminho entre crases existe, os links entre ADRs abrem, datas em ordem, status válidos.
- Leitura humana: **pendente**. O usuário aprovou a lista de candidatos depois das ADRs escritas, e não revisou os textos.

## Por ADR

### ADR-001
- arquivo: [ADR-001-monolito-laravel-com-telas-em-blade.md](../ADR-001-monolito-laravel-com-telas-em-blade.md)
- marcações Needs Input: 1
- rejeições e correções: nenhuma

### ADR-002
- arquivo: [ADR-002-postgresql-como-banco-de-dados.md](../ADR-002-postgresql-como-banco-de-dados.md)
- marcações Needs Input: 3
- rejeições e correções: nenhuma

### ADR-003
- arquivo: [ADR-003-isolamento-de-clinicas-por-schema.md](../ADR-003-isolamento-de-clinicas-por-schema.md)
- marcações Needs Input: 0
- rejeições e correções: nenhuma

### ADR-004
- arquivo: [ADR-004-fila-redis-com-worker-dedicado.md](../ADR-004-fila-redis-com-worker-dedicado.md)
- marcações Needs Input: 0
- rejeições e correções: nenhuma

### ADR-005
- arquivo: [ADR-005-canais-de-lembrete-atras-de-uma-interface.md](../ADR-005-canais-de-lembrete-atras-de-uma-interface.md)
- marcações Needs Input: 1
- rejeições e correções: afirmação sem fonte em ADR-005, seção Opções consideradas: a alternativa estava como Needs Input, mas a conversa de 10/03/2020 a rejeita; corrigido

### ADR-006
- arquivo: [ADR-006-sms-via-twilio-como-canal-de-lembrete.md](../ADR-006-sms-via-twilio-como-canal-de-lembrete.md)
- marcações Needs Input: 1
- rejeições e correções: nenhuma

### ADR-007
- arquivo: [ADR-007-api-rest-versionada-na-url.md](../ADR-007-api-rest-versionada-na-url.md)
- marcações Needs Input: 1
- rejeições e correções: nenhuma

### ADR-008
- arquivo: [ADR-008-tokens-opacos-do-sanctum-para-o-app.md](../ADR-008-tokens-opacos-do-sanctum-para-o-app.md)
- marcações Needs Input: 0
- rejeições e correções: nenhuma

### ADR-009
- arquivo: [ADR-009-migracao-da-vps-para-a-aws.md](../ADR-009-migracao-da-vps-para-a-aws.md)
- marcações Needs Input: 3
- rejeições e correções: afirmação sem fonte em ADR-009, seção Opções consideradas: "Permanecer na VPS"; substituída por Needs Input; afirmação sem fonte em ADR-009, seção Evidências: confiança no balanceador no HEAD; corrigida (ERR-05)

### ADR-010
- arquivo: [ADR-010-anexos-no-s3-com-url-pre-assinada.md](../ADR-010-anexos-no-s3-com-url-pre-assinada.md)
- marcações Needs Input: 1
- rejeições e correções: nenhuma

### ADR-011
- arquivo: [ADR-011-sessoes-no-redis.md](../ADR-011-sessoes-no-redis.md)
- marcações Needs Input: 2
- rejeições e correções: nenhuma

### ADR-012
- arquivo: [ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md](../ADR-012-criptografia-por-campo-de-cpf-e-notas-clinicas.md)
- marcações Needs Input: 0
- rejeições e correções: nenhuma

### ADR-013
- arquivo: [ADR-013-schema-unico-com-coluna-tenant-id.md](../ADR-013-schema-unico-com-coluna-tenant-id.md)
- marcações Needs Input: 0
- rejeições e correções: afirmação sem fonte em ADR-013, seção Decisão: jobs carregando a clínica; o código mostra o contrário (ERR-03)

### ADR-014
- arquivo: [ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md](../ADR-014-whatsapp-como-canal-principal-com-sms-de-fallback.md)
- marcações Needs Input: 0
- rejeições e correções: incluída nas consequências a falta de confirmação de entrega, apontada pelo rascunho do adr-generator e conferida no código

### ADR-015
- arquivo: [ADR-015-whatsapp-pela-cloud-api-da-meta-sem-bsp.md](../ADR-015-whatsapp-pela-cloud-api-da-meta-sem-bsp.md)
- marcações Needs Input: 1
- rejeições e correções: afirmação sem fonte em ADR-015, seção Contexto: "parte do time"; a fonte mostra um integrante

### ADR-016
- arquivo: [ADR-016-remocao-do-canal-de-e-mail.md](../ADR-016-remocao-do-canal-de-e-mail.md)
- marcações Needs Input: 3
- rejeições e correções: nenhuma
