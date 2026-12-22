# Arqueologia de Decisões da Horalis: como a IA foi conduzida

Este repositório é a entrega do desafio "Arqueologia de Decisões": reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões arquiteturais da Horalis (SaaS de agendamento para clínicas, monólito PHP 8.2 com Laravel 10, no ar desde 2019, com histórico até 2025) e o retrato da arquitetura de hoje, sem inventar nada.

O enunciado original continua disponível no histórico, no commit `683762f`: `git show 683762f:README.md`.

Este README conta **como o trabalho foi feito**. O conteúdo da reconstrução está nos arquivos listados no [mapa de leitura](#mapa-de-leitura-da-entrega).

## Regra que guiou o trabalho

O histórico do git prova o que mudou e quando, mas não diz por quê. Os rastros dizem por quê, mas são incompletos e às vezes discordam. A IA preenche lacuna com o que soa razoável. Por isso a regra foi: **nada entra num documento sem uma fonte que se possa conferir**. Na prática:

- todo hash citado foi conferido com `git cat-file -e` antes de entrar no texto, e todo caminho com `git ls-files` (HEAD) ou `git log --all -- <caminho>` (história);
- o que nenhuma fonte responde fica como **Needs Input**, dizendo o que falta saber (por exemplo, o motivo da ida da VPS para a AWS não existe em fonte nenhuma, e a [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md) diz isso em vez de inventar um);
- onde as fontes divergem, a ADR registra a divergência e diz qual fonte adotou e por quê (a [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) faz isso com o motivo da unificação do banco: a ata de 2022 diz que foi o deploy; um Slack de 2023 diz que foi economia no RDS. Só a ata diz que a economia não foi o motivo e lista os participantes; o postmortem de 2022, anterior à decisão, mostra o problema do deploy e nada diz de economia);
- riscos e problemas vistos no sistema vão só para o HLD, nunca para as ADRs, e uma ADR nunca traz decisão nova nem opinião sobre as antigas.

## Ferramentas de IA e o papel de cada uma

**Claude Code** (modelos Claude, da Anthropic), rodando em modo não interativo (`claude -p`), foi a única ferramenta de IA, usada em três papéis:

| Papel | O que fez |
|---|---|
| Agente redator | Lê as fontes e escreve os documentos, só dentro dos arquivos permitidos para cada rodada. |
| Agente revisor | Revisa cada entrega contra os critérios de aceite e as fontes antes de ela ir para a pessoa. |
| Agente de QA | Roda as conferências e escreve um relatório de evidência por critério. |

Além desses três, houve **auditorias independentes**: uma sessão separada do Claude Code, que não viu as conclusões anteriores, releu as entregas contra as fontes.

A **pessoa que conduziu** o trabalho decidiu o que investigar, escreveu os pedidos, leu cada entrega e aprovou ou devolveu com o motivo. Nenhum agente aprova sozinho.

Ferramentas sem IA, usadas para conferir o que a IA afirmou:

| Ferramenta | Para que serviu |
|---|---|
| **git** | Fonte primária e árbitro: `git log`, `git show`, `git cat-file -e` (o hash existe), `git log -S` e `-G` (quando um termo entrou ou saiu), `git ls-files` (o caminho existe no HEAD). |
| **PlantUML com a biblioteca C4** | `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` para saber se compila, e `-tpng` para gerar o PNG e ver o desenho. |
| **Mermaid** | Parse do bloco do índice e renderização num navegador headless, para ver o desenho e comparar as setas com os metadados das ADRs. |
| **Script próprio de conferência** | Confere hashes, caminhos, metadados das ADRs, as relações entre elas e o Mermaid do índice. |

Um orquestrador próprio, programa sem IA, dispara as sessões `claude -p`, distribui as etapas e roda as conferências. O orquestrador e o script de conferência não acompanham o repositório.

Limites do que se sabe aqui: o repositório não guarda a conversa completa de cada rodada. Dois pedidos reais aparecem na seção [Prompts](#prompts); o restante do que está contado vem dos commits e dos textos de entrega. Quem clona confere o que o repositório traz: hashes, caminhos e os `.puml`.

## Ordem da investigação

A ordem é a do trabalho, um commit por etapa, todos por cima da base, sem rebase, squash nem amend. Cada etapa é identificada pelo hash do commit (`git log --oneline -- <arquivo>` mostra o assunto); só a última etapa fica sem hash, porque um commit não cita o próprio hash:

1. **Inventário das fontes e mapa de candidatos, `7709e60`.** Leitura nesta ordem: `contexto/LEIA-ME.md` (diz o que se perdeu), `docs/ARQUITETURA.md` (2019), `docs/postmortems/2022-04-12-deploy-travado.md`, as duas atas, o e-mail da DPO, os dois canais do Slack, o `git log` completo e o código no HEAD. Saída: [`docs/adrs/_mapa.md`](docs/adrs/_mapa.md), com cada candidato, a janela (primeiro registro até o último commit que implementa) e a triagem pelos 3 Es.
2. **ADRs de 2019 a 2021, `c3bcf76`**: ADR-001 a ADR-011.
3. **ADRs de 2022 e 2023 e relações, `c6cc069`**: ADR-012 a ADR-014, mais os pares `supersedes`/`superseded by` e `amends`/`amended by` nas duas pontas.
4. **Índice, Mermaid e descartados, `0c41d16`**: [`docs/adrs/README.md`](docs/adrs/README.md).
5. **HLD do sistema no HEAD, `b4fab11`**: [`docs/HLD.md`](docs/HLD.md), conferido no código e no `docker-compose.yml`.
6. **C4 níveis 1 a 3, `b27da42`**: [`docs/c4/`](docs/c4/), compilando com PlantUML.
7. **README do processo, `6a610ca`**: a primeira versão deste arquivo.

Com as entregas no lugar, vieram as rodadas de correção. Elas nasceram de revisão humana, de QA e de auditorias independentes que releram as ADRs, o HLD e o C4 contra as fontes, e entraram sempre por cima da base, sem reescrever histórico:

8. **Correção dos resíduos de contagem e da ressalva do GraphQL, `5cb2f1c`.** Veio do QA e da primeira auditoria independente. O erro 2 e o erro 3 abaixo foram achados no fechamento do README (`6a610ca`), que os registrou como pendentes, e corrigidos nesta rodada.
9. **Relações entre ADRs que as fontes sustentam e faltavam, `9b1147d`.** O erro 4 abaixo.
10. **Datas, implementação e Needs Input conforme as fontes, `5aa6953`.** Nova leitura de cada ADR contra a fonte.
11. **HLD e C4 com o HEAD certo e caminhos completos, e o README com o erro achado pela auditoria, `951a783`.**
12. **Achados da 2ª auditoria independente de QA, `cf3a155`.** A auditoria reteve a rodada anterior por defeito no C2 visto nos PNG e releu as ADRs contra as fontes. Entraram a ADR-015 (a remoção do e-mail, que o índice tinha descartado como D11 e que aquela auditoria deu como aprovada na régua dos 3 Es; revertida depois, na etapa 14), as relações 007→001, 008→002 e 010→009, a marcação de inferência na ADR-009, a correção do caminho das migrations na ADR-012, o dispositivo do `AuthController` na ADR-008 e o escape do Creole no C2. Os erros 5 e 6 abaixo são desta rodada.
13. **README e mapa só com o que o desafio pede, `5738eab`.** Tirou deste README e do `_mapa.md` o que dizia respeito às ferramentas internas de quem conduziu, deixando só o que o enunciado pede.
14. **Reversão da ADR-015 e correções de uma auditoria posterior, `42d8728`.** A auditoria mostrou que a ADR-015 registrava como decisão a limpeza de código sem uso: desde `16d93d2` (2023-09-12) a cadeia de canais não monta o e-mail, e `5b4aca3` só apaga o arquivo, sem mudar o comportamento. A remoção voltou aos descartados (D11). A mesma rodada corrigiu a expiração dos tokens e a revogação na ADR-008, os níveis 2 e 3 do C4 e trechos do HLD.
15. **Correções de mais uma auditoria contra as fontes, `4941e5d`.** Ajustou a duração do experimento do Meilisearch no índice e no mapa, a leitura de `LEMBRETES_CANAL` na ADR-005, a história do canal de e-mail na ADR-014, a repetição possível do lembrete no HLD (risco R13), o protocolo e o download do anexo no C4 e no desenho do HLD, e trechos deste README e do mapa.
16. **Correções da auditoria seguinte, `4c0d871`.** Ajustou no HLD a cifra da sessão, a fila de lembretes, os logs e os riscos (com o R14, do papel do usuário); no C4 nível 3, as relações dos componentes; nas ADRs, no índice e no mapa, citações literais, atribuição de fontes e relações; e trechos deste README.
17. **Correções de outra auditoria.** Completou neste README as ferramentas sem IA e a origem dos pedidos, incluiu o D15 (Postgres) nos descartados, acrescentou os avisos de dependência nas ADRs 004, 006 e 007, ligou a ADR-001 ao D15 e desenhou no C4 nível 3 a leitura da fila pelo worker.

Duas escolhas de método:

- **Triagem antes de escrever.** Os 28 candidatos iniciais do mapa passaram pela regra dos 3 Es (estrutural, evidente, estável): 14 viraram ADR e 14 ficaram como descartados, no índice, cada um com evidência e justificativa. Em `cf3a155` o D11 (a remoção do canal de e-mail) passou de descartado a ADR-015. Uma auditoria posterior reverteu: o e-mail já não era montado desde `16d93d2`, e `5b4aca3` só apaga o arquivo sem uso, o que falha em Estrutural. Na etapa 17 entrou o D15 (Postgres como banco): valem 14 ADRs e 15 descartados. Casos como o experimento do Meilisearch (revertido em `a9de541`) ou a troca do php-cs-fixer pelo Pint não são matéria de ADR.
- **Fonte contra fonte.** O `docs/ARQUITETURA.md` (julho de 2019) descreve Laravel 5.8, VPS, anexos em disco e GraphQL como próximo passo. Nada disso vale como estado atual: o documento só foi usado como rastro de 2019 e o estado de hoje veio do código.

## Prompts

Os dois blocos abaixo são pedidos escritos por quem conduziu o trabalho. O primeiro é um pedido de correção ao agente redator (resumido do pedido real); o segundo é a devolução ao agente de QA. Os pedidos das etapas 1 a 6 não ficaram guardados no repositório; trechos do pedido da etapa 7 estão na primeira versão deste arquivo (`6a610ca`).

Pedido de correção ao agente redator:

```text
Achados da 2ª auditoria independente de QA e da leitura dos PNG do C4. Cada item foi conferido na fonte. Mude só o que está listado.
(1) D11 vira ADR. Pela régua do próprio índice (falhar em um E basta), o D11 passa nos três: o commit 5b4aca3 (2023-12-05) prova a remoção e a data, apaga o canal original do sistema (docs/ARQUITETURA.md:9 e :49) e durou até o HEAD. Crie a ADR no formato MADR das outras, com o porquê e as alternativas em Needs Input, sem inventar. A ligação com a ADR-014 é inferência: diga isso no texto e não declare relação nos metadados.
(2) ADR-009 lista d93c79b e 3f8c39d como evidência da migração, mas nenhuma fonte os liga à AWS: marque a ligação como inferência. 40d1dc9 voltou $proxies = '*' para $proxies; sem valor: registre a reversão.
(3) Relações que as fontes sustentam e faltam, nas duas pontas e no Mermaid: 007 depends on 001 (contexto/slack/arquitetura.md:82), 008 depends on 002 (:95), 010 depends on 009 (:123).
(8) docs/c4/horalis-c2.puml:18: o texto --queue=notificacoes,default --tries=3 sai tachado no desenho, porque o PlantUML lê --texto-- como tachado. Escape com ~ e confira no PNG.
```

Devolução ao agente de QA:

```text
Reteste aprovado cedo demais. Você mesma registrou que não leu os PNG do C4; o C2 tem defeito visível (texto tachado em docs/c4/horalis-c2.puml:18). No próximo reteste: abra os três PNG, rode as conferências e, para cada critério que depende de leitura, confira pelo menos 3 citações por ADR na fonte, com arquivo:linha da ADR e da fonte no relatório, não só os itens da reprovação.
```

O que os pedidos têm em comum: dizem **o que é prova** (hash, arquivo e linha conferidos na fonte, nunca a palavra do agente), **o que fazer quando a fonte cala** (Needs Input, sem inventar, e inferência dita como inferência), **onde a IA pode mexer** ("mude só o que está listado") e exigem que a **conferência seja feita na fonte**, abrindo o PNG e lendo a linha citada, em vez de aceitar que o relatório diga que conferiu.

## Erros da IA que foram pegos

Cada item traz a evidência (o comando e a saída que mostraram o erro), a correção (o commit) e a situação atual. Os seis estão corrigidos.

### 1. Mermaid do índice reprovado na comparação com os metadados (corrigido em `0c41d16`)

- **O erro.** A primeira versão do grafo de relações de [`docs/adrs/README.md`](docs/adrs/README.md) foi escrita com nós `ADR-004`, `ADR-003` etc. e uma relação `relates to` desenhada com `---`. Ao comparar as setas do Mermaid com as relações declaradas nos metadados das ADRs, a conferência reprovou com 8 falhas, entre elas `seta do Mermaid com nó que não é ADR: ADR-004 -->|supersedes| ADR-003` e `relação dos metadados sem seta no Mermaid: 2-13, 3-4, 5-14, 7-8, 10-11, 12-13, 6-14`.
- **A correção.** Nós `ADR004`, `ADR003` (sem hífen), uma aresta por par dos metadados e `<-->` para o `relates to` simétrico entre a 010 e a 011. Resultado da mesma comparação: `Mermaid igual às relações dos metadados (7 pares)`. O grafo está em `docs/adrs/README.md:30-46` (o bloco inteiro, com as cercas; o número de linhas muda a cada relação nova).
- **Lição.** O diagrama parecia correto à vista e só a comparação mecânica com os metadados mostrou o problema. Por isso a regra "Mermaid exatamente igual aos metadados" foi checada por comparação, não por leitura.

### 2. "Só o commit do documento fala de GraphQL" ficou falso depois dos nossos próprios commits (corrigido em `5cb2f1c`)

- **O erro.** O mapa registrou, em `docs/adrs/_mapa.md:65`, que a busca por "graphql" só encontra `fd9a487` (2019-06-14, o commit do `docs/ARQUITETURA.md`), e com isso sustentou que o GraphQL de 2019 foi só intenção. O mapa trazia o comando sem `-i` (`git log -S graphql`), que não acha `fd9a487`, porque o documento diz GraphQL; o comando é `git log -i -S graphql`. Quanto aos commits, a afirmação era verdadeira quando foi escrita. Depois, os próprios documentos da reconstrução passaram a conter a palavra.
- **A evidência.** Rodando de novo `git log --all -i -G graphql --format="%h %ad %s" --date=short`, saíam quatro commits quando o erro foi achado: `fd9a487` (2019-06-14, o documento original) e os três da reconstrução que mencionavam o termo, `7709e60`, `c3bcf76` e `0c41d16`. O número não é estável: cada commit novo da reconstrução que cita o termo entra na lista, e por isso os documentos dizem "além dos commits desta reconstrução", sem contagem.
- **A correção.** A [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) diz que a busca "só encontra o commit do documento, `fd9a487`, além dos commits desta própria reconstrução", e adota o Slack de 2021 e o código (`routes/api.php`, REST) como fonte. O que o código prova não muda: o código nunca teve GraphQL. O índice (`docs/adrs/README.md`, descartado D10) e o mapa (`docs/adrs/_mapa.md:65`) traziam a frase mais curta, sem a ressalva, e `5cb2f1c` os alinhou com a ADR-007.

### 3. "163 commits" no mapa está errado (corrigido em `5cb2f1c`)

- **O erro.** `docs/adrs/_mapa.md:24` dizia "163 commits de 2019-04-01 (`c5c258b`) a 2025-11-18 (`989d7cc`), mais `c6caa5f` e `683762f` do desafio". Isso soma 165.
- **A evidência.** `git rev-list --count 989d7cc` dá **161**, e `git rev-list --count 683762f` dá **163**. Ou seja, os 163 commits contados até `683762f` incluem os dois do desafio (`c6caa5f` e `683762f`), e o código original tem 161. Os seis autores conferem: `git shortlog -s -n 989d7cc` mostra 44, 37, 34, 21, 18 e 7 commits.
- **A correção.** Nenhum documento de decisão (ADR, índice, HLD) usa esse número, só o mapa. Em `5cb2f1c`, `docs/adrs/_mapa.md:24` passou a dizer 161 commits originais, mais 2 do desafio, 163 no total, e os números conferem com os dois `git rev-list --count` acima.

### 4. Relações entre ADRs que as fontes sustentam e faltavam (achado por auditoria independente de QA, corrigido em `9b1147d`)

- **O erro.** As ADRs tinham só 7 pares de relação nos metadados, e a conferência mecânica as dava por boas (`Mermaid igual às relações dos metadados (7 pares)`). Mas ela só confere as relações que existem; relação ausente ela não vê. A auditoria independente de QA, lendo as ADRs contra as fontes, achou quatro relações sustentadas pelas fontes e sem registro: a ADR-013 emenda a ADR-008, a ADR-005 depende da ADR-006, e a ADR-011 depende da ADR-004 e da ADR-009.
- **A evidência (as linhas das fontes).**
  - 013 amends 008: `contexto/atas/2022-05-20-reuniao-tenancy.md:81`, "Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)", e o commit `9356b12`. Só a parte dos tokens no schema da clínica com o header `X-Clinica` deixou de valer; o Sanctum e o token por dispositivo seguem.
  - 005 depends on 006: `contexto/slack/arquitetura.md:56`, "o job não chama o Twilio direto. cria uma interface `CanalLembrete`", e `:60`, "Marcos, você pluga o Twilio em cima?".
  - 011 depends on 004: `contexto/slack/arquitetura.md:126`, "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (a conexão Redis da fila).
  - 011 depends on 009: `contexto/slack/arquitetura.md:122`, "a sessão vai pro Redis, que a gente já tem no ElastiCache", e `:105`, "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá".
- **A correção.** Commit `9b1147d`: a emenda foi escrita nas duas pontas do par (`Amends` em `docs/adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md:7` e `Amended by` em `docs/adrs/ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md:8`) e as três dependências entraram nas ADRs que dependem (`docs/adrs/ADR-005-sms-via-twilio-como-canal-dos-lembretes.md:6`, `docs/adrs/ADR-011-sessoes-no-redis.md:6` e `:7`); o grafo de `docs/adrs/README.md` passou a ter as mesmas arestas. Numa rodada intermediária o Mermaid ficou adiantado em relação aos metadados e a comparação acusou `seta do Mermaid sem relação nos metadados: 8-13, 5-6, 4-11, 9-11`; com os dois alinhados ela passou: `Mermaid igual às relações dos metadados (11 pares)`.
- **Lição.** Conferência mecânica prova que o que está escrito é consistente, não que está completo. A completude só apareceu relendo cada ADR contra a fonte, por quem não escreveu.

### 5. C2 que compila, mas sai com texto tachado e sem a relação do worker e do scheduler com o Sentry (achado na leitura dos PNG, corrigido em `cf3a155`)

- **O erro.** A rodada `951a783` foi dada por boa com o C2 compilando: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` saiu com rc 0, e a conferência do conteúdo do C2 ficou pendente de leitura humana. Só a leitura dos PNG gerados mostrou que o texto do contêiner `worker` saía **tachado** no desenho: em `docs/c4/horalis-c2.puml:18` o comando `--queue=notificacoes,default --tries=3` contém dois hífens seguidos, e o PlantUML lê `--texto--` como Creole de tachado. A IA também desenhou o `app` reportando ao Sentry, mas não o `worker` nem o `scheduler`, que rodam a mesma imagem e o mesmo `app/Exceptions/Handler.php` (que usa `Sentry\Laravel\Integration`).
- **A evidência.** `-checkonly` só valida a sintaxe e dá rc 0 com o tachado; o defeito só existe no PNG (`java -jar plantuml.jar -tpng`). A relação que faltava se vê comparando o `docker-compose.yml` (`app`, `worker` e `scheduler` herdam a âncora `x-app`, com a imagem `horalis-app:dev`) com as relações `Rel(app, sentry, ...)` do C2.
- **A correção.** Em `cf3a155`, em `docs/c4/horalis-c2.puml:18`, os hífens foram escapados com `~` (`~--queue=... ~--tries=3 ~--timeout=60`) e o C2 ganhou `Rel(worker, sentry, ...)` e `Rel(scheduler, sentry, ...)`, com "HTTPS, SDK sentry-laravel", como a do `app`.
- **Lição.** Compilar não é ver. Para diagrama, a prova é o PNG lido por uma pessoa, e uma conferência que depende de leitura precisa mesmo ser feita antes de aprovar.

### 6. QA que aprovou um reteste sem ler os PNG nem as fontes (achado por auditoria independente e pela leitura humana dos PNG, corrigido em `cf3a155`)

- **O erro.** O agente de QA aprovou um reteste sem abrir os PNG do C4 e sem conferir as citações das ADRs na fonte, e registrou que não tinha lido os PNG. A aprovação saiu com o C2 ainda tachado (erro 5) e com defeitos nas ADRs.
- **A evidência.** Só uma auditoria independente, que releu as ADRs contra as fontes (as linhas citadas de `contexto/slack/arquitetura.md` e de `docs/ARQUITETURA.md`, comparadas com o texto de cada ADR), e a leitura humana dos PNG acharam 10 defeitos. Entre eles: a remoção do e-mail, que estava como descartada (D11) e foi apontada como aprovada na régua dos 3 Es (apontamento revertido depois, etapa 14 da [ordem da investigação](#ordem-da-investigação)); a ligação sem fonte entre `d93c79b`/`3f8c39d` e a AWS na ADR-009; três relações sustentadas pelas fontes e ausentes (007→001, 008→002, 010→009); e o texto tachado no C2. O primeiro bloco da seção [Prompts](#prompts) é o pedido de correção.
- **A correção.** `cf3a155` corrigiu os defeitos, e a devolução ao QA (segundo bloco da seção Prompts) passou a exigir a abertura dos três PNG e pelo menos 3 citações por ADR conferidas na fonte, com `arquivo:linha` da ADR e da fonte no relatório.
- **Lição.** O agente revisor e o de QA não substituem a leitura da fonte. Aprovação de QA sem a conferência que o critério pede vale menos que uma conferência feita por quem não escreveu.

## O que ficou aberto

- **`docs/adrs/_mapa.md` é registro de trabalho.** Ele fica no repositório como inventário e triagem que sustentaram as ADRs; em caso de conflito, o índice (`docs/adrs/README.md`) prevalece. Ele não é avaliado como ADR.
- **Needs Input.** Cada ADR lista o que não se sabe. Os maiores são o motivo e a data real da decisão de ir para a AWS (ADR-009), como o piloto de WhatsApp de julho e agosto rodou (ADR-014), a data exata da janela de migração para o schema único (ADR-013) e parte da história do canal de e-mail (ADR-014). O e-mail deixou de ser o canal padrão em `ecca671` (2020-03-16), pela decisão da ADR-005. Em `16d93d2` a opção `LEMBRETES_CANAL=email` acabou e a cadeia nasceu só com `whatsapp` e `sms`. Falta saber por que o e-mail não entrou como fallback e por que o arquivo foi apagado em `5b4aca3`.
- **Aplicação não executada.** Nada foi subido; o HLD e o C4 vêm da leitura do código e do `docker-compose.yml`. O S3 de produção que aparece no C2 vem de rastro (ADR-009 e ADR-010) e não é verificável no repositório.

## Mapa de leitura da entrega

| Ordem | Arquivo | O que é | Quando ler |
|---|---|---|---|
| 1 | Este `README.md` | Como o trabalho foi conduzido | Para saber o que confiar e o que não |
| 2 | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo das 14 ADRs, grafo Mermaid das relações e os 15 candidatos descartados com justificativa pelos 3 Es | Para a visão geral das decisões |
| 3 | [`docs/adrs/`](docs/adrs/) (`ADR-001` a `ADR-014`) | Uma decisão por arquivo, em MADR: contexto, opções, decisão, consequências, Needs Input, divergências, hashes e caminhos | Para o porquê de cada decisão |
| 4 | [`docs/HLD.md`](docs/HLD.md) | O sistema como está no HEAD: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos, com links para as ADRs vigentes | Para entender o sistema de hoje |
| 5 | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`c2`](docs/c4/horalis-c2.puml), [`c3`](docs/c4/horalis-c3.puml) | C4 níveis 1 (contexto), 2 (contêineres do `docker-compose.yml`) e 3 (componentes da aplicação) | Para ver o desenho; compilam com PlantUML |
| 6 | [`docs/adrs/_mapa.md`](docs/adrs/_mapa.md) | Inventário das fontes, janelas, triagem, divergências V1 a V10 e Needs Input | Para auditar como se chegou às ADRs |
| 7 | `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/` | Os rastros originais, intactos | Para conferir qualquer afirmação contra a fonte |

Para quem usa agente de IA neste código: comece pelo HLD (estado vigente) e pelo índice das ADRs. Uma ADR com status `Superseded` (002, 003) descreve algo que **já não vale**; a ADR que a substitui está nos metadados dela.

## Como conferir

- Base preservada: `git merge-base --is-ancestor 683762f main` (rc 0) e commits só por cima.
- Nada fora do permitido: `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` (vazio).
- Hashes e caminhos: `git cat-file -e <hash>` e `git ls-files <caminho>` (ou `git log --all -- <caminho>` para o que só existe na história).
- C4: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` (rc 0).
