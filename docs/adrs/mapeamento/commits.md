# Cobertura do histórico

163 commits até `683762f`.

| hash | data | assunto | tema |
|---|---|---|---|
| `c5c258b` | 2019-04-01 | projeto inicial (laravel 5.8) | Forma da aplicação |
| `92b00f0` | 2019-04-01 | remove frontend do skeleton, vamos de blade puro | Forma da aplicação |
| `9657955` | 2019-04-03 | config pt-br e timezone de sp | sem tema |
| `5a498bb` | 2019-04-04 | layout base do painel | sem tema |
| `4cef92a` | 2019-04-08 | login do painel | sem tema |
| `8859caf` | 2019-04-10 | cadastro de profissionais e servicos | sem tema |
| `97b8ad5` | 2019-04-12 | disponibilidade dos profissinais | sem tema |
| `f29ed12` | 2019-04-16 | pacientes: cadastro e listagem | sem tema |
| `fb963ec` | 2019-04-18 | agenda do dia (wip) | sem tema |
| `0c9512e` | 2019-04-23 | agenda do dia funcionando + criar agendamento | sem tema |
| `d747518` | 2019-04-25 | php-cs-fixer no projeto | sem tema |
| `a465cf8` | 2019-04-30 | mudar status do agendamento | sem tema |
| `3b304c1` | 2019-05-06 | wip tenancy | Isolamento entre clínicas |
| `7a4da6a` | 2019-05-08 | schema por clinica: migrations da clinica separadas e search_path no middleware | Isolamento entre clínicas |
| `797ec44` | 2019-05-10 | comando tenants:migrate | Isolamento entre clínicas |
| `a9fcba1` | 2019-05-14 | ajustes na agenda pra funcionar com o schema da clinica | sem tema |
| `47031f4` | 2019-05-17 | comando pra criar clinica nova (tenants:criar) | sem tema |
| `04b0814` | 2019-05-22 | testes basicos da agenda | sem tema |
| `594b7f2` | 2019-05-28 | bloqueios de agenda (ferias, folga) | sem tema |
| `2187466` | 2019-06-04 | lembrete de consulta por email | Fila de lembretes |
| `33e9bfb` | 2019-06-07 | upload de anexos no agendamento | sem tema |
| `bb17563` | 2019-06-11 | corrige validacao do horario de fim | sem tema |
| `fd9a487` | 2019-06-14 | documentação da arquitetura | sem tema |
| `e97c959` | 2019-06-19 | seed pra desenvolvimento | sem tema |
| `48fa4b5` | 2019-06-25 | script de deploy na vps | Infraestrutura |
| `d35a471` | 2019-06-28 | ajustes de layout na agenda | sem tema |
| `dd800dc` | 2019-07-03 | atualiza doc de arquitetura | API do app do paciente |
| `4115d91` | 2019-07-05 | nao mandar lembrete pra agendamento cancelado | sem tema |
| `d8f40fb` | 2019-07-15 | ficha do paciente com historico de consultas | sem tema |
| `ec48c0a` | 2019-07-24 | readme com setup local | sem tema |
| `9f1bc34` | 2019-08-06 | filtro por profissional na agenda | sem tema |
| `abd9fdd` | 2019-08-20 | log diario | sem tema |
| `2bc64ae` | 2019-09-10 | sentry | sem tema |
| `136dc02` | 2019-09-18 | testes do comando de lembrete | sem tema |
| `21df2bb` | 2019-10-02 | confirmacao antes de cancelar | sem tema |
| `20ed8e7` | 2019-10-16 | feriados bloqueiam a agenda | sem tema |
| `6d40f5d` | 2019-11-05 | tenants:migrate mostra progresso | sem tema |
| `a0379fe` | 2019-11-20 | corigindo paginacao de pacientes | sem tema |
| `5f57d55` | 2019-12-10 | upgrade pro laravel 6 + php 7.4 | sem tema |
| `607f9c8` | 2019-12-12 | ajustes depois do upgrade (helpers de string) | sem tema |
| `9a30a65` | 2020-01-15 | feriados de 2020 | sem tema |
| `3d4d4ac` | 2020-02-04 | atualiza readme do setup | sem tema |
| `e4cf1d5` | 2020-02-12 | redis e worker no docker-compose | Fila de lembretes |
| `2fb26b9` | 2020-02-13 | job de envio do lembrete | Fila de lembretes |
| `d79772d` | 2020-02-17 | lembretes:enviar vira lembretes:enfileirar | Fila de lembretes |
| `6252025` | 2020-02-19 | tabela de failed jobs | sem tema |
| `8142e75` | 2020-02-27 | evita lembrete duplicado na fila | sem tema |
| `850b301` | 2020-03-10 | interface de canal pros lembretes | Canais de lembrete |
| `8aad430` | 2020-03-12 | canal de sms (twilio) | Canais de lembrete |
| `ecca671` | 2020-03-16 | config dos lembretes no env | sem tema |
| `e28ebbc` | 2020-03-24 | teleconsulta: link no agendamento | sem tema |
| `f6926c7` | 2020-03-26 | mostra link da teleconsulta na agenda | sem tema |
| `b753a26` | 2020-04-02 | link da teleconsulta no lembrete | sem tema |
| `81630eb` | 2020-04-15 | busca de pacientes por nome | sem tema |
| `4c4d6a8` | 2020-05-06 | testes dos canais de lembrete | sem tema |
| `8b34128` | 2020-05-20 | bloqueio de varios dias de uma vez | sem tema |
| `eb3dad3` | 2020-06-10 | atualiza dependencias | sem tema |
| `8e6ba6a` | 2020-07-08 | canal log pros lembretes em dev | sem tema |
| `7be1f5e` | 2020-08-12 | navegacao entre dias na agenda wip | sem tema |
| `873fa9f` | 2020-08-14 | navegacao entre dias na agenda | sem tema |
| `13eb367` | 2020-09-09 | corrige telefone sem ddd no sms | sem tema |
| `fc66a73` | 2020-10-07 | status faltou e realizado | sem tema |
| `6bf72e2` | 2020-11-04 | ajustes no layout do painel | sem tema |
| `827eee1` | 2020-12-02 | tenants:migrate segue se um schema falhar | sem tema |
| `2069974` | 2021-01-12 | chore: upgrade para laravel 8 e php 8.0 | sem tema |
| `110855e` | 2021-01-14 | fix: seeders e factories no formato do laravel 8 | sem tema |
| `dedbf7d` | 2021-02-09 | chore: ajusta ambiente local | sem tema |
| `4381c6b` | 2021-03-02 | feat(api): instala sanctum | API do app do paciente |
| `e75f608` | 2021-03-04 | feat(api): login do paciente por token | API do app do paciente |
| `c1f87bc` | 2021-03-09 | feat(api): horários livres do profissional | API do app do paciente |
| `5d1b376` | 2021-03-11 | feat(api): agendamentos do paciente | API do app do paciente |
| `b267361` | 2021-03-17 | feat(api): cancelamento pelo app | API do app do paciente |
| `4f09b9c` | 2021-03-23 | test(api): endpoints da v1 | sem tema |
| `7be0a67` | 2021-04-06 | fix(api): retorna 409 quando o horário já foi ocupado | sem tema |
| `7e10085` | 2021-04-20 | feat: senha do app na ficha do paciente | sem tema |
| `69b2887` | 2021-05-11 | chore: configuração para rodar atrás do load balancer | Infraestrutura |
| `cad4e26` | 2021-06-08 | chore: remove script de deploy da vps | Infraestrutura |
| `d93c79b` | 2021-06-15 | feat(infra): scheduler em contêiner próprio | sem tema |
| `3f8c39d` | 2021-06-22 | feat: rota de health check | sem tema |
| `1cd87ff` | 2021-07-13 | feat(api): paginação na lista de agendamentos | sem tema |
| `72295a3` | 2021-08-10 | feat: disco s3 e serviço s3 local no compose | Infraestrutura |
| `1eec607` | 2021-08-11 | feat: anexos no s3 com url temporária | Infraestrutura |
| `220dd2e` | 2021-08-12 | chore: comando para migrar anexos locais para o s3 | Infraestrutura |
| `4e96d46` | 2021-08-17 | feat: sessões no redis | Infraestrutura |
| `6ac7756` | 2021-08-24 | fix: content-type dos anexos | sem tema |
| `e1f518b` | 2021-09-14 | test: anexos com storage fake | sem tema |
| `5da94bb` | 2021-10-05 | feat(api): dados do profissional e do serviço no agendamento | sem tema |
| `9a0c509` | 2021-11-09 | feat: cor por status na agenda | sem tema |
| `70b1928` | 2021-12-07 | chore: atualiza dependências | sem tema |
| `ea99585` | 2022-01-18 | chore(infra): postgres 13 no compose | sem tema |
| `3c1ddda` | 2022-02-15 | fix: valida dígitos do cpf no cadastro | sem tema |
| `a00525b` | 2022-03-15 | fix(api): horários livres respeitam o fuso da clínica | sem tema |
| `bc6e413` | 2022-04-11 | feat: convênio no agendamento | Isolamento entre clínicas |
| `a3612e0` | 2022-04-14 | docs: postmortem do deploy de 12/04 | sem tema |
| `d2bbdab` | 2022-04-20 | chore: tenants:migrate registra no log o tempo de cada schema | sem tema |
| `1be1d22` | 2022-05-10 | feat: criptografia de cpf e notas clínicas | Proteção de dados do paciente |
| `98ff77d` | 2022-05-12 | feat: busca de paciente por cpf com hash | Proteção de dados do paciente |
| `1896d92` | 2022-05-17 | chore: comando para criptografar dados existentes | Proteção de dados do paciente |
| `0b019de` | 2022-05-24 | test: criptografia de campos e busca por cpf | sem tema |
| `396964c` | 2022-06-07 | feat: escopo global de tenant nos models | Isolamento entre clínicas |
| `e75b0d0` | 2022-06-08 | feat: middleware IdentificarTenant | Isolamento entre clínicas |
| `08fab1a` | 2022-06-09 | feat: tabelas da clínica no schema public com tenant_id | Isolamento entre clínicas |
| `f60eb60` | 2022-06-14 | chore: comando para copiar os dados dos schemas | sem tema |
| `f61f605` | 2022-06-21 | test: isolamento entre clínicas | sem tema |
| `827b1b7` | 2022-06-28 | refactor: remove schema por clínica | Isolamento entre clínicas |
| `9356b12` | 2022-07-12 | fix(api): tenant identificado pelo dono do token | Isolamento entre clínicas |
| `d7a7363` | 2022-08-09 | chore: remove comandos de migração já executados | sem tema |
| `9cae2ef` | 2022-09-13 | chore: upgrade para laravel 9 e php 8.1 | sem tema |
| `d83fcc2` | 2022-09-15 | fix: ajustes para o flysystem 3 | sem tema |
| `8aad4ed` | 2022-10-04 | feat: evento de mudança de status do agendamento | Forma da aplicação |
| `9c5c3ab` | 2022-10-06 | feat: listener registra mudanças de status no log | Forma da aplicação |
| `81c9949` | 2022-11-08 | fix: lembretes saindo 3h adiantados | sem tema |
| `0ff7246` | 2022-11-22 | fix(api): horários livres respeitam bloqueios | sem tema |
| `30f1859` | 2022-12-06 | chore: atualiza dependências | sem tema |
| `d179407` | 2023-01-10 | chore: troca php-cs-fixer pelo pint | sem tema |
| `97ab0bf` | 2023-01-10 | style: aplica o pint em todo o código | sem tema |
| `70931e1` | 2023-02-07 | fix(api): horários livres ignoram agendamentos cancelados | sem tema |
| `6ed6dce` | 2023-03-14 | feat: resumo do dia no topo da agenda | sem tema |
| `3962b4f` | 2023-04-11 | chore(infra): redis 7 e postgres 15 | sem tema |
| `a08461f` | 2023-05-16 | feat: busca de pacientes com scout (poc) | Busca de pacientes |
| `0494bd3` | 2023-05-16 | chore: meilisearch no compose | Busca de pacientes |
| `8629f57` | 2023-05-18 | feat: indexa pacientes no meilisearch | Busca de pacientes |
| `a9de541` | 2023-06-06 | Revert "feat: indexa pacientes no meilisearch" | Busca de pacientes |
| `307e564` | 2023-06-06 | Revert "chore: meilisearch no compose" | Busca de pacientes |
| `c99efbb` | 2023-06-06 | Revert "feat: busca de pacientes com scout (poc)" | Busca de pacientes |
| `40d1dc9` | 2023-07-11 | chore: upgrade para laravel 10 e php 8.2 | sem tema |
| `9e96e89` | 2023-07-13 | fix: tipos de retorno depois do upgrade | sem tema |
| `7af58ab` | 2023-08-08 | feat: lista de espera | sem tema |
| `9a2bd0e` | 2023-08-10 | feat: tela da lista de espera no painel | sem tema |
| `174d1ba` | 2023-09-05 | feat: canal de whatsapp pela cloud api | Canais de lembrete |
| `e1dc55f` | 2023-09-06 | feat: opt-in de whatsapp no cadastro do paciente | sem tema |
| `16d93d2` | 2023-09-12 | feat: whatsapp como canal principal com fallback para sms | Canais de lembrete |
| `0e38e8f` | 2023-09-19 | test: fallback dos canais de lembrete | sem tema |
| `92c28b7` | 2023-10-17 | fix: lista de espera ordenada por data de entrada | sem tema |
| `3f24942` | 2023-11-14 | feat: avisa a lista de espera quando um agendamento é cancelado | Forma da aplicação |
| `5b4aca3` | 2023-12-05 | chore: remove canal de e-mail dos lembretes | Canais de lembrete |
| `09c6423` | 2024-01-16 | feat(api): reagendamento pelo app | sem tema |
| `da7e7f6` | 2024-02-06 | feat: comando de relatório de faltas | sem tema |
| `c9c0c54` | 2024-02-08 | feat: relatório de faltas por profissional | sem tema |
| `83763e2` | 2024-03-12 | chore: ajusta timeout, tries e backoff dos jobs | sem tema |
| `6cffc93` | 2024-04-09 | test(api): reagendamento | sem tema |
| `c83bd4a` | 2024-05-14 | chore(infra): postgres 16 | sem tema |
| `9ca4b39` | 2024-06-11 | chore: remove mailhog do compose | sem tema |
| `d1d3c8e` | 2024-08-20 | chore: ajusta .env.example | sem tema |
| `e5cb391` | 2024-09-10 | test: middleware de tenant | sem tema |
| `4e03756` | 2024-09-24 | chore(deps): sentry-laravel 4 | sem tema |
| `c982411` | 2024-10-08 | fix(api): 404 ao cancelar agendamento de outro paciente | sem tema |
| `239b90b` | 2024-11-12 | chore(infra): gzip no nginx | sem tema |
| `db89af8` | 2024-12-03 | fix: relatório de faltas contava cancelados | sem tema |
| `e3b2252` | 2025-01-21 | refactor: extrai disponibilidade da agenda para um serviço | sem tema |
| `a09664a` | 2025-01-23 | test: serviço de disponibilidade | sem tema |
| `8cd4f7d` | 2025-02-18 | refactor(api): horários livres usam o serviço de disponibilidade | sem tema |
| `eff7ee9` | 2025-03-11 | chore(infra): entrypoint aguarda o postgres e roda migrations | sem tema |
| `c068e49` | 2025-04-15 | fix: lembrete para agendamento confirmado | sem tema |
| `d6c4aec` | 2025-05-13 | chore: seed com datas relativas ao dia | sem tema |
| `9b91cf8` | 2025-06-10 | fix(api): rejeita data no passado na busca de horários | sem tema |
| `23ac85a` | 2025-07-08 | chore(infra): bucket criado na subida do s3 local | sem tema |
| `034da54` | 2025-08-12 | style: ajustes de layout no painel | sem tema |
| `dafd64b` | 2025-09-16 | docs: atualiza readme | sem tema |
| `5bedfc9` | 2025-10-14 | chore: testes usam o banco horalis_test | sem tema |
| `989d7cc` | 2025-11-18 | chore: imagens do compose com tag fixa | sem tema |
| `c6caa5f` | 2026-10-09 | docs: exporta conversas, atas e e-mails para contexto/ | sem tema |
| `683762f` | 2026-11-26 | docs: enunciado do desafio | sem tema |
