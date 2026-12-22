# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:** nenhuma. A [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e a [ADR-011](ADR-011-sessoes-no-redis.md) declaram que dependem desta.

> A data é a do único registro da decisão: o aviso de conclusão da migração, em 2021-06-07. Nenhuma fonte diz quando a decisão foi tomada. Ver Needs Input.

## Contexto

Em 2019, a produção rodava "numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor", com deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`, seção Infraestrutura). A ata de 2019 registra que a VPS era contratada por Rafael Lima, que cuidava do servidor e dos backups (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2). Em 2020-02-12, ao discutir a fila, Rafael disse que não abriria conta na AWS só para ter fila e que, "se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md`, 10:19).

O motivo da migração não aparece em nenhuma fonte.

## Opções consideradas

Nenhuma alternativa foi registrada. As fontes não trazem comparação com outro provedor, com a permanência na VPS ou com outro desenho de hospedagem. Ver Needs Input.

## Decisão

Mover a produção da VPS para a AWS. Rafael registrou em 2021-06-07 09:35: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`). A "sexta" corresponde a 2021-06-04 pelo calendário; a mensagem não traz a data.

O desenho que as fontes descrevem para essa infraestrutura (postmortem de 2022, seção Contexto da infraestrutura): Postgres gerenciado (RDS), Redis gerenciado (ElastiCache) para fila e sessões, duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (`docs/postmortems/2022-04-12-deploy-travado.md`). A segunda instância é posterior à migração: Thiago Fonseca a subiu em 2021-08-09 ("subi ontem no fim do dia a segunda instância da aplicação atrás do balanceador", Slack, 2021-08-10 09:12).

Evidências no código, da época da migração:

- `69b2887` (2021-05-11, "chore: configuração para rodar atrás do load balancer"): `TrustProxies` passa a confiar nos proxies (`app/Http/Middleware/TrustProxies.php`, `$proxies = '*'`) e `LOG_CHANNEL` passa de `daily` para `stderr` no `.env.example`. Essa confiança não vale mais no HEAD: o commit `40d1dc9` (2023-07-11, "chore: upgrade para laravel 10 e php 8.2") voltou a propriedade para `protected $proxies;`, sem valor. As fontes não registram o motivo da reversão.
- `cad4e26` (2021-06-08, "chore: remove script de deploy da vps"): remove `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
- `d93c79b` (2021-06-15, "feat(infra): scheduler em contêiner próprio"): o `schedule:work` ganha um serviço próprio no `docker-compose.yml`. **Ligação com a migração: inferência.** O commit não tem corpo e nenhuma fonte o liga à AWS; só a data, posterior à migração, sugere a relação.
- `3f8c39d` (2021-06-22, "feat: rota de health check"): cria a rota de health check em `routes/web.php` e `tests/Feature/HealthTest.php`. **Ligação com a migração: inferência.** O commit não tem corpo e nenhuma fonte o liga à AWS; só a data, posterior à migração, sugere a relação.

## Consequências

### Positivas

- A aplicação passou a rodar em mais de uma instância atrás de um balanceador: a segunda instância entrou em 2021-08-09 (Slack, 2021-08-10 09:12) e, depois dos ajustes da ADR-010 e da ADR-011, voltou ao balanceador em 2021-08-18 (08:50). O que as fontes ligam a isso é o commit `69b2887` (2021-05-11), que prepara a aplicação para rodar atrás de um balanceador; nenhuma fonte diz que as várias instâncias eram o objetivo da migração, e atribuí-las à AWS é inferência.
- O banco e o Redis passaram a ser serviços gerenciados (RDS e ElastiCache), segundo a mensagem de 2021-06-07. O RDS ainda aparece em 2024, na atualização agendada com cerca de 10 minutos de indisponibilidade (Slack, 2024-02-07 09:40).

### Negativas

- Em 2021-08-10, um dia depois da segunda instância, o anexo "sumiu" e usuários foram deslogados (Slack, ADR-010 e ADR-011). A coincidência de datas aponta para o que estava em disco local, mas ligar a quebra à migração para a AWS é inferência; as fontes só ligam os dois problemas à segunda instância.
- O deploy da VPS (`scripts/deploy.sh`) deixou de existir no repositório. As fontes mencionam "a pipeline" de deploy em 2022 (postmortem), mas não há infraestrutura como código nem configuração de produção no repositório.
- O `docs/ARQUITETURA.md` (2019) continua descrevendo a VPS e não foi atualizado; ver Divergências.

## Evidências

- Commits: `69b2887`, `cad4e26`, `d93c79b`, `3f8c39d`.
- Arquivos no HEAD: `app/Http/Middleware/TrustProxies.php` (existe, mas sem o `$proxies = '*'` de `69b2887`: revertido em `40d1dc9`), `routes/web.php`, `tests/Feature/HealthTest.php`, `docker-compose.yml`, `docs/ARQUITETURA.md`. Removido na história da main: `scripts/deploy.sh`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10 e 2024-02-07), `docs/postmortems/2022-04-12-deploy-travado.md`.

## Divergências entre fontes

- **Estado da infraestrutura.** `docs/ARQUITETURA.md` (julho de 2019) descreve uma única VPS e o deploy por `scripts/deploy.sh`. O Slack de 2021-06-07, o postmortem de 2022 e o histórico (`cad4e26`) mostram a AWS. Adotados o Slack, o postmortem e os commits; o documento vale só como rastro de 2019.
- **Data.** O primeiro commit voltado ao balanceador (`69b2887`) é de 2021-05-11, quase um mês antes do aviso de conclusão (2021-06-07), e os commits `cad4e26` e seguintes são posteriores. Adotada a data do único registro explícito da migração (2021-06-07). Não é possível reconciliar com uma data de decisão, que não existe nas fontes.

## Needs Input

- **Por que sair da VPS.** Nenhuma fonte dá o motivo.
- **Por que a AWS e não outro provedor**, e quais alternativas foram avaliadas.
- **Quando a decisão foi tomada.** Só existe o aviso de conclusão (2021-06-07), sem a conversa anterior. Ficaram de fora do export as calls e DMs (`contexto/LEIA-ME.md`).
- **Custo.** Nenhuma fonte traz o custo da VPS ou da AWS.
- Se a migração tinha a meta de rodar várias instâncias, e se a quebra de 2021-08-10 decorre dela: as fontes só registram a segunda instância e os dois sintomas em 2021-08-10.
- Se o balanceador já existia na data da migração: a mensagem de 2021-08-10 fala em "a segunda instância da aplicação atrás do balanceador", o que sugere um balanceador anterior, mas a conclusão de 2021-06-07 não o menciona.
