# ADR-007: API REST versionada na URL (`/api/v1`) dentro do mesmo monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - Depends on: [ADR-001: Monólito Laravel com telas em Blade, sem front-end separado](ADR-001-monolito-laravel-com-blade-sem-front-separado.md). Fonte: `contexto/slack/arquitetura.md:82` ("a api mora no mesmo monolito, em routes/api.php").

A [ADR-008](ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md) declara que depende desta.

## Contexto

Em 2021-02-17, Rafael Lima e Beatriz Nogueira fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz precisaria de uma API, e, como ela mesma lembrou, "hoje tudo é Blade" (`contexto/slack/arquitetura.md`, 2021-02-17 10:00 a 10:02). Em 2019, o app do paciente estava fora do MVP (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1) e o documento de arquitetura previa, nos "Próximos passos", "App do paciente em React Native, consumindo uma API GraphQL" (`docs/ARQUITETURA.md`).

## Opções consideradas

Sobre onde a API mora:

1. **No mesmo monólito, em `routes/api.php`.** Escolhida por Rafael (10:03: "a api mora no mesmo monolito"). É coerente com a ADR-001.

Sobre o formato e a versão:

2. **REST com a versão na URL (`/api/v1/...`).** Proposta por Beatriz (10:10). Motivo: app de loja não dá para forçar atualização, e "tem paciente que vai ficar meses com a versão velha instalada"; por isso não se pode quebrar contrato, e, se mudar muito, "vira /api/v2 e a v1 continua viva até o pessoal atualizar" (10:10 e 10:11). Escolhida.
3. **Versão no header.** Marcos Teixeira: "não seria mais 'correto'?". Beatriz admitiu que até seria, mas "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (10:13 e 10:15). Descartada.
4. **GraphQL.** Prevista em `docs/ARQUITETURA.md` (2019) como "Próximos passos". Não aparece na conversa de 2021 nem no código. Ver Divergências.

## Decisão

REST, com a versão na URL (`/api/v1`), no mesmo monólito, em `routes/api.php`. Rafael: "vai de URL. simples" (10:16), e fechou junto com a autenticação da ADR-008: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (10:30).

Implementação nos commits:

- `e75f608` (2021-03-04, "feat(api): login do paciente por token"), em que `routes/api.php` ganha o grupo `Route::prefix('v1')`.
- `c1f87bc` (2021-03-09, horários livres do profissional), `5d1b376` (2021-03-11, agendamentos do paciente) e `b267361` (2021-03-17, cancelamento pelo app).
- `4f09b9c` (2021-03-23, "test(api): endpoints da v1").

Em 2021-03-24 Beatriz anunciou: "/api/v1 em produção. app enviado pras lojas, esperando revisão da apple" (10:05). No HEAD, todas as rotas estão sob `Route::prefix('v1')` em `routes/api.php`, com controllers em `app/Http/Controllers/Api/V1/`.

## Consequências

### Positivas

- Em 2023-08-01, Beatriz registrou: "o app 3.0 continua usando /api/v1, não precisou de v2" (`contexto/slack/arquitetura.md`, 14:30).
- A versão aparece na URL e, portanto, no log (motivo dado por Beatriz).
- A API evoluiu dentro da v1 sem versão nova: por exemplo, o reagendamento pelo app (`09c6423`, 2024-01-16, "feat(api): reagendamento pelo app").

### Negativas

- Não se pode quebrar o contrato da v1 enquanto houver versão antiga do app instalada (o motivo da decisão, nas palavras de Beatriz).

## Evidências

- Commits: `e75f608`, `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `09c6423`.
- Arquivos no HEAD: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01).

## Divergências entre fontes

- **GraphQL × REST.** `docs/ARQUITETURA.md` (2019) previa a API do app em GraphQL. A conversa de 2021 decide REST, e o código é REST (`routes/api.php`). Uma busca por "graphql" na história (`git log --all -i -G graphql`) só encontra o commit do documento, `fd9a487` (2019-06-14), além dos commits desta própria reconstrução. Adotados o Slack e o código: o plano de 2019 não foi executado.
- **Data de produção.** Os commits da v1 são de 2021-03-02 a 2021-03-23 e o anúncio de produção é de 2021-03-24; adotada a data da conversa (2021-02-17), que registra a decisão.

## Needs Input

- Não há registro de por que o GraphQL de `docs/ARQUITETURA.md` foi abandonado; a conversa de 2021 não o menciona.
