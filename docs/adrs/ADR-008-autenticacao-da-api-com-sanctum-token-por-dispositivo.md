# ADR-008: Autenticação da API com Laravel Sanctum, um token opaco por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - Depends on: [ADR-007: API REST versionada na URL (`/api/v1`) dentro do mesmo monólito](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md)
  - Depends on: [ADR-002: Isolamento dos dados por schema Postgres por clínica](ADR-002-isolamento-por-schema-postgres-por-clinica.md). Fonte: `contexto/slack/arquitetura.md:95` ("no schema da clínica. o app manda o slug da clínica no login e no header X-Clinica, e o middleware ajusta o search_path antes do sanctum"): a tabela de tokens ficava no schema da clínica.
  - Amended by: [ADR-013: Schema único com `tenant_id` e escopo global, no lugar de um schema por clínica](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md). A parte dos tokens no schema da clínica com o header `X-Clinica` deixou de valer. Fontes: `contexto/atas/2022-05-20-reuniao-tenancy.md:81` e o commit `9356b12`.

## Contexto

A API do app do paciente (ADR-007) precisava de autenticação própria: até então o sistema só tinha login por e-mail e senha para a equipe da clínica, com sessão em arquivo (`docs/ARQUITETURA.md`, seção Autenticação). Na conversa de 2021-02-17, Beatriz Nogueira trouxe a proposta de JWT com tymon/jwt-auth, "que eu usava no meu emprego anterior" (`contexto/slack/arquitetura.md`, 10:20).

## Opções consideradas

1. **JWT com tymon/jwt-auth.** Proposta de Beatriz. Juliana Prado: "jwt stateless é chato de revogar. paciente perde o celular, clínica bloqueia o paciente, como derruba o token?". Beatriz sugeriu blacklist no cache ou token curto com refresh (10:24 e 10:25). Descartada por Rafael Lima: "aí a gente reinventa sessão em cima de jwt" (10:27).
2. **Laravel Sanctum, com token opaco guardado no banco.** Escolhida. Rafael: "revogar é apagar a linha". Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro. topo Sanctum" (10:27 e 10:28).

## Decisão

"Fechado: REST, /api/v1, Sanctum com um token por dispositivo" (Rafael, 2021-02-17 10:30). Na decisão de 2021, a tabela `personal_access_tokens` ficava no schema da clínica: como o paciente fazia login antes de o sistema saber a clínica, o app mandava o slug da clínica no login e no header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (Rafael, 2021-02-18 15:20, em resposta à pergunta de Beatriz às 15:12). Esse arranjo acabou em `9356b12` (ADR-013).

Implementação nos commits:

- `4381c6b` (2021-03-02, "feat(api): instala sanctum"): laravel/sanctum, `config/sanctum.php`, a migration da tabela de tokens em `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`, e a rota passa de `auth:api` para `auth:sanctum`.
- `e75f608` (2021-03-04, "feat(api): login do paciente por token"): cria `app/Http/Controllers/Api/V1/AuthController.php` e altera `app/Http/Middleware/DefinirSchemaTenant.php`, que passa a achar a clínica pelo header `X-Clinica` quando não há usuário autenticado.

No HEAD, laravel/sanctum está no `composer.json` e a rota de login está em `routes/api.php` (`POST /api/v1/auth/token`). O app identifica o dispositivo pelo campo `dispositivo` do login: `app/Http/Controllers/Api/V1/AuthController.php:21` aceita o campo (opcional, texto de até 100 caracteres) e a linha 36 cria o token com `createToken($dados['dispositivo'] ?? 'app')`, ou seja, o nome do token é o do dispositivo e, sem o campo, vale `app`.

## Consequências

### Positivas

- Revogar um token é apagar a linha no banco (Rafael). Juliana levantou o caso da clínica que bloqueia um paciente; no HEAD não há rota nem tela que faça essa revogação.
- Uma dependência de terceiro a menos (Beatriz).
- O Sanctum segue no HEAD. `40d1dc9` acrescentou a coluna `expires_at`, anulável, no upgrade para o Laravel 10; nenhum código a preenche e `sanctum.expiration` é `null`, então os tokens não expiram no HEAD. A migration é `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`, de 2023-07-11.

### Negativas

- O login dependia de o app informar a clínica (slug e header `X-Clinica`) antes de o sistema saber quem era o paciente (Slack, 2021-02-18 15:12 e 15:20), porque os tokens ficavam no schema da clínica (ADR-002). O uso do header acabou em `9356b12` (ADR-013); o slug continua sendo pedido no `POST /api/v1/auth/token`.

## Evidências

- Commits: `4381c6b`, `e75f608`, `40d1dc9`.
- Arquivos no HEAD: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `composer.json`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`. Removido na história da main: `app/Http/Middleware/DefinirSchemaTenant.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).

## Divergências entre fontes

- **Onde ficam os tokens.** O Slack de 2021-02-18 diz que a tabela fica no schema da clínica, com o header `X-Clinica`. O HEAD não usa mais isso: `9356b12` (2022-07-12, "fix(api): tenant identificado pelo dono do token") removeu o middleware `IdentificarTenantPorCabecalho` e o tenant passa a ser identificado pelo dono do token. Adotado o Slack para a decisão de 2021, que vale para 2021; a mudança de 2022 vem do fim do schema por clínica e fica registrada na [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md).

## Needs Input

- Por que os tokens não têm validade. Nenhuma fonte registra o motivo nem uma política de expiração.
- Por que a coluna `expires_at` entrou em 2023 sem código que a preencha. Nenhuma fonte diz.
