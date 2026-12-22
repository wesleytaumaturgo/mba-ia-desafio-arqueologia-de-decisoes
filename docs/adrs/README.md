# Índice das ADRs da Horalis

Este índice reúne as 14 decisões arquiteturais reconstruídas a partir do código, do histórico do git e dos rastros (`docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md` e a pasta `contexto/`). Cada ADR cita os próprios hashes e caminhos; o que as fontes não respondem está marcado como Needs Input dentro da ADR.

## Linha do tempo

A ordem é a da data da decisão. Quando duas ADRs têm a mesma data, vale a ordem em que a fonte registra as decisões.

| Nº | Título | Status | Data |
|---|---|---|---|
| 001 | [Monólito Laravel com telas em Blade, sem front-end separado](ADR-001-monolito-laravel-com-blade-sem-front-separado.md) | Accepted | 2019-04-02 |
| 002 | [Isolamento dos dados por schema Postgres por clínica](ADR-002-isolamento-por-schema-postgres-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Envio síncrono dos lembretes dentro do comando agendado](ADR-003-envio-sincrono-dos-lembretes-no-comando-agendado.md) | Superseded | 2019-06-03 |
| 004 | [Fila Redis e worker dedicado para os lembretes](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | Accepted | 2020-02-12 |
| 005 | [SMS via Twilio como canal dos lembretes](ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) | Accepted | 2020-03-10 |
| 006 | [Interface `CanalLembrete`: o job não chama o provedor direto](ADR-006-interface-canal-lembrete-para-os-provedores.md) | Accepted | 2020-03-10 |
| 007 | [API REST versionada na URL (`/api/v1`) dentro do mesmo monólito](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação da API com Laravel Sanctum, um token opaco por dispositivo](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de CPF e notas clínicas por campo, com hash do CPF para a busca](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo-com-hash-para-busca.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com `tenant_id` e escopo global, no lugar de um schema por clínica](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | Accepted | 2022-05-20 |
| 014 | [WhatsApp (Cloud API direta) como canal principal dos lembretes, com SMS de fallback e opt-in](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) | Accepted | 2023-09-12 |

## Relações entre as ADRs

O grafo traz exatamente as relações declaradas nos metadados das ADRs, uma aresta por par. A seta de `supersedes`, `amends` e `depends on` sai da ADR que declara a relação e chega à ADR citada. A relação `relates to` é simétrica e aparece uma vez, com ponta de seta dos dois lados (`<-->`). As ADRs 001, 002, 003, 006, 009 e 012 só aparecem como destino de outras. A ADR-010 depende da ADR-009 por `contexto/slack/arquitetura.md:123` ("eu crio o bucket com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele"): o bucket e a role da aplicação são criados na AWS, a infraestrutura da migração. O que a fonte não diz, em `:113` a `:116`, é que o balanceador das duas instâncias veio da migração (ver Needs Input da [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)); por isso essa ligação não é a base da relação.

```mermaid
flowchart LR
    ADR013 -->|supersedes| ADR002
    ADR004 -->|supersedes| ADR003
    ADR014 -->|amends| ADR005
    ADR013 -->|amends| ADR008
    ADR008 -->|depends on| ADR007
    ADR013 -->|depends on| ADR012
    ADR014 -->|depends on| ADR006
    ADR005 -->|depends on| ADR006
    ADR011 -->|depends on| ADR004
    ADR011 -->|depends on| ADR009
    ADR010 <-->|relates to| ADR011
    ADR007 -->|depends on| ADR001
    ADR008 -->|depends on| ADR002
    ADR010 -->|depends on| ADR009
```

Pares de metadados que sustentam o grafo (a ADR substituída ou emendada traz o par de volta):

| Relação | ADR que declara | ADR citada | Par de volta |
|---|---|---|---|
| supersedes | [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | [ADR-002](ADR-002-isolamento-por-schema-postgres-por-clinica.md) | superseded by, na ADR-002 |
| supersedes | [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | [ADR-003](ADR-003-envio-sincrono-dos-lembretes-no-comando-agendado.md) | superseded by, na ADR-003 |
| amends | [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) | [ADR-005](ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) | amended by, na ADR-005 |
| amends | [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) | amended by, na ADR-008 |
| depends on | [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) | [ADR-007](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) | sem par de volta |
| depends on | [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo-com-hash-para-busca.md) | sem par de volta |
| depends on | [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) | [ADR-006](ADR-006-interface-canal-lembrete-para-os-provedores.md) | sem par de volta |
| depends on | [ADR-005](ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) | [ADR-006](ADR-006-interface-canal-lembrete-para-os-provedores.md) | sem par de volta |
| depends on | [ADR-011](ADR-011-sessoes-no-redis.md) | [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | sem par de volta |
| depends on | [ADR-011](ADR-011-sessoes-no-redis.md) | [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) | sem par de volta |
| relates to | [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | [ADR-011](ADR-011-sessoes-no-redis.md) | relates to, na ADR-011 |
| depends on | [ADR-007](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) | [ADR-001](ADR-001-monolito-laravel-com-blade-sem-front-separado.md) | sem par de volta |
| depends on | [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) | [ADR-002](ADR-002-isolamento-por-schema-postgres-por-clinica.md) | sem par de volta |
| depends on | [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) | sem par de volta |

## Candidatos descartados

São 15 candidatos, avaliados, que não viram ADR em nenhum status. A régua é a dos 3 Es: **E**strutural (molda a arquitetura, não é detalhe local), **E**vidente (há rastro ou commit que prova a decisão e a data) e **E**stável (durou e deixou marca; não foi experimento nem ajuste). Falhar em um dos três basta para o caso não ser matéria de ADR. A coluna de evidência cita o hash ou o rastro que sustenta o que está escrito.

| # | Candidato | Evidência | Estrutural | Evidente | Estável | Justificativa |
|---|---|---|---|---|---|---|
| D1 | Busca de pacientes com Laravel Scout e Meilisearch | Slack #geral 2023-05-09, 2023-05-24 e 2023-06-06; commits `a08461f`, `0494bd3` e `8629f57`; reverts `a9de541`, `307e564` e `c99efbb`; caminho `config/scout.php` (só na história) | Não | Sim | Não | Prova de conceito que viveu três semanas no código (`a08461f`, 2023-05-16, até os reverts de 2023-06-06), quatro semanas depois da proposta no Slack (2023-05-09). O `composer.json` do HEAD não tem o Scout e o modelo de dados não mudou. O Slack previa "duas semanas e a gente decide"; os reverts vieram quatro semanas depois, e isso não muda o veredito. Fica aqui como alternativa que o time já tentou |
| D2 | Troca do php-cs-fixer pelo Pint | Slack #geral 2023-01-10; commits `d179407` e `97ab0bf`; caminhos `pint.json` e `.php_cs.dist` (só na história) | Não | Sim | Sim | Ferramenta de estilo de código, reversível sem efeito na arquitetura. Falha em Estrutural |
| D3 | Upgrades de Laravel e PHP (Laravel 6, 8, 9 e 10) e `composer.lock` versionado | Commits `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13) e `40d1dc9` (2023-07-11); caminho `composer.json`; Slack #arquitetura 2023-07-05 | Não | Sim | Sim | Sustentação do ciclo de vida do framework: não há alternativa avaliada nem escolha de rumo. Falha em Estrutural. A versão atual vai para o HLD |
| D4 | Ajuste de `timeout`, `tries` e `backoff` dos jobs | Slack #arquitetura 2024-03-12; commit `83763e2`; caminhos `app/Jobs/EnviarLembreteAgendamento.php` e `docker-compose.yml` | Não | Sim | Não | Parâmetro de configuração que tende a ser reajustado, e ajuste fino de uma decisão que já está na [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md). Falha em Estrutural e em Estável |
| D5 | Correção dos lembretes 3 horas adiantados (comparação em UTC) | Slack #geral 2022-11-08; commit `81c9949`; caminho `app/Console/Commands/EnfileirarLembretes.php` | Não | Sim | Sim | Correção de bug: tratar o "agora" em PHP no fuso da clínica é detalhe de implementação, não escolha arquitetural. Falha em Estrutural |
| D6 | Evento e listener de mudança de status do agendamento | Commits `8aad4ed` (2022-10-04) e `9c5c3ab` (2022-10-06); caminhos `app/Events/AgendamentoStatusAlterado.php` e `app/Listeners/RegistrarMudancaDeStatus.php`; sem rastro além dos commits | Não | Parcial | Sim | Uso do mecanismo padrão de eventos do Laravel, local, sem alternativa registrada e sem rastro do porquê. Falha em Estrutural e só é evidente em parte |
| D7 | Extração do serviço `Disponibilidade` | Commits `e3b2252` (2025-01-21), `a09664a` (2025-01-23) e `8cd4f7d` (2025-02-18); caminhos `app/Agenda/Disponibilidade.php` e `tests/Feature/Agenda/DisponibilidadeTest.php`; sem rastro além dos commits | Não | Parcial | Não | Refactor de uma classe, recente e sem rastro do porquê. Falha em Estrutural e em Estável. Entra no HLD como componente |
| D8 | Sentry para o registro de erros | Commits `2bc64ae` (2019-09-10) e `4e03756` (2024-09-24); caminho `config/sentry.php`; o postmortem de 2022 cita o Sentry no incidente | Não | Parcial | Sim | Ferramenta de observabilidade substituível, sem alternativa nem motivo nas fontes. Falha em Estrutural. Entra no HLD, na seção de observabilidade |
| D9 | Anexos em disco local e sessão em arquivo (estado de 2019) | Commit `33e9bfb` (2019-06-07); `docs/ARQUITETURA.md` (seções de anexos e de autenticação); Slack #arquitetura 2021-08-10 | Não | Não | Não | A sessão em arquivo era o padrão do framework; o disco `anexos` foi criado em `33e9bfb`, também local. Nenhuma alternativa nem motivo foi registrado, e os dois foram trocados em 2021. Vira contexto da [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e da [ADR-011](ADR-011-sessoes-no-redis.md), não ADR própria |
| D10 | GraphQL e microsserviço de agenda (os "próximos passos" de 2019) | Commit `fd9a487` (2019-06-14); `docs/ARQUITETURA.md`. Uma busca por "graphql" na história só encontra o commit do documento, além dos commits desta própria reconstrução, que citam o termo nos documentos | Sim, se tivesse acontecido | Não | Não | É intenção, não decisão: o único registro é o documento de 2019 e o código nunca teve GraphQL. A API real é REST ([ADR-007](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md)). A divergência está anotada na ADR-007 |
| D11 | Remoção do canal de e-mail dos lembretes | Commits `16d93d2` (2023-09-12) e `5b4aca3` (2023-12-05); caminho `app/Lembretes/Canais/EmailCanal.php` (só na história) | Não | Sim | Sim | Código sem uso desde `16d93d2`; `5b4aca3` só apaga `EmailCanal.php`. A cadeia `whatsapp`, `sms` já não montava o e-mail, e apagar o arquivo não muda o comportamento. Falha em Estrutural. O e-mail deixou de ser o canal padrão em `ecca671` (2020-03-16), pela decisão da ADR-005. Em `16d93d2` a opção `LEMBRETES_CANAL=email` acabou e a cadeia nasceu só com `whatsapp` e `sms`. Falta saber por que o e-mail não entrou como fallback e por que o arquivo foi apagado em `5b4aca3`. A lacuna está como Needs Input na [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) |
| D12 | Funcionalidades de produto: teleconsulta, lista de espera, relatório de faltas, convênio e feriados | Commits `e28ebbc` (2020-03-24), `7af58ab` (2023-08-08), `da7e7f6` (2024-02-06), `bc6e413` (2022-04-11) e `20ed8e7` (2019-10-16); caminhos `app/Models/ListaEspera.php`, `app/Console/Commands/RelatorioFaltas.php` e `config/feriados.php` | Não | Sim | Sim | Funcionalidade de produto, não arquitetura. Falha em Estrutural |
| D13 | Manutenção de imagens e do ambiente de desenvolvimento (Postgres 13, 15 e 16, Redis 7, remoção do mailhog, tags fixas, entrypoint) | Commits `ea99585` (2022-01-18), `3962b4f` (2023-04-11), `c83bd4a` (2024-05-14), `9ca4b39` (2024-06-11), `eff7ee9` (2025-03-11), `23ac85a` (2025-07-08) e `989d7cc` (2025-11-18); caminhos `docker-compose.yml` e `docker/entrypoint.sh`; Slack #arquitetura 2025-03-11 | Não | Sim | Não | Troca de versão e de ferramenta de desenvolvimento. Falha em Estrutural e em Estável. O estado atual vai para o HLD |
| D14 | Health check e scheduler em contêiner próprio | Commits `d93c79b` (2021-06-15) e `3f8c39d` (2021-06-22); caminhos `docker-compose.yml`, `routes/web.php` e `tests/Feature/HealthTest.php`; sem rastro além dos commits | Não | Parcial | Sim | Detalhe de operação, sem rastro do porquê. A ligação com a [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) é inferência: nenhuma fonte liga os dois commits à AWS (a ADR-009 os lista como evidência marcada como inferência). Falha em Estrutural |
| D15 | Postgres como banco de dados | Ata 2019-04-02 (`contexto/atas/2019-04-02-kickoff-tecnico.md:47`, "o Rafael já deixou configurado"); commit `c5c258b` (2019-04-01); caminho `config/database.php` | Sim | Parcial | Sim | Há o estado configurado e ele segue no HEAD, mas nenhuma fonte registra a escolha, as alternativas nem o motivo. Falha em Evidente. Falta saber por que Postgres e o que mais foi avaliado. Não é o D13 (troca de versão da imagem) nem a [ADR-002](ADR-002-isolamento-por-schema-postgres-por-clinica.md) (schema por clínica) |

As alternativas rejeitadas dentro de cada decisão (database e SQS na fila, JWT, versão da API no cabeçalho, banco por clínica, segurança por linha, provedor intermediário de WhatsApp) também não viram ADR à parte: são as opções consideradas da ADR a que pertencem.
