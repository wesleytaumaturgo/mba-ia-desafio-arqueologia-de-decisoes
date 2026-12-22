# ADR-005: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - Depends on: [ADR-006: Interface `CanalLembrete`: o job não chama o provedor direto](ADR-006-interface-canal-lembrete-para-os-provedores.md). Fontes: `contexto/slack/arquitetura.md:56` ("o job não chama o Twilio direto. cria uma interface `CanalLembrete`") e `:60` ("Marcos, você pluga o Twilio em cima?"); commit `8aad430` (`SmsTwilio` implementa `CanalLembrete`).
  - Amended by: [ADR-014: WhatsApp (Cloud API direta) como canal principal dos lembretes, com SMS de fallback e opt-in](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md)

Em 2023 este canal passou a fallback do WhatsApp (`16d93d2`), pela decisão da ADR-014; o SMS continua em uso, por isso esta ADR segue Accepted.

## Contexto

Em 2020-03-10, Helena Duarte relatou que, depois de conversar com seis clínicas na semana, todas diziam a mesma coisa: "paciente não lê e-mail". A Odonto Vila Mariana mediu que as faltas subiram para 22% em fevereiro. As clínicas pediam SMS e muitas pediam WhatsApp, "mas sei que isso é mais complicado" (`contexto/slack/arquitetura.md`, 2020-03-10 10:02 a 10:06). Até então o único canal era o e-mail, enviado pelo SMTP (ADR-003 e ADR-004).

## Opções consideradas

1. **Continuar só no e-mail, melhorando o texto e o horário** (Marcos Teixeira: mandar 24h antes e de novo 2h antes). Descartada: Helena disse que não resolve ("o paciente não abre o e-mail, não é questão de horário") e Rafael Lima concordou que ficar só no e-mail não resolve as faltas (10:12 a 10:15).
2. **WhatsApp oficial.** Juliana Prado: "hoje é bem burocrático"; Helena também já sabia que seria "mais complicado" (10:06 e 10:10). Ficou para depois: "um dia vai ter WhatsApp, deixa preparado" (Helena, 10:22), que levou à interface da ADR-006.
3. **SMS por provedor externo.** Escolhida. Juliana: "sms dá pra fazer rápido". Rafael: "vamos de SMS", com provedor externo ("não vou inventar nada"), e olhou o Twilio: "API simples e tem número brasileiro" (10:10, 10:15 e 10:18).

## Decisão

"Vamos de SMS", com o Twilio como provedor (Rafael, 2020-03-10 10:15 e 10:18). Sobre a configuração, Rafael respondeu à pergunta de Juliana sobre quem escolhe o canal: "por enquanto simples: um canal pra todo mundo, configurado no .env" (10:25 e 10:27). Marcos Teixeira ficou de plugar o Twilio sobre a interface que Rafael criaria no mesmo dia (10:30 e 10:31).

Implementação:

- `8aad430` (2020-03-12, "canal de sms (twilio)"): cria `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php`, que já lê o canal de `LEMBRETES_CANAL`, com padrão `email`.
- `ecca671` (2020-03-16, "config dos lembretes no env"): o padrão de `LEMBRETES_CANAL` passa de `email` para `sms`, e `LEMBRETES_CANAL` e `TWILIO_*` entram no `.env.example`.
- Em 2020-03-11 a conta do Twilio foi criada, com as credenciais no `.env` de produção, entregues pelo cofre de senhas (Slack, 14:10). Em 2020-03-16: "SMS em produção nas 3 parceiras primeiro. o resto na semana que vem se não aparecer problema" (11:45).

## Consequências

### Positivas

- Expectativa, não resultado medido: as clínicas diziam que o paciente não lê e-mail e pediam SMS (Slack, 2020-03-10 10:02 a 10:06); que o SMS seria mais lido é inferência. Há um número com SMS: 18% de faltas nas 40 clínicas do piloto de 2023 ("o SMS é o 18% do piloto", `contexto/slack/geral.md:94`). Os 22% de fevereiro de 2020 são de uma única clínica, a Odonto Vila Mariana, e nenhuma fonte diz se ela estava entre as 40 do piloto; falta a taxa de antes do SMS nas 40. Ver Needs Input.

### Negativas

- Custo por mensagem: Helena perguntou "quanto custa cada sms mesmo?" e Marcos respondeu "uns centavos, te mando a planilha" (2020-03-11 14:12 a 14:15). Em 2023, Rafael disse que o SMS é "caro por mensagem" (`contexto/slack/geral.md`, 2023-09-12 10:18).
- Um único canal para todas as clínicas, configurado no `.env`; a escolha por clínica foi adiada.
- O canal depende do número de telefone do paciente estar completo: o commit `13eb367` (2020-09-09, "corrige telefone sem ddd no sms") criou `app/Lembretes/Telefone.php` por isso.

## Evidências

- Commits: `8aad430`, `ecca671`, `13eb367`.
- Arquivos no HEAD: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, 2020-03-11 e 2020-03-16), `contexto/slack/geral.md` (2023-09-12).

## Divergências entre fontes

- Nenhuma sobre o motivo. O Slack é a única fonte da decisão, e os commits coincidem com ele (`8aad430` dois dias depois da conversa; `ecca671` no dia do anúncio de produção).
- `docs/ARQUITETURA.md` (2019) diz que "os pacientes não acessam o sistema: só recebem os lembretes por e-mail"; vale para 2019. O canal por SMS vem do Slack e do código.

## Needs Input

- Custo por SMS: Marcos prometeu uma planilha ("uns centavos, te mando a planilha") que não está no material exportado. Falta saber o valor e o volume usados na conta.
- Critério para escolher o canal por clínica: foi adiado ("um canal pra todo mundo, configurado no .env") e nenhuma fonte diz se foi retomado.
- Não há registro de comparação com outros provedores de SMS além do Twilio.
- Se o SMS reduziu as faltas: o número com SMS é o de 18% nas 40 clínicas do piloto (`contexto/slack/geral.md:94`); os 22% de fevereiro de 2020 são de uma única clínica, a Odonto Vila Mariana (`contexto/slack/arquitetura.md:47`), e nenhuma fonte diz se ela estava entre as 40 do piloto. Falta a taxa de antes do SMS nas 40.
