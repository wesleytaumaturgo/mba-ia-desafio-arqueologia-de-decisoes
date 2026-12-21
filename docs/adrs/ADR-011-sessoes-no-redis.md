# ADR-011: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - Depends on: [ADR-004: Fila Redis e worker dedicado para os lembretes](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md). Fonte: `contexto/slack/arquitetura.md:126` ("usa a conexão que já existe"), a conexão Redis da fila.
  - Depends on: [ADR-009: Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md). Fonte: `contexto/slack/arquitetura.md:122` ("a sessão vai pro Redis, que a gente já tem no ElastiCache"); o ElastiCache vem da migração (`contexto/slack/arquitetura.md:105`).
  - Relates to: [ADR-010: Anexos no S3 com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`), conforme `docs/ARQUITETURA.md` (seção Autenticação). Em 2021-08-10, com a segunda instância da aplicação atrás do balanceador, Thiago Fonseca ligou a reclamação do dia "gente sendo deslogada do nada" ao mesmo problema dos anexos. Juliana Prado confirmou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (`contexto/slack/arquitetura.md`, 2021-08-10 10:46 e 10:47). Rafael Lima mandou tirar a segunda instância por enquanto (10:50).

## Opções consideradas

1. **Voltar a uma única instância.** Contenção imediata, "até resolver" (10:51). Não foi a decisão: as duas instâncias voltaram em 2021-08-18.
2. **Sessão no Redis, que já existia no ElastiCache.** Escolhida.

As fontes não trazem outra alternativa discutida (por exemplo, sessão no banco ou afinidade de instância no balanceador). Ver Needs Input.

## Decisão

"E no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (Rafael, 2021-08-10 11:06). Rafael detalhou: "sessão é só `SESSION_DRIVER=redis`, usa a conexão que já existe" (11:13).

Implementação em `4e96d46` (2021-08-17, "feat: sessões no redis"): troca o padrão de `SESSION_DRIVER` de `file` para `redis` em `config/session.php` e no `.env.example`. No mesmo commit, o `CACHE_DRIVER` padrão também passou de `file` para `redis` (`config/cache.php` e `.env.example`). No HEAD, `config/session.php` traz `'driver' => env('SESSION_DRIVER', 'redis')`.

## Consequências

### Positivas

- Em 2021-08-18, Thiago informou "sessão no redis, duas instâncias de volta no balanceador" (08:50), e Marcos Teixeira testou upload e download alternando de instância, "tudo ok" (10:02).
- Nenhuma conexão nova: usa a que já existia para a fila (Rafael, 11:13).

### Negativas

- As fontes não registram consequência negativa desta decisão.

## Evidências

- Commits: `4e96d46`.
- Arquivos no HEAD: `config/session.php`, `config/cache.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18).

## Divergências entre fontes

- **Sessão em arquivo.** `docs/ARQUITETURA.md` (2019) diz que a sessão é a padrão do Laravel, em arquivo. O Slack de 2021 e `4e96d46` mostram a troca para o Redis, e `config/session.php` no HEAD tem `redis` como padrão. Adotados o Slack e o código; o documento descreve o estado anterior.
- **Data.** A decisão é de 2021-08-10 (Slack) e o commit é de 2021-08-17, uma semana depois. Adotada a data da conversa, que registra a decisão; o commit é evidência da implementação. O Slack de 2021-08-13 15:20 fala de um deploy "segunda cedo", mas não diz que a segunda é a data do deploy da sessão; o histórico não traz data de deploy.

## Needs Input

- O commit `4e96d46` também trocou o cache padrão de `file` para `redis`, e a conversa de 2021-08-10 fala só de sessão. Falta saber o motivo da troca do cache.
- Não há registro de outras alternativas avaliadas para compartilhar a sessão entre as instâncias.
