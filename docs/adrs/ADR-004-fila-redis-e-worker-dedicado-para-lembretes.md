# ADR-004: Fila Redis e worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - Supersedes: [ADR-003: Envio síncrono dos lembretes dentro do comando agendado](ADR-003-envio-sincrono-dos-lembretes-no-comando-agendado.md)

A [ADR-011](ADR-011-sessoes-no-redis.md) declara que depende desta.

## Contexto

Em 2020-02-11, a Clínica Movimento reclamou de lembretes duplicados ou triplicados. Marcos Teixeira achou no log que o `lembretes:enviar` das 18h levou 14 minutos para rodar; com o cron a cada 10 minutos, duas execuções pegavam os mesmos agendamentos. Juliana Prado explicou que o envio era síncrono, com uma conexão SMTP por e-mail, e que o SMTP da VPS ficava lento à tarde (`contexto/slack/arquitetura.md`, 2020-02-11 09:14 a 09:22). Rafael Lima decidiu tirar o envio de dentro do comando, com `withoutOverlapping` entrando junto, e Marcos sugeriu fila; Rafael respondeu "provavelmente. amanhã a gente fecha" (09:33 a 09:36).

## Opções consideradas

Marcos listou os drivers de fila em 2020-02-12 10:10: database, redis e sqs.

1. **Driver `database`.** Marcos: o mais fácil, sem subir nada novo, só a tabela `jobs`. Descartado por Rafael: o worker faz polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, "que já fica apertado na VPS de tarde"; e havia a dúvida de em qual schema a tabela ficaria (Slack, 10:15 e 10:16).
2. **Amazon SQS.** Juliana: "seria legal mas a gente nem tá na aws". Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (10:18 e 10:19).
3. **Redis com worker dedicado.** Escolhida. Marcos: subir um contêiner de Redis na VPS e rodar o worker num contêiner separado; Juliana: "redis eu topo, é leve" (10:21 e 10:23).

`withoutOverlapping` isolado, como paliativo, foi avaliado na véspera e não resolvia o tempo, só a duplicação (2020-02-11 09:30 e 09:31); ficou como complemento da fila, não como alternativa.

## Decisão

"Fechado: redis + worker dedicado" (Rafael, 2020-02-12 10:25). O comando agendado passa a se chamar `lembretes:enfileirar`, só seleciona o que tem de sair e despacha um job por lembrete. O job é `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` porque "vai ter outras coisas lá" (10:25 e 10:26). Juliana pediu uma trava para não despachar o mesmo lembrete duas vezes se o worker atrasasse, e Marcos propôs um lock no cache por agendamento (10:28 e 10:29).

Implementação:

- `e4cf1d5` (2020-02-12, "redis e worker no docker-compose"): Redis e worker no `docker-compose.yml`, mais `scripts/supervisor/horalis-worker.conf` e ajustes em `scripts/deploy.sh`.
- `2fb26b9` (2020-02-13, "job de envio do lembrete"): cria `app/Jobs/EnviarLembreteAgendamento.php`.
- `d79772d` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar"): cria `app/Console/Commands/EnfileirarLembretes.php` e remove o comando antigo.
- `8142e75` (2020-02-27, "evita lembrete duplicado na fila"): o lock no cache por agendamento, via `Cache::add`.

No HEAD o agendamento está em `app/Console/Kernel.php` (`lembretes:enfileirar`, a cada 10 minutos, com `withoutOverlapping`), o job usa a fila `notificacoes` e o `docker-compose.yml` tem os serviços `redis` e `worker` (`php artisan queue:work redis --queue=notificacoes,default`).

## Consequências

### Positivas

- Em 2020-02-17 Marcos anunciou "fila no ar", com o worker no contêiner `worker` e o supervisor reiniciando-o se cair; Juliana: "o enfileirar tá rodando em 3 segundos agora" (11:20). Em 2020-02-18, "nenhuma reclamação de duplicado desde ontem" (Slack, 09:05).
- A fila `notificacoes` e o worker já existiam quando outros canais foram adicionados (ADR-005 e ADR-006).

### Negativas

- Dois componentes novos para operar: o Redis e o worker, com o supervisor para reiniciá-lo (`e4cf1d5`).
- Foi preciso uma trava própria contra lembrete repetido, o lock no cache de `8142e75`, feito dez dias depois da fila.

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`.
- Arquivos no HEAD: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `docker-compose.yml`. Removido na história da main: `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18).

## Divergências entre fontes

- Nenhuma sobre o motivo. A decisão aparece só no Slack e nos commits, e os dois coincidem.
- `docs/ARQUITETURA.md` ainda descreve o envio síncrono. O Slack e o código de 2020 prevalecem; ver a divergência equivalente na ADR-003.

## Needs Input

- Rafael disse em 2020-02-12 que, se a empresa fosse para a AWS, a escolha de fila seria revista. A migração para a AWS aconteceu em 2021 (ADR-009), e o HEAD segue com `queue:work redis`. Nenhuma fonte registra se a revisão foi feita; falta saber se houve reavaliação do SQS depois da migração.
- Não há registro de como o supervisor ficava em relação ao contêiner do worker (dentro dele ou no host); a fonte diz só "worker rodando no container `worker`, com supervisor reiniciando se cair".
