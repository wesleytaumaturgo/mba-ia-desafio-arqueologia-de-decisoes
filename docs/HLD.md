# HLD da Horalis: o sistema como está no HEAD

Este documento descreve a Horalis como o código está hoje, conferido arquivo a arquivo no código do sistema original, cujo último commit é `989d7cc` (2025-11-18); depois dele o código não muda, e as entregas desta reconstrução só acrescentam documentos. Cada afirmação aponta para o caminho que a sustenta. O porquê das decisões fica nas ADRs vigentes (seção "ADRs vigentes" no fim); aqui vai o que existe, como se encaixa e quais riscos o código mostra. Riscos e problemas vistos ficam só neste documento, nunca nas ADRs.

Limite da conferência: o repositório traz o ambiente de desenvolvimento (`docker-compose.yml`), não a produção. O que se sabe da produção vem dos rastros resumidos na [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) e está marcado como "rastro" onde aparece. Não há infraestrutura como código nem configuração de produção no repositório.

## 1. Objetivo técnico

A Horalis é um SaaS multiclínica de agendamento de consultas. Uma única aplicação serve três usos:

- um **painel web** em Blade para a recepção e os profissionais: agenda, cadastro de agendamentos e pacientes, anexos, lista de espera;
- uma **API REST versionada** (`/api/v1`) para o app do paciente, que não está neste repositório;
- **lembretes automáticos** de consulta, enviados por WhatsApp com SMS de reserva.

Objetivos técnicos que o código sustenta hoje:

- isolar os dados de cada clínica (tenant) no mesmo banco, por `tenant_id` e escopo global;
- proteger dado de saúde e pessoal (CPF e notas clínicas) por criptografia de campo;
- rodar em mais de uma instância da aplicação, com estado fora do processo (sessão, cache e fila no Redis; anexos no S3);
- enviar lembretes de forma assíncrona e tolerante a falha de provedor.

## 2. Arquitetura geral

É um **monólito** PHP 8.2 com Laravel 10 (`composer.json`), sem front-end separado. O mesmo código atende o painel, a API e os processos de segundo plano; o que muda é o comando de cada contêiner.

```
 navegador (recepção) ─┐                       ┌─> PostgreSQL 16  (dados)
                       ├─> nginx ─> PHP-FPM ───┼─> Redis 7        (sessão, cache, fila)
 app do paciente ──────┘   (app)               └─> S3             (anexos)
                                                   ▲
 navegador (recepção) ─ GET pela URL pré-assinada ─┘

 scheduler (schedule:work) ─ a cada 10 min ─> enfileira ─> Redis ─> worker (queue:work) ─> WhatsApp / SMS
```

Escolhas estruturais vigentes, cada uma com a sua ADR:

- monólito com telas Blade e sem front separado: [ADR-001](adrs/ADR-001-monolito-laravel-com-blade-sem-front-separado.md);
- API REST versionada na URL, no mesmo monólito: [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md), com autenticação Sanctum por dispositivo: [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md);
- multitenância por schema único com `tenant_id`: [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md);
- lembretes por fila Redis e worker dedicado: [ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md).

### Contêineres do `docker-compose.yml`

O compose define sete serviços e um volume. Todos aparecem abaixo.

| Serviço | Imagem ou build | Função | Porta no host | Depende de |
|---|---|---|---|---|
| `nginx` | `nginx:1.27.5-alpine` | Proxy HTTP e arquivos estáticos de `public/`; repassa `.php` ao PHP-FPM em `app:9000` (`docker/nginx/default.conf`) | 8080 → 80 | `app` |
| `app` | build de `docker/Dockerfile` (`php:8.2.34-fpm-bookworm`), imagem `horalis-app:dev` | PHP-FPM com a aplicação; o entrypoint espera o banco, roda `migrate --force` e `db:seed --force` e só então cria `/tmp/horalis-pronto`, que é o health check (`docker/entrypoint.sh`) | nenhuma | `postgres` (healthy), `redis` (healthy), `s3` (started) |
| `worker` | mesma imagem `horalis-app:dev` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | nenhuma | `app` (healthy) |
| `scheduler` | mesma imagem `horalis-app:dev` | `php artisan schedule:work` | nenhuma | `app` (healthy) |
| `postgres` | `postgres:16.15-alpine` | Banco `horalis`; o volume `postgres-data` guarda os dados e `docker/postgres/criar-banco-testes.sql` cria o banco `horalis_test` na primeira subida | nenhuma | nenhum |
| `redis` | `redis:7.2.16-alpine` | Sessão, cache e fila | nenhuma | nenhum |
| `s3` | `adobe/s3mock:4.7.0` | S3 local para anexos; cria o bucket `horalis-anexos` na subida | 9090 → 9090 | nenhum |

Volume nomeado: `postgres-data`. O `.env` é montado somente leitura nos contêineres da aplicação (`app`, `worker` e `scheduler`).

## 3. Componentes

Tudo vive em `app/`. Os componentes do container da aplicação, por responsabilidade:

| Componente | Caminhos | O que faz |
|---|---|---|
| Painel web | `app/Http/Controllers/AgendaController.php`, `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/PacienteController.php`, `app/Http/Controllers/ProfissionalController.php`, `app/Http/Controllers/ListaEsperaController.php`, `app/Http/Controllers/AnexoController.php`, `app/Http/Controllers/Auth/LoginController.php`; views em `resources/views/` (por exemplo `resources/views/layouts/painel.blade.php`) | Telas Blade da recepção |
| API v1 | `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`; `app/Http/Resources/AgendamentoResource.php` | Endpoints JSON do app do paciente |
| Multitenância | `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php`; `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica do usuário autenticado, guarda no `TenantContext` e filtra os modelos por `tenant_id` |
| Agenda | `app/Agenda/Disponibilidade.php` | Calcula horários livres e detecta conflito, considerando faixas do profissional, bloqueios e feriados (`config/feriados.php`) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/CanalLembrete.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/FalhaNoEnvioDoLembrete.php`, `app/Lembretes/Telefone.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/LogCanal.php` | Enfileira, envia e faz o fallback entre canais |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` | Grava no S3 e entrega por URL pré-assinada |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Campo cifrado e hash de busca do CPF |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php` | Reage à mudança de status do agendamento |
| Relatórios | `app/Console/Commands/RelatorioFaltas.php` | Taxa de faltas por profissional e mês |
| Modelos | `app/Models/Agendamento.php`, `app/Models/Anexo.php`, `app/Models/Bloqueio.php`, `app/Models/Disponibilidade.php`, `app/Models/ListaEspera.php`, `app/Models/Paciente.php`, `app/Models/Profissional.php`, `app/Models/Servico.php`, `app/Models/Tenant.php`, `app/Models/User.php` | Entidades da clínica |

Lembretes em detalhe:

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping()` (`app/Console/Kernel.php`).
2. O comando percorre as clínicas, calcula o "agora" no fuso da própria clínica (`Tenant::agora()`) e seleciona agendamentos `agendado` ou `confirmado`, sem `lembrete_enviado_em`, que começam nas próximas `lembretes.antecedencia_horas` (24 h, `config/lembretes.php`).
3. Cada id só é despachado se `Cache::add("lembretes:enfileirado:{id}", …, 1 h)` for novo, o que evita duplicar na fila.
4. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, com 3 tentativas, com esperas de 30 e 120 segundos; o terceiro valor de `$backoff` (300) não chega a ser usado, porque não há quarta tentativa. Ele relê o agendamento, desiste se já foi cancelado ou avisado e, ao enviar, grava `lembrete_enviado_em`.
5. O canal vem do container de serviços (`app/Providers/AppServiceProvider.php`): `FabricaDeCanais` monta um `CanalComFallback` com a ordem de `lembretes.canais`, hoje `['whatsapp', 'sms']`. O WhatsApp só aceita paciente com `aceita_whatsapp` e telefone; o SMS aceita qualquer paciente com telefone. Se um canal lança erro, o seguinte é tentado; se nenhum envia, porque todos os que aceitam o paciente falharam ou porque nenhum canal o aceita, lança `FalhaNoEnvioDoLembrete` e a fila refaz a tentativa (`app/Lembretes/CanalComFallback.php`).
6. Com `LEMBRETES_*_DRIVER=log` (padrão), cada canal vira um `LogCanal` e nada sai da máquina.

Decisões vigentes: [ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) (fila), [ADR-006](adrs/ADR-006-interface-canal-lembrete-para-os-provedores.md) (interface `CanalLembrete`), [ADR-005](adrs/ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) (SMS, emendada pela ADR-014) e [ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) (WhatsApp principal, SMS de fallback, opt-in).

## 4. Fluxo de requisição

### Painel (sessão)

1. O nginx recebe em `:8080` e repassa `.php` ao PHP-FPM (`app:9000`).
2. `public/index.php` entra no kernel HTTP. Middleware globais: `TrustProxies`, `HandleCors`, `PreventRequestsDuringMaintenance`, `ValidatePostSize`, `TrimStrings`, `ConvertEmptyStringsToNull`. Grupo `web`: cookies cifrados, sessão, erros de validação, `VerifyCsrfToken`, `SubstituteBindings` (`app/Http/Kernel.php`).
3. As rotas do painel exigem `auth` e `tenant` (`routes/web.php`). `IdentificarTenant` lê `tenant_id` do usuário, busca a clínica (401 sem usuário, 403 sem clínica) e a grava no `TenantContext`.
4. O controller usa modelos com `BelongsToTenant`: toda consulta ganha `WHERE tenant_id = <clínica>` e todo registro novo herda o `tenant_id` do contexto.
5. A resposta é uma view Blade. Erros não tratados vão ao Sentry pelo `Handler` (`app/Exceptions/Handler.php`).

### API do app (token)

1. `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e nome do dispositivo. Com a clínica encontrada, o contexto é definido e o paciente é buscado por e-mail naquela clínica. Credencial inválida devolve 422; sucesso devolve 201 com token Bearer (`app/Http/Controllers/Api/V1/AuthController.php`).
2. Todas as rotas do grupo `api` passam por `ThrottleRequests:api`; as demais, além disso, por `auth:sanctum` e `tenant`. O limite é de 60 por minuto, por usuário ou IP (`app/Providers/RouteServiceProvider.php`).
3. Para criar agendamento, o controller abre uma transação, bloqueia a linha do profissional (`lockForUpdate`), checa conflito e horário livre e só então grava. Conflito devolve 409; horário fora da agenda, 422 (`app/Http/Controllers/Api/V1/AgendamentoController.php`).
4. Cancelar (`DELETE`) chama `alterarStatus`, que dispara `AgendamentoStatusAlterado`; o `AvisarListaEspera` reage a cancelamentos.

### Segundo plano

`scheduler` → `lembretes:enfileirar` → Redis (`notificacoes`) → `worker` → `EnviarLembreteAgendamento` → `CanalComFallback` → WhatsApp ou SMS.

## 5. Modelo de dados

Banco PostgreSQL, schema único. Migrations em `database/migrations/` (por exemplo `database/migrations/2019_05_06_140000_create_tenants_table.php` e `database/migrations/2019_04_18_171000_create_agendamentos_table.php`).

| Tabela | Conteúdo | Observações |
|---|---|---|
| `tenants` | Clínicas: `nome`, `slug`, `timezone` | O `slug` identifica a clínica na API; o fuso decide o "agora" dos lembretes |
| `users` | Usuários do painel; `tenant_id`, `papel` (`admin`, `recepcao`, `profissional`) | Autenticação por sessão |
| `pacientes` | Dados do paciente; `cpf` cifrado, `cpf_hash`, `senha`, `aceita_whatsapp`, `telefone` | Único `(tenant_id, email)`; também autentica na API por token |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | Quem atende, o que se faz (`duracao_minutos`), faixas por dia da semana e dias bloqueados (com `data_fim`) | Todas com `tenant_id` |
| `agendamentos` | `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `link_teleconsulta`, `convenio`, `notas_clinicas` cifrada, `lembrete_enviado_em` | Tem `tenant_id` |
| `anexos` | `caminho` no S3, `nome_original`, `tipo`, `tamanho` | Tem `tenant_id` |
| `lista_espera` | Pedido de vaga por data, profissional e serviço; `avisado_em` | `tenant_id` obrigatório; índice `(tenant_id, data_desejada)` |
| `personal_access_tokens` | Tokens do Sanctum, com `expires_at` | Tokens de `Paciente` |
| `failed_jobs`, `password_resets` | Infraestrutura do Laravel | |

Regras de dado visíveis no código:

- `cpf` e `notas_clinicas` são gravados cifrados (cast `encrypted`, com a `APP_KEY`). A busca por CPF usa `cpf_hash`, um HMAC-SHA256 dos dígitos com `CPF_HASH_KEY` (`app/Criptografia/HashCpf.php`). Decisão: [ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo-com-hash-para-busca.md).
- O `tenant_id` foi acrescentado às tabelas da clínica pela migration `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, como coluna anulável; a coluna de schema de `tenants` saiu em `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- O fuso é por clínica; `inicio` e `fim` são gravados como data e hora locais da clínica.

## 6. Interfaces públicas

### Painel web (`routes/web.php`)

| Método e caminho | Acesso | Função |
|---|---|---|
| `GET /health` | público | `{"status":"ok"}` |
| `GET /login`, `POST /login` | visitante | Login por sessão |
| `POST /logout` | autenticado | Logout |
| `GET /` | autenticado e tenant | Redireciona para `/agenda` |
| `GET /agenda` | autenticado e tenant | Agenda do dia |
| `GET /agendamentos/novo`, `POST /agendamentos` | autenticado e tenant | Formulário e criação |
| `PATCH /agendamentos/{id}/status` | autenticado e tenant | Muda o status |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | autenticado e tenant | Envia anexo (PDF, JPG, PNG ou TXT, até 10 MB); o download redireciona para URL pré-assinada |
| `GET /pacientes`, `/pacientes/busca`, `/pacientes/{id}`; `POST /pacientes` | autenticado e tenant | Lista, busca por CPF, ficha e cadastro |
| `GET /profissionais`, `GET /lista-espera` | autenticado e tenant | Consultas |

### API v1 (`routes/api.php`, prefixo `/api/v1`)

| Método e caminho | Acesso | Função |
|---|---|---|
| `POST /auth/token` | público | Emite token Bearer do paciente |
| `GET /horarios` | `auth:sanctum` e tenant | Horários livres de um profissional e serviço em uma data |
| `GET /agendamentos` | `auth:sanctum` e tenant | Agendamentos do paciente, 20 por página |
| `POST /agendamentos` | `auth:sanctum` e tenant | Cria ou reagenda (`reagendar_de`) |
| `DELETE /agendamentos/{id}` | `auth:sanctum` e tenant | Cancela |

### Linha de comando (Artisan)

- `lembretes:enfileirar`: agendado a cada 10 minutos.
- `pacientes:criptografar`: cifra CPF e notas gravados antes da criptografia por campo; manual.
- `relatorios:faltas {clinica} [--mes=AAAA-MM]`: taxa de faltas por profissional; manual.

### Integrações externas

- WhatsApp Cloud API: `POST https://graph.facebook.com/{versão}/{phone_number_id}/messages`, mensagem de template, timeout de 10 s (`app/Lembretes/Canais/WhatsAppCloud.php`).
- Twilio: `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`, timeout de 10 s (`app/Lembretes/Canais/SmsTwilio.php`).
- S3 (S3 compatível no desenvolvimento, bucket `horalis-anexos`): gravação e URL pré-assinada válida por 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`). Decisão: [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md).
- Sentry: captura de exceções não tratadas (`app/Exceptions/Handler.php`, `config/sentry.php`).

## 7. Escalabilidade

O que o código permite:

- **Aplicação sem estado local.** Sessão e cache no Redis (`.env.example`: `SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`; [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e anexos no S3, então mais instâncias do contêiner `app` atrás do proxy funcionam. É o que o rastro da [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) descreve para a produção: duas instâncias atrás de um balanceador, com banco e Redis gerenciados (rastro, não verificável no repositório).
- **Worker horizontal.** `queue:work` pode ter mais de uma réplica, e o despacho usa `Cache::add` para não enfileirar duas vezes. O job confere `lembrete_enviado_em` antes de enviar, mas só grava o campo depois do envio; uma falha entre as duas etapas pode repetir o lembrete, como no caso relatado no Slack em 2024-03-12, que foi na tarde de 2024-03-11, com o SMS instável (`contexto/slack/arquitetura.md:162-165`), e o ajuste de `83763e2` só reduz esse risco (R13).
- **Um só scheduler.** O `scheduler` é um processo único; `withoutOverlapping()` evita execuções sobrepostas do comando.
- **Isolamento por linha.** Todos os tenants dividem tabelas e índices; as tabelas da clínica têm índice em `tenant_id`.

Limites de capacidade que o código mostra: um único Postgres e um único Redis, sem réplica de leitura nem partição configuradas no repositório; o comando de lembretes percorre as clínicas em série.

## 8. Segurança

- **Autenticação do painel:** sessão do Laravel, guard `web` sobre o modelo `User`, com CSRF e cookies cifrados.
- **Autenticação da API:** token opaco do Sanctum, um por dispositivo, emitido para o `Paciente` ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md)). O limite é de 60 requisições por minuto por usuário ou IP.
- **Isolamento entre clínicas:** `IdentificarTenant` mais `TenantScope` em todos os modelos da clínica; as regras `exists` e `unique` dos formulários também filtram por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)). Há testes dedicados em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** CPF e notas clínicas cifrados em repouso; CPF, hash e senha ficam em `$hidden` no modelo; senha com cast `hashed`.
- **Anexos:** caminho `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}`, validação de tipo e de tamanho e entrega por URL pré-assinada de 10 minutos.
- **Segredos:** chaves e tokens vêm do ambiente (`APP_KEY`, `CPF_HASH_KEY`, `WHATSAPP_TOKEN`, `TWILIO_*`, `AWS_*`); o repositório só traz valores de desenvolvimento em `.env.example`.
- **Sentry:** `send_default_pii` fica `false` (`config/sentry.php`).

## 9. Observabilidade

- **Erros:** Sentry, ligado pelo DSN em `SENTRY_LARAVEL_DSN`; vazio, não envia. `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`, ou seja, sem tracing no padrão.
- **Logs:** o padrão do `.env.example` é `LOG_CHANNEL=stderr`, que manda os logs para a saída do contêiner. O fallback de canal registra aviso com `paciente_id` e a mensagem do erro; o `AvisarListaEspera` registra `lista_espera_id` e `agendamento_id`; o `RegistrarMudancaDeStatus` registra `agendamento_id`, `tenant_id`, `de`, `para` e `usuario_id` (`app/Listeners/RegistrarMudancaDeStatus.php`); e, com o driver `log`, o `LogCanal` registra `paciente_id`, `telefone` e a `mensagem` do lembrete (`app/Lembretes/Canais/LogCanal.php`).
- **Saúde:** `GET /health` responde `ok` e é o único ponto de health check HTTP. O contêiner `app` tem health check próprio, pelo arquivo `/tmp/horalis-pronto` que o entrypoint cria depois de migrar e semear.
- **Fila:** falhas vão para a tabela `failed_jobs` (`config/queue.php`, driver `database-uuids`).
- **Métricas e dashboards:** nenhum no repositório.

## 10. Riscos

Problemas e riscos vistos no código do HEAD. Cada item diz onde está a evidência. Nenhum foi corrigido: este trabalho não muda código.

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| R1 | O `TenantScope` não filtra nada quando não há clínica no contexto (`if ($contexto->ativo())`). No `worker`, no `scheduler` e em comandos Artisan o contexto nunca é preenchido, então qualquer consulta por modelo ali enxerga todas as clínicas. Hoje o job relê o agendamento por id e o comando filtra `tenant_id` na mão, mas a proteção depende de cada autor lembrar disso | `app/Tenancy/TenantScope.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php` | Vazamento entre clínicas em código novo fora de requisição |
| R2 | `tenant_id` é anulável nas tabelas que o receberam por migration (`profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos`). Linha sem `tenant_id` some das consultas com clínica ativa e só aparece quando não há clínica definida (R1). O índice único `(tenant_id, email)` de `pacientes`, por clínica, não a protege, porque nulos não colidem | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Dado órfão visível ou invisível por engano |
| R3 | No HEAD, `TrustProxies` não confia em nenhum proxy (`$proxies` sem valor desde `40d1dc9`; não há arquivo de configuração de proxies confiáveis em `config/`). Atrás de um balanceador, IP, host e protocolo vêm do proxy, não do cliente: o limite de 60 por minuto por IP passa a contar o IP do balanceador e URLs geradas podem sair com o esquema errado. A [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) cita `69b2887`, que ligava a confiança em todos os proxies; o commit `40d1dc9` voltou o campo ao valor vazio. Não dá para saber, pelo repositório, se a produção compensa isso por outro meio | `app/Http/Middleware/TrustProxies.php`, `40d1dc9`, `69b2887` | Limite de requisição e URLs incorretos em produção, se não houver outra configuração |
| R4 | Tokens do Sanctum sem validade: `sanctum.expiration` é `null` e `createToken` não informa `expiresAt`. A coluna `expires_at` existe desde `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`, mas nenhum código a preenche. Um token vazado vale até alguém apagá-lo; não há rota de revogação nem de logout na API | `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php` | Credencial de longa vida no aparelho do paciente |
| R5 | A criação de agendamento do painel não usa transação nem trava. A da API usa `lockForUpdate` no profissional. Duas recepcionistas podem gravar o mesmo horário ao mesmo tempo, porque não há restrição de unicidade no banco | `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Agenda/Disponibilidade.php` | Agendamento duplo no mesmo horário |
| R6 | Chaves únicas e sem rotação prevista: a `APP_KEY` cifra CPF, notas clínicas e cookies (o conteúdo da sessão no Redis não é cifrado: `config/session.php:49`, `encrypt => false`), e a `CPF_HASH_KEY` gera o hash de busca. Trocar a `APP_KEY` torna ilegíveis os campos cifrados, e trocar a `CPF_HASH_KEY` invalida a busca por CPF. Não há comando de recifragem; o `pacientes:criptografar` só cifra o que está em texto puro | `config/app.php`, `config/session.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Perda de acesso aos dados em caso de rotação ou vazamento da chave |
| R7 | O contêiner `app` roda `migrate --force` e `db:seed --force` a cada subida. O seed só age em banco sem clínicas, mas cria usuários com a senha `password` e o `.env.example` traz `APP_DEBUG=true` e chaves fixas. Se essa imagem ou esse entrypoint chegar a um ambiente real, as credenciais de desenvolvimento vão junto. Não há como saber, pelo repositório, qual entrypoint a produção usa | `docker/entrypoint.sh`, `database/seeders/DatabaseSeeder.php`, `database/seeders/ClinicaBemEstarSeeder.php`, `.env.example` | Credencial padrão e migração automática em ambiente real |
| R8 | O `worker` declara `--tries=3 --timeout=60` e o job declara `$tries = 3`, `$timeout = 30` e `$backoff`. Os mesmos parâmetros ficam em dois lugares, com valores diferentes para o tempo limite, e quem mexer em um pode achar que mexeu no comportamento real | `docker-compose.yml`, `app/Jobs/EnviarLembreteAgendamento.php` | Configuração confusa da fila |
| R9 | O health check HTTP (`/health`) só responde `ok`: não testa banco, Redis nem S3. Além disso, o `config/sentry.php` ignora transações em `/up`, e a rota de saúde da aplicação é `/health`, então as chamadas de saúde entram no tracing se ele for ligado | `routes/web.php`, `config/sentry.php` | Saúde "verde" com dependência fora do ar; ruído no Sentry |
| R10 | Sem infraestrutura como código nem configuração de produção no repositório. O que se sabe da produção (banco e Redis gerenciados, duas instâncias, balanceador, worker) vem de mensagens e do postmortem de 2022, e o `docs/ARQUITETURA.md` (2019) descreve uma hospedagem que já mudou | [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md), `docs/ARQUITETURA.md` | Produção não reproduzível nem auditável a partir do repositório |
| R11 | A lista de espera só registra o aviso em log e marca `avisado_em`: nenhum canal de lembrete é usado para avisar o paciente de que o horário abriu | `app/Listeners/AvisarListaEspera.php` | Funcionalidade que parece completa e não notifica ninguém |
| R12 | A busca de pacientes por nome usa `ilike '%termo%'` sem índice adequado; com muitos pacientes por clínica a consulta vira varredura | `app/Http/Controllers/PacienteController.php` | Lentidão em clínicas grandes |
| R13 | Lembrete repetido: o job envia e só depois grava `lembrete_enviado_em`. Se a execução falhar entre as duas etapas, a nova tentativa envia de novo. Aconteceu na tarde de 2024-03-11, com o SMS instável e o worker matando o job antes do fim (relatado no Slack em 2024-03-12); o ajuste de `83763e2` só reduz o risco | `app/Jobs/EnviarLembreteAgendamento.php`, `contexto/slack/arquitetura.md:162-165` (Slack, 2024-03-12) | Paciente recebe o mesmo lembrete mais de uma vez, e a mensagem repetida pode ser cobrada pelo provedor |
| R14 | Nenhuma rota checa `User::papel`: todo usuário do painel, qualquer que seja o papel, vê as notas clínicas na ficha do paciente | `routes/web.php`, `resources/views/pacientes/show.blade.php:43`, `app/Models/User.php` | Dado de saúde visível a quem não precisa dele |

## ADRs vigentes

Estas ADRs descrevem decisões que continuam valendo no HEAD. As ADRs 002 e 003 estão Superseded e por isso não entram aqui; o índice completo, com a linha do tempo e o grafo de relações, está em [docs/adrs/README.md](adrs/README.md).

| ADR | Decisão | Onde aparece neste HLD |
|---|---|---|
| [ADR-001](adrs/ADR-001-monolito-laravel-com-blade-sem-front-separado.md) | Monólito Laravel com telas em Blade, sem front-end separado | 2, 3 |
| [ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | Fila Redis e worker dedicado para os lembretes | 2, 3, 7 |
| [ADR-005](adrs/ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) | SMS via Twilio como canal dos lembretes (emendada pela ADR-014) | 3, 6 |
| [ADR-006](adrs/ADR-006-interface-canal-lembrete-para-os-provedores.md) | Interface `CanalLembrete` para os provedores | 3 |
| [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) | API REST versionada na URL, no mesmo monólito | 2, 6 |
| [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) | Sanctum, um token por dispositivo | 2, 4, 8 |
| [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) | Migração para a AWS | 7, 10 |
| [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com URL pré-assinada | 6, 8 |
| [ADR-011](adrs/ADR-011-sessoes-no-redis.md) | Sessões no Redis | 7 |
| [ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo-com-hash-para-busca.md) | Criptografia de CPF e notas por campo, com hash para busca | 5, 8 |
| [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global | 2, 4, 8 |
| [ADR-014](adrs/ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) | WhatsApp como canal principal, SMS de fallback e opt-in | 3, 6 |
