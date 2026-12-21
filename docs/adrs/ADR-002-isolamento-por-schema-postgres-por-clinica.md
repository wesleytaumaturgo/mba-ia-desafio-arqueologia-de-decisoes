# ADR-002: Isolamento dos dados por schema Postgres por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - Superseded by: [ADR-013: Schema único com `tenant_id` e escopo global, no lugar de um schema por clínica](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)

A [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) declara que depende desta.

O modelo foi encerrado em 2022 (`827b1b7`, "refactor: remove schema por clínica"), pela decisão registrada na ADR-013.

## Contexto

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Na reunião de 2019-04-02, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3). O documento de arquitetura de 2019 repete a origem: "Essa foi a orientação do advogado da empresa" (`docs/ARQUITETURA.md`, seção Banco de dados e clínicas).

## Opções consideradas

1. **Um schema por clínica no mesmo banco Postgres** (`clinica_<slug>`, com as mesmas tabelas em cada um). Escolhida.
2. **Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.** Descartada na ata porque basta uma consulta sem o filtro para mostrar dados de outra clínica; com schemas separados, uma consulta esquecida não enxerga outra clínica.

## Decisão

Cada clínica ganha um schema próprio (`clinica_<slug>`) com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição. A ata registra a decisão como "Decidido" (seção 3).

Implementação nos commits:

- `3b304c1` (2019-05-06, "wip tenancy"), que criou `app/Tenancy/GerenciadorSchemas.php`.
- `7a4da6a` (2019-05-08, "schema por clinica: migrations da clinica separadas e search_path no middleware"), que criou o middleware `app/Http/Middleware/DefinirSchemaTenant.php` e moveu as migrations das tabelas da clínica para `database/migrations/tenant`, incluindo `database/migrations/tenant/2019_04_16_095000_create_pacientes_table.php`.
- `797ec44` (2019-05-10, "comando tenants:migrate"), que criou `app/Console/Commands/TenantsMigrate.php`.
- `47031f4` (2019-05-17, "comando pra criar clinica nova (tenants:criar)").

No Slack, em 2019-05-14, Juliana confirma que "o middleware de clínica tá setando o search_path certinho, testei com dois schemas" e Rafael que o `tenants:migrate` roda tudo de `database/migrations/tenant` em cada schema (`contexto/slack/arquitetura.md`, 2019-05-14 10:07 e 10:09).

Segundo `docs/ARQUITETURA.md`, o schema `public` guarda só o que é comum (a tabela `tenants` e a `users`) e as demais tabelas ficam no schema da clínica.

## Consequências

### Positivas

- Uma consulta que esquece o filtro de clínica não enxerga outra clínica (ata, seção 3).
- Os dados de saúde de uma clínica não ficam na mesma tabela que os de outra (`docs/ARQUITETURA.md`).

### Negativas

- A ata registra, já em 2019, que seria preciso "um jeito de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entrar"; ficou com Rafael. Surgiram daí `tenants:migrate` e `tenants:criar`.
- Regra de convenção que o documento de 2019 registra: toda migration nova de tabela da clínica vai para `database/migrations/tenant`; se for para a pasta normal, a tabela é criada só no `public` e a tela quebra (`docs/ARQUITETURA.md`).
- Efeito que o modelo teve depois, descrito em fonte posterior: em 2022-04-12 o `tenants:migrate` percorreu 380 schemas em sequência e levou cerca de 5h30 (`docs/postmortems/2022-04-12-deploy-travado.md`, seção Causa raiz). O postmortem registra o fato; o que o time decidiu em seguida é matéria da ADR-013, que substitui esta.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827b1b7`.
- Arquivos (todos existem na história da main e foram removidos em 2022): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `database/migrations/tenant/2019_04_16_095000_create_pacientes_table.php`.
- Arquivo no HEAD: `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `contexto/slack/arquitetura.md` (2019-05-14), `docs/postmortems/2022-04-12-deploy-travado.md`.

## Divergências entre fontes

- Nenhuma sobre o motivo desta decisão: ata e `docs/ARQUITETURA.md` coincidem (LGPD, orientação do advogado, consulta sem filtro expondo outra clínica).
- A ata é de 2019-04-02 e os commits da implementação são de maio de 2019 (`3b304c1` a `47031f4`). Adotada a data da ata, que registra a decisão; os commits mostram quando ela foi implementada.

## Needs Input

- Nenhum além do que as fontes já cobrem para 2019. Não há registro de outras alternativas em 2019 além da coluna `clinica_id`. Banco por clínica e Row Level Security aparecem só na ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`), como opções da decisão posterior.
