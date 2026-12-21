# Arqueologia de Decisões da Horalis: como a IA foi conduzida

Este repositório é a entrega do desafio "Arqueologia de Decisões": reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões arquiteturais da Horalis (SaaS de agendamento para clínicas, monólito PHP 8.2 com Laravel 10, no ar de 2019 a 2025) e o retrato da arquitetura de hoje, sem inventar nada.

O enunciado original continua disponível no histórico, no commit `683762f`: `git show 683762f:README.md`.

Este README conta **como o trabalho foi feito**. O conteúdo da reconstrução está nos arquivos listados no [mapa de leitura](#mapa-de-leitura-da-entrega).

## Regra que guiou o trabalho

O histórico do git prova o que mudou e quando, mas não diz por quê. Os rastros dizem por quê, mas são incompletos e às vezes discordam. A IA preenche lacuna com o que soa razoável. Por isso a regra foi: **nada entra num documento sem uma fonte que se possa conferir**. Na prática:

- todo hash citado foi conferido com `git cat-file -e` antes de entrar no texto, e todo caminho com `git ls-files` (HEAD) ou `git log --all -- <caminho>` (história);
- o que nenhuma fonte responde fica como **Needs Input**, dizendo o que falta saber (por exemplo, o motivo da ida da VPS para a AWS não existe em fonte nenhuma, e a [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md) diz isso em vez de inventar um);
- onde as fontes divergem, a ADR registra a divergência e diz qual fonte adotou e por quê (a [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) faz isso com o motivo da unificação do banco: a ata e o postmortem de 2022 dizem que foi o deploy; um Slack de 2023 diz que foi economia no RDS);
- riscos e problemas vistos no sistema vão só para o HLD, nunca para as ADRs, e uma ADR nunca traz decisão nova nem opinião sobre as antigas.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel neste trabalho |
|---|---|
| **SAMARINA** | Orquestradora do trabalho. Divide a entrega em features (ARQ-01 em diante, mais as de correção), entrega a cada uma o texto, os critérios de aceite e a lista de arquivos permitidos, roda a verificação e o gate e registra cada execução num ledger de evidências (os `EV-nnn` citados abaixo). Quem aprova uma feature é o humano que conduz. |
| **Squad DESAFIO** | Os agentes que executam as features, no Claude Code em modo headless (`claude -p`). Cada feature tem duas etapas: o **DIEGO** (backend) escreve o documento dentro dos arquivos permitidos e o **RENATA** revisa contra os critérios e a evidência. O revisor só aprova com a verificação executada e verde. |
| **Verificador da operação** (`verifica-arqueologia.mjs`) | Não é IA: é um script determinístico que confere o que a IA não pode garantir sozinha. Ele checa a base `683762f` como ancestral do HEAD, que nada mudou fora de `docs/adrs`, `docs/HLD.md`, `docs/c4` e `README.md`, 8 a 16 ADRs, nome, numeração, metadados, seções, existência de hashes e caminhos, relações com par de volta, Mermaid igual aos metadados, as 10 seções do HLD e a compilação dos `.puml` com PlantUML. É a prova de cada rodada. Ele, a prova dos critérios (`scripts/prova-criterios.sh`, ao lado do `scripts/review-gates.sh`) e o ledger `EV-nnn` ficam fora do fork, na máquina de quem orquestrou: os scripts não são versionados (estão no `.git/info/exclude` local) e o ledger não está no repositório. Por isso quem clona só pode conferir o que o repositório traz: hashes, caminhos e os `.puml`. |
| **git** | Fonte primária e árbitro: `git log`, `git show`, `git cat-file -e`, `git log -S` e `-G`. O que a IA afirmou sobre o código só valeu depois de passar por ele. |

Limites do que se sabe aqui: o repositório não guarda a conversa completa de cada rodada. O que está documentado vem do que ficou registrado: o ledger de evidências (`EV-nnn`), os commits de cada feature e os textos de entrega.

## Ordem da investigação

A ordem seguiu a sugerida pelo briefing, uma feature por commit, todos por cima da base, sem rebase nem amend:

1. **Inventário das fontes e mapa de candidatos (ARQ-01, `7709e60`).** Leitura nesta ordem: `contexto/LEIA-ME.md` (diz o que se perdeu), `docs/ARQUITETURA.md` (2019), `docs/postmortems/2022-04-12-deploy-travado.md`, as duas atas, o e-mail da DPO, os dois canais do Slack, o `git log` completo e o código no HEAD. Saída: [`docs/adrs/_mapa.md`](docs/adrs/_mapa.md), com cada candidato, a janela (primeiro registro até o último commit que implementa) e a triagem pelos 3 Es.
2. **ADRs de 2019 a 2021 (ARQ-02, `c3bcf76`)**: ADR-001 a ADR-011.
3. **ADRs de 2022 a 2025 e relações (ARQ-03, `c6cc069`)**: ADR-012 a ADR-014, mais os pares `supersedes`/`superseded by` e `amends`/`amended by` nas duas pontas.
4. **Índice, Mermaid e descartados (ARQ-04, `0c41d16`)**: [`docs/adrs/README.md`](docs/adrs/README.md).
5. **HLD do sistema no HEAD (ARQ-05, `b4fab11`)**: [`docs/HLD.md`](docs/HLD.md), conferido no código e no `docker-compose.yml`.
6. **C4 níveis 1 a 3 (ARQ-06, `b27da42`)**: [`docs/c4/`](docs/c4/), compilando com PlantUML.
7. **Este README (ARQ-07)**.
8. **QA: prova dos critérios com evidência e auditoria independente.** Com as cinco entregas no lugar, o QA rodou a prova dos critérios (`bash scripts/prova-criterios.sh`; **EV-044**, exit 0: `PROVA OK: 17 passou, 0 falhou, 10 manual (de 27)`, em que os critérios "manual" exigem leitura humana) e fez uma auditoria independente contra as fontes, que reprovou uma feature (**EV-045**). As correções entraram como features por cima da base, sem reescrever o histórico: o resíduo de contagem e a ressalva do GraphQL (ARQ-08, `5cb2f1c`), e as relações entre ADRs que faltavam (ARQ-10, `9b1147d`). O erro 4 abaixo é o das relações.
9. **Datas, implementação e Needs Input conforme as fontes (ARQ-11, `5aa6953`).** Nova leitura de cada ADR contra a fonte, por cima da base.
10. **HLD e C4 com o HEAD certo e caminhos completos, e o README com o erro achado pela auditoria (ARQ-12, `951a783`).**
11. **Achados da 2ª auditoria de QA (ARQ-13, esta entrega; o commit é o desta feature: `git log --oneline -- docs/adrs/ADR-015-remocao-do-canal-de-email-dos-lembretes.md`).** A auditoria reteve a ARQ-12 por defeito no C2 visto nos PNG e releu as ADRs contra as fontes. Entraram a [ADR-015](docs/adrs/ADR-015-remocao-do-canal-de-email-dos-lembretes.md) (a remoção do e-mail, que o índice tinha descartado como D11 e que passa na régua dos 3 Es), as relações 007→001, 008→002 e 010→009, a marcação de inferência na ADR-009, a correção do caminho das migrations na ADR-012, o dispositivo do `AuthController` na ADR-008 e o escape do Creole no C2. O erro 5 abaixo é o do C2.

Duas escolhas de método:

- **Triagem antes de escrever.** Os 28 candidatos do mapa passaram pela regra dos 3 Es (estrutural, evidente, estável): 14 viraram ADR e 14 ficaram como descartados, no índice, cada um com evidência e justificativa. Na ARQ-13 o D11 (a remoção do canal de e-mail) passou de descartado a ADR-015: são 15 ADRs e 13 descartados. Casos como o experimento do Meilisearch (revertido em `a9de541`) ou a troca do php-cs-fixer pelo Pint não são matéria de ADR.
- **Fonte contra fonte.** O `docs/ARQUITETURA.md` (julho de 2019) descreve Laravel 5.8, VPS, anexos em disco e GraphQL como próximo passo. Nada disso vale como estado atual: o documento só foi usado como rastro de 2019 e o estado de hoje veio do código.

## Prompts

Os dois blocos abaixo são, palavra por palavra, trechos do briefing que a etapa de implementação recebeu nesta rodada (a feature F07). Os prompts das features anteriores não ficaram guardados no repositório e por isso não são reproduzidos aqui.

O primeiro é o prompt de operação, que fixa o método e as restrições:

```text
Reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões
arquiteturais da Horalis (...) e o retrato da arquitetura de hoje, sem inventar nada.

Sugestão de ordem: inventário das fontes (contexto/LEIA-ME.md, ARQUITETURA.md, postmortem,
git log completo) → mapa de candidatos a decisão com janela (primeiro registro e último
commit que implementa) → triagem pelos 3 Es → ADRs em ordem de data, com Needs Input e
divergências → índice e Mermaid → HLD e C4 do HEAD (compilando) → README do processo.

Restrições, que reprovam se violadas:
- Fora de docs/adrs/, docs/HLD.md, docs/c4/ e README.md nada muda.
- Histórico intacto: nada de rebase, squash, amend sobre o base ou force push.
- ADR registra o que foi decidido e por quê; nunca decisão nova nem opinião sobre as antigas.
- Hash inexistente ou caminho inventado reprova as evidências: todo hash e todo caminho
  citado é conferido com git antes de entrar no texto.
```

O segundo é o prompt da feature, com o escopo e os critérios de aceite do README:

```text
Feature F07: ARQ-07 README do processo

Escopo: Substituir o enunciado no README.md da raiz (pode manter um link para o enunciado
no commit 683762f) pela história do trabalho: ferramentas de IA e o papel de cada uma
(a SAMARINA e a squad DESAFIO), a ordem da investigação, pelo menos 2 prompts em blocos de
código, pelo menos 2 erros concretos da IA pegos com a evidência e a correção, e o mapa de
leitura da entrega.

Arquivos permitidos: README.md
```

O que esses prompts têm em comum: dizem **o que é prova** (hash e caminho conferidos), **o que fazer quando a fonte cala** (Needs Input) e **onde a IA pode mexer** (a lista de arquivos permitidos). A conferência de escopo é mecânica (o verificador falha se algo mudar fora da lista), então não dependeu de a IA se lembrar da regra.

## Erros da IA que foram pegos

Cada item traz a evidência, a correção e a situação atual. Os cinco estão corrigidos; os itens 2 e 3 foram fechados na feature F08, cujo commit é a evidência da correção (`git log --oneline -- docs/adrs/_mapa.md`), o item 4, achado pela auditoria independente de QA, foi fechado na ARQ-10 (`9b1147d`), e o item 5, achado na leitura dos PNG do C4, foi fechado na ARQ-13.

### 1. Mermaid do índice reprovado pelo verificador (corrigido)

- **O erro.** A primeira versão do grafo de relações de [`docs/adrs/README.md`](docs/adrs/README.md) foi escrita com nós `ADR-004`, `ADR-003` etc. e uma relação `relates to` desenhada com `---`. O verificador reprovou a rodada com 8 falhas, entre elas `seta do Mermaid com nó que não é ADR: ADR-004 -->|supersedes| ADR-003` e `relação dos metadados sem seta no Mermaid: 2-13, 3-4, 5-14, 7-8, 10-11, 12-13, 6-14` (**EV-018**, exit 1).
- **A correção.** Nós `ADR004`, `ADR003` (sem hífen), uma aresta por par dos metadados e `<-->` para o `relates to` simétrico entre a 010 e a 011. Resultado: `Mermaid igual às relações dos metadados (7 pares)` (**EV-019**, exit 0). O grafo final está em `docs/adrs/README.md:31-48` (o bloco inteiro, com as cercas; o número de linhas muda a cada relação nova).
- **Lição.** O diagrama parecia correto à vista e só a conferência mecânica contra os metadados mostrou o problema. Por isso a regra "Mermaid exatamente igual aos metadados" foi checada por script, não por leitura.

### 2. "Só o commit do documento fala de GraphQL" ficou falso depois dos nossos próprios commits (corrigido na ADR-007 e, na F08, no índice e no mapa)

- **O erro.** O mapa registrou, em `docs/adrs/_mapa.md:65`, que `git log -S graphql` só encontra `fd9a487` (2019-06-14, o commit do `docs/ARQUITETURA.md`), e com isso sustentou que o GraphQL de 2019 foi só intenção. A afirmação era verdadeira quando foi escrita. Depois, os próprios documentos da reconstrução passaram a conter a palavra.
- **A evidência.** Rodando de novo `git log --all -i -G graphql --format="%h %ad %s" --date=short`, saíam quatro commits quando o erro foi achado: `fd9a487` (2019-06-14, o documento original) e os três da reconstrução que mencionavam o termo, `7709e60`, `c3bcf76` e `0c41d16`. O número não é estável: cada commit novo da reconstrução que cita o termo entra na lista (na ARQ-13, `git log --all -i -G graphql` listava sete: `fd9a487` e seis da reconstrução), e por isso os documentos dizem "além dos commits desta reconstrução", sem contagem.
- **A correção.** A [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) já diz que a busca "só encontra o commit do documento, `fd9a487`, além dos commits desta própria reconstrução" (a frase original, "além do commit de inventário", também ficou curta e foi corrigida na ARQ-13), e adota o Slack de 2021 e o código (`routes/api.php`, REST) como fonte. O que o código prova não muda: o código nunca teve GraphQL.
- **Resíduo corrigido na F08.** O índice (`docs/adrs/README.md:84`, descartado D10) e o mapa (`docs/adrs/_mapa.md:65`) traziam a frase mais curta, sem a ressalva dos commits da própria reconstrução. A frase vale para o **código**, e não valia como descrição do resultado da busca no histórico inteiro. Os dois agora dizem "além dos commits desta própria reconstrução" e continuam dizendo que o código nunca teve GraphQL, como a ADR-007. A evidência da correção é o commit da F08 (`git log --oneline -- docs/adrs/README.md docs/adrs/_mapa.md`).

### 3. "163 commits" no mapa está errado (pego no fechamento, corrigido na F08)

- **O erro.** `docs/adrs/_mapa.md:24` diz "163 commits de 2019-04-01 (`c5c258b`) a 2025-11-18 (`989d7cc`), mais `c6caa5f` e `683762f` do desafio". Isso soma 165.
- **A evidência.** `git rev-list --count 989d7cc` dá **161**, e `git rev-list --count 683762f` dá **163**. Ou seja, os 163 do briefing incluem os dois commits do desafio (`c6caa5f` e `683762f`), e o código original tem 161. Os seis autores conferem: `git shortlog -s -n 989d7cc` mostra 44, 37, 34, 21, 18 e 7 commits.
- **A correção.** Nenhum documento de decisão (ADR, índice, HLD) usa esse número, só o mapa. Na F08, `docs/adrs/_mapa.md:24` passou a dizer 161 commits originais, mais 2 do desafio, 163 no total, e os números conferem com os dois `git rev-list --count` acima. A evidência da correção é o commit da F08 (`git log --oneline -- docs/adrs/_mapa.md`).

### 4. Relações entre ADRs que as fontes sustentam e faltavam (achado pela auditoria independente de QA, corrigido na ARQ-10)

- **O erro.** As ADRs tinham só 7 pares de relação nos metadados, e o verificador as dava por boas (**EV-043**: `Mermaid igual às relações dos metadados (7 pares)`). Mas ele só confere as relações que existem; relação ausente ele não vê. A auditoria independente de QA, lendo as ADRs contra as fontes, achou quatro relações sustentadas pelas fontes e sem registro: a ADR-013 emenda a ADR-008, a ADR-005 depende da ADR-006, e a ADR-011 depende da ADR-004 e da ADR-009.
- **A evidência (as linhas das fontes).**
  - 013 amends 008: `contexto/atas/2022-05-20-reuniao-tenancy.md:81`, "Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)", e o commit `9356b12`. Só a parte dos tokens no schema da clínica com o header `X-Clinica` deixou de valer; o Sanctum e o token por dispositivo seguem.
  - 005 depends on 006: `contexto/slack/arquitetura.md:56`, "o job não chama o Twilio direto. cria uma interface `CanalLembrete`", e `:60`, "Marcos, você pluga o Twilio em cima?".
  - 011 depends on 004: `contexto/slack/arquitetura.md:126`, "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (a conexão Redis da fila).
  - 011 depends on 009: `contexto/slack/arquitetura.md:122`, "a sessão vai pro Redis, que a gente já tem no ElastiCache", e `:105`, "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá".
- **A correção.** Commit `9b1147d` (ARQ-10): a emenda foi escrita nas duas pontas do par (`Amends` em `docs/adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md:7` e `Amended by` em `docs/adrs/ADR-008-autenticacao-da-api-com-sanctum-token-por-dispositivo.md:7`) e as três dependências entraram nas ADRs que dependem (`docs/adrs/ADR-005-sms-via-twilio-como-canal-dos-lembretes.md:6`, `docs/adrs/ADR-011-sessoes-no-redis.md:6` e `:7`); o grafo de `docs/adrs/README.md` passou a ter as mesmas arestas. O verificador flagrou o Mermaid adiantado em relação aos metadados numa rodada intermediária (**EV-046**, exit 1: `seta do Mermaid sem relação nos metadados: 8-13, 5-6, 4-11, 9-11`) e passou com os dois alinhados: `Mermaid igual às relações dos metadados (11 pares)` (**EV-047**, exit 0).
- **Lição.** Verificação mecânica prova que o que está escrito é consistente, não que está completo. A completude só apareceu relendo cada ADR contra a fonte, por quem não escreveu.

### 5. C2 que compila, mas sai com texto tachado e sem a relação do worker e do scheduler com o Sentry (achado na leitura dos PNG, corrigido na ARQ-13)

- **O erro.** A ARQ-12 foi dada por boa com o C2 compilando: a prova dos critérios marcou `C18 PASSOU  Os três compilam` (**EV-063**, exit 0) e deixou o C19, o do conteúdo do C2, como `MANUAL`. Só a leitura dos PNG gerados (reprovação humana, **EV-064** e **EV-065**) mostrou que o texto do contêiner `worker` saía **tachado** no desenho: em `docs/c4/horalis-c2.puml:18` o comando `--queue=notificacoes,default --tries=3` contém dois hífens seguidos, e o PlantUML lê `--texto--` como Creole de tachado. A IA também desenhou o `app` reportando ao Sentry, mas não o `worker` nem o `scheduler`, que rodam a mesma imagem e o mesmo `app/Exceptions/Handler.php` (que usa `Sentry\Laravel\Integration`).
- **A evidência.** `-checkonly` só valida a sintaxe e dá rc 0 com o tachado; o defeito só existe no PNG (`java -jar plantuml.jar -tpng`). A relação que faltava se vê comparando o `docker-compose.yml` (`app`, `worker` e `scheduler` herdam a âncora `x-app`, com a imagem `horalis-app:dev`) com as relações `Rel(app, sentry, ...)` do C2.
- **A correção.** Em `docs/c4/horalis-c2.puml:18` os hífens foram escapados com `~` (`~--queue=... ~--tries=3 ~--timeout=60`) e o C2 ganhou `Rel(worker, sentry, ...)` e `Rel(scheduler, sentry, ...)`, com "HTTPS, SDK sentry-laravel", como a do `app`. O agente que fez a correção não tinha o `plantuml.jar` à mão para gerar o PNG; a conferência visual do desenho fica com o QA.
- **Lição.** Compilar não é ver. Para diagrama, a prova é o PNG lido por uma pessoa, e um critério marcado `MANUAL` precisa mesmo ser feito antes de aprovar.

## O que ficou aberto

- **`docs/adrs/_mapa.md` continua no repositório.** O pedido de remoção (`tools/cap remove arquivo=docs/adrs/_mapa.md`, delegado à DANIELA) foi negado pela política do ambiente na ARQ-04. O arquivo não casa com o padrão `ADR-NNN-*.md` e por isso não é avaliado como ADR; ele permanece como registro do processo e, em caso de conflito, o índice prevalece.
- **Needs Input.** Cada ADR lista o que não se sabe. Os maiores são o motivo e a data real da decisão de ir para a AWS (ADR-009), como o piloto de WhatsApp de julho e agosto rodou (ADR-014), por que o canal de e-mail saiu em `5b4aca3` (ADR-015) e a data exata da janela de migração para o schema único (ADR-013).
- **Aplicação não executada.** Nada foi subido; o HLD e o C4 vêm da leitura do código e do `docker-compose.yml`. O S3 de produção que aparece no C2 vem de rastro (ADR-009 e ADR-010) e não é verificável no repositório.

## Mapa de leitura da entrega

| Ordem | Arquivo | O que é | Quando ler |
|---|---|---|---|
| 1 | Este `README.md` | Como o trabalho foi conduzido | Para saber o que confiar e o que não |
| 2 | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo das 15 ADRs, grafo Mermaid das relações e os 13 candidatos descartados com justificativa pelos 3 Es | Para a visão geral das decisões |
| 3 | [`docs/adrs/`](docs/adrs/) (`ADR-001` a `ADR-015`) | Uma decisão por arquivo, em MADR: contexto, opções, decisão, consequências, Needs Input, divergências, hashes e caminhos | Para o porquê de cada decisão |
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
- O verificador da operação reúne essas checagens e a das ADRs, do HLD e deste README.
