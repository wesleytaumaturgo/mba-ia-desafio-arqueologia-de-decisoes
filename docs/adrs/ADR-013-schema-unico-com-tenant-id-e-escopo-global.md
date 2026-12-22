# ADR-013: Schema único com `tenant_id` e escopo global, no lugar de um schema por clínica

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - Supersedes: [ADR-002: Isolamento dos dados por schema Postgres por clínica](ADR-002-isolamento-por-schema-postgres-por-clinica.md)
  - Amends: [ADR-008: Autenticação da API com Laravel Sanctum, um token opaco por dispositivo](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md). Só a parte dos tokens no schema da clínica com o header `X-Clinica` deixou de valer; o Sanctum e o token por dispositivo seguem. Fontes: `contexto/atas/2022-05-20-reuniao-tenancy.md:81` ("Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)") e o commit `9356b12`.
  - Depends on: [ADR-012: Criptografia de CPF e notas clínicas por campo, com hash do CPF para a busca](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo-com-hash-para-busca.md)

## Contexto

Em 2022-04-12 a release 2.14 precisou de uma coluna nova, `convenio`, em `agendamentos`. O `php artisan tenants:migrate` passou pelos 380 schemas em sequência e levou cerca de 5h30; enquanto isso o código novo já estava no ar e as clínicas cujos schemas ainda não tinham a coluna receberam erro 500 no painel e no app do paciente (`docs/postmortems/2022-04-12-deploy-travado.md`, seções Resumo e Impacto). Uma das ações do postmortem, de 2022-04-14, foi "Avaliar o modelo de multi-tenancy", com Rafael Lima como responsável e prazo em 2022-05-20.

A reunião de 2022-05-20 (call, 10h às 12h15, com Rafael, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira) existiu para cumprir essa ação. Rafael fixou os dois problemas que qualquer opção precisava resolver: (1) o tempo de migration cresce com o número de clínicas (380 em maio de 2022, previsão comercial de mais de 600 até o fim de 2023); (2) durante o deploy há um estado misto, com parte das clínicas no schema novo e parte no antigo (`contexto/atas/2022-05-20-reuniao-tenancy.md`, seção Contexto). Também foi lido o e-mail da DPO de 2022-05-03 (ADR-012).

## Opções consideradas

Todas da ata de 2022-05-20, seção "Opções avaliadas":

1. **(a) Manter um schema por clínica, com as migrations em paralelo por schema.** Protótipo de Juliana: um job por schema; em teste com cópia do banco, 8 processos em paralelo levariam de 5h30 para perto de 50 minutos. Descartada: só reduz o tempo, não muda a natureza do problema; o tempo continua crescendo com o número de clínicas, o estado misto continua (por menos tempo) e o paralelismo é limitado pela carga que o banco aguenta no horário de uso; Thiago lembrou que índices em tabelas grandes, em paralelo, podem derrubar o desempenho para todos.
2. **(b) Um banco por clínica.** Levantada por Thiago "por completude". Descartada: piora a migração (380 bancos, cada um com conexão própria) e a gestão de conexões, e "o limite de conexões do RDS já é uma preocupação hoje".
3. **(c) Schema único com Row Level Security (RLS) do Postgres.** Trazida por Beatriz. Descartada por dois motivos: o RLS exige setar uma variável de sessão com a clínica a cada request ou transação e limpá-la, e com conexões reaproveitadas uma requisição poderia herdar a variável da anterior e ver dados de outra clínica (os jobs do worker teriam o mesmo cuidado); e ninguém do time dominava RLS, cujos erros são difíceis de perceber em testes. Rafael registrou que a ideia "não é ruim em si" e pode ser revisitada se o time ganhar experiência, mas não como base da mudança.
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta de Rafael e Marcos. Escolhida.

## Decisão

Opção (d), nos termos da ata:

- todas as tabelas de clínica passam a ter `tenant_id`;
- uma trait nos models, `BelongsToTenant`, aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação;
- um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual da requisição; os jobs carregariam o `tenant_id` no payload;
- o `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal.

A ata liga a escolha ao problema: a migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto. Condição: a unificação só começa depois de a criptografia de campos pedida pela DPO estar em produção (ADR-012). A ata distribui os responsáveis e prazos (trait e middleware em 2022-06-10; comando de cópia dos dados em 2022-06-14; ensaio em cópia de produção em 2022-06-17; janela em produção "sábado, fora do horário comercial", previsão para o fim de junho).

Implementação nos commits:

- `396964c` (2022-06-07, "feat: escopo global de tenant nos models"): cria `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` e `app/Tenancy/TenantContext.php`.
- `e75b0d0` (2022-06-08, "feat: middleware IdentificarTenant"): cria `app/Http/Middleware/IdentificarTenant.php`.
- `08fab1a` (2022-06-09, "feat: tabelas da clínica no schema public com tenant_id"): move as migrations das tabelas da clínica e cria `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- `f60eb60` (2022-06-14, "chore: comando para copiar os dados dos schemas"): cria `app/Console/Commands/UnificarSchemas.php`.
- `f61f605` (2022-06-21, "test: isolamento entre clínicas"): cria `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- `827b1b7` (2022-06-28, "refactor: remove schema por clínica"): remove `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `app/Tenancy/GerenciadorSchemas.php` e `app/Http/Middleware/DefinirSchemaTenant.php`.
- `9356b12` (2022-07-12, "fix(api): tenant identificado pelo dono do token"): remove o middleware `IdentificarTenantPorCabecalho`; na API o tenant passa a vir do dono do token.
- `d7a7363` (2022-08-09, "chore: remove comandos de migração já executados"): remove `app/Console/Commands/UnificarSchemas.php`, já executado.

No Slack, em 2022-06-27 (segunda-feira) 09:10, Thiago: "janela de sábado concluída, contagens batendo em todas as tabelas" (`contexto/slack/arquitetura.md`). No HEAD, `IdentificarTenant` busca o tenant do usuário logado, `TenantScope` filtra por `tenant_id` quando há tenant ativo, e `app/Console/Commands/EnfileirarLembretes.php` filtra por `tenant_id`.

## Consequências

### Positivas

- A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto: "ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém" (ata). O motivo da decisão era esse; o `tenants:migrate` saiu do código (`827b1b7`).
- Testes de isolamento entre clínicas entraram na suíte (`f61f605`), como a ata e a DPO pediram.
- Efeito colateral que Thiago citou na reunião: com um schema só, o número de conexões e o volume de metadados caem, e "provavelmente dá para usar uma instância de RDS menor". A ata diz que **não foi motivo da escolha** (ver Divergências). Em 2023-10-17, Thiago confirmou no Slack que "a conta caiu bastante depois disso" (`contexto/slack/geral.md`, 15:04), sem números.

### Negativas

- A separação física entre clínicas deixa de existir, o que "aumenta o peso dos dados sensíveis em texto claro"; a ata trata isso com a condição da criptografia (ADR-012).
- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A ata registra a mitigação combinada: testes de isolamento e revisão obrigatória de qualquer uso desses recursos.
- Foi preciso um comando de cópia dos dados de todos os schemas para o schema único, com conferência de contagem por tabela, e uma janela de migração em produção num sábado (ata; `f60eb60`; Slack 2022-06-27).
- A decisão de 2021 de guardar os tokens da API no schema da clínica, com o header `X-Clinica` (ADR-008), deixou de valer: o tenant passou a ser o do dono do token (`9356b12`).

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`.
- Arquivos no HEAD: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/EnfileirarLembretes.php`. Removidos na história da main: `app/Console/Commands/UnificarSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Tenancy/GerenciadorSchemas.php`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md` (Resumo, Causa raiz, Ações), `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2023-10-17).

## Divergências entre fontes

- **Motivo da unificação.** A ata diz que o motivo é o deploy (tempo de migration crescente e estado misto) e registra que Rafael pediu para não vender a mudança como economia. No Slack de 2023-10-17, Helena Duarte diz que "a unificação do banco foi pra economizar no RDS", e Thiago confirma que a conta caiu. Adotada a ata: só ela diz que a economia não foi o motivo e lista os participantes da decisão. O postmortem (2022-04-14) é anterior à decisão: mostra o problema do deploy e nada diz de economia. O Slack de 2023 descreve um efeito, e quem o confirmou, Thiago, é quem o chamou de efeito colateral na reunião.
- **Data.** A decisão é da ata (2022-05-20); os commits de implementação são de 2022-06-07 a 2022-08-09. Adotada a data da ata, que registra a escolha.
- **Jobs com `tenant_id` no payload.** A ata prevê que "os jobs carregam o `tenant_id` no payload". No HEAD, o job `app/Jobs/EnviarLembreteAgendamento.php` recebe só `agendamentoId` no construtor e carrega o tenant pela relação do agendamento. Adotado o código para o estado atual; a ata registra a intenção de 2022.
- **Dia da janela.** A ata marca a janela para um sábado, com previsão para o fim de junho; o Slack de segunda-feira 2022-06-27 diz "janela de sábado concluída", e `827b1b7` é de 2022-06-28. O sábado anterior ao Slack é 2022-06-25 pelo calendário, mas nenhuma fonte registra o dia; é inferência.

## Needs Input

- A data real da janela de migração (ver Divergências), o resultado do ensaio em cópia de produção e o tempo medido (responsável: Thiago, prazo 2022-06-17) e as contagens por tabela. O Slack diz só "contagens batendo em todas as tabelas".
- Como ficou a revisão dos usos de `withoutGlobalScopes` e `DB::table` pedida na ata. Nenhuma fonte registra o resultado. Fato do HEAD, sem leitura sobre ele: `withoutGlobalScopes` não aparece em `app/` (aparece em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) e `DB::table` aparece em `app/Console/Commands/CriptografarDadosPacientes.php`.
- Se o plano de volta pedido para a janela existiu e se a DPO foi avisada para atualizar o RIPD ("Avisar a Paula", após a data definida).
