# Divergências e lacunas

### DIV-01: motivo da unificação do banco
- estado: relatado
- versoes: EV-016 x EV-023
- diferenca: a ata de 20/05/2022 diz que o motivo é o deploy e que a economia não foi motivo; a mensagem de 17/10/2023 no #geral diz que foi para economizar no RDS, e a resposta confirma só que a conta caiu.

### DIV-02: estilo da API
- estado: relatado
- versoes: EV-041 x EV-042
- diferenca: o documento de 2019 previa GraphQL; a conversa de 2021 decide REST e não menciona GraphQL.

### DIV-03: clínica no payload dos jobs
- estado: provado
- versoes: EV-017 x EV-020
- diferenca: a ata previa o tenant_id no payload; o commit 827b1b7 removeu a clínica do job, e o HEAD segue assim.

### LAC-01: Por que PostgreSQL, e quais alternativas houve?
- estado: lacuna
- falta: motivo e alternativas da escolha do banco
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-007

### LAC-02: Por que a produção saiu da VPS para a AWS?
- estado: lacuna
- falta: motivo, alternativas e quem decidiu
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-049

### LAC-03: Por que o canal de e-mail foi removido?
- estado: lacuna
- falta: motivo e alternativas da remoção
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-040

### LAC-04: Que outros provedores de SMS foram avaliados?
- estado: lacuna
- falta: alternativas ao Twilio
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-031

### LAC-05: Que alternativas à interface de canal foram consideradas?
- estado: lacuna
- falta: alternativas de desenho
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-032

### LAC-06: Foi avaliada outra forma de compartilhar anexos entre instâncias?
- estado: lacuna
- falta: alternativas ao S3
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-052

### LAC-07: Foi avaliada outra forma de manter a sessão entre instâncias?
- estado: lacuna
- falta: alternativas ao Redis para sessão
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-053

### LAC-08: Por que o GraphQL previsto em 2019 foi deixado de lado?
- estado: lacuna
- falta: motivo do abandono
- procurado: código, histórico até `683762f`, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`
- relacionados: EV-041
