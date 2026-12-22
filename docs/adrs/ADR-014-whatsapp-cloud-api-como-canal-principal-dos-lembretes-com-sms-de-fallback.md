# ADR-014: WhatsApp (Cloud API direta) como canal principal dos lembretes, com SMS de fallback e opt-in

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - Amends: [ADR-005: SMS via Twilio como canal dos lembretes](ADR-005-sms-via-twilio-como-canal-dos-lembretes.md)
  - Depends on: [ADR-006: Interface `CanalLembrete`: o job não chama o provedor direto](ADR-006-interface-canal-lembrete-para-os-provedores.md)

## Contexto

Desde 2020 as clínicas pediam WhatsApp ("muitas pedem WhatsApp, mas sei que isso é mais complicado", Helena Duarte, `contexto/slack/arquitetura.md`, 2020-03-10 10:06). Na época foi escolhido o SMS (ADR-005), com uma interface `CanalLembrete` para que o WhatsApp entrasse depois ("quando vier whatsapp é só mais uma", Rafael Lima, `contexto/slack/arquitetura.md:57`, 2020-03-10 10:24; ADR-006). Rafael Lima descreveu o SMS, em 2023, como "caro por mensagem", e o paciente "lê muito menos" do que no WhatsApp (`contexto/slack/geral.md`, 2023-09-12 10:18).

O registro da decisão é o anúncio de Rafael em 2023-09-12 10:00: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback", depois de um piloto de 40 clínicas em julho e agosto, no qual "faltas caíram de 18% pra 11%" (10:00 e 10:02).

## Opções consideradas

Thiago Fonseca perguntou, "de quem chegou depois", por que não ficar só no SMS e por que direto na Cloud API da Meta e não num provedor intermediário (BSP) (10:15 e 10:20).

1. **Ficar só no SMS.** Descartada: "o SMS é o 18% do piloto", é caro por mensagem e o paciente lê muito menos que no WhatsApp (Rafael, 10:18).
2. **WhatsApp por um BSP.** Descartada. Juliana Prado: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (10:24).
3. **WhatsApp direto na Cloud API da Meta, com SMS de fallback.** Escolhida. Rafael: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (10:25).

## Decisão

O WhatsApp passa a ser o canal principal dos lembretes em todas as clínicas, pela Cloud API da Meta, e o SMS (Twilio) vira fallback. Regras do anúncio (10:01): o WhatsApp só vai para o paciente com `aceita_whatsapp` marcado; "sem aceite, ou se a mensagem falhar, sai SMS como antes". Marcos Teixeira: "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (10:05). Beatriz Nogueira: o aceite fica no cadastro do paciente no painel, e "no app entra na próxima versão" (10:09).

Implementação nos commits:

- `174d1ba` (2023-09-05, "feat: canal de whatsapp pela cloud api"): cria `app/Lembretes/Canais/WhatsAppCloud.php` e a seção `whatsapp` de `config/lembretes.php`.
- `e1dc55f` (2023-09-06, "feat: opt-in de whatsapp no cadastro do paciente"): campo `aceita_whatsapp` em `app/Models/Paciente.php` e a migration `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- `16d93d2` (2023-09-12, "feat: whatsapp como canal principal com fallback para sms"): cria `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php`, e acrescenta duas linhas em `app/Lembretes/CanalLembrete.php`.
- `0e38e8f` (2023-09-19, "test: fallback dos canais de lembrete").

No HEAD, `config/lembretes.php` tem `'canais' => ['whatsapp', 'sms']`, e `FabricaDeCanais` monta a cadeia nessa ordem; `CanalComFallback` pula o canal que não aceita o paciente e tenta o seguinte quando um deles falha, e só lança `FalhaNoEnvioDoLembrete` se nenhum enviar.

## Consequências

### Positivas

- No piloto de 40 clínicas, as faltas caíram de 18% para 11% (Slack #geral, 2023-09-12 10:02). Helena pediu o WhatsApp desde 2020.
- O job quase não mudou, porque o canal entrou atrás da interface de 2020: "a interface de 2020 se pagou" (Juliana, 10:06; Marcos, 10:05).
- O SMS continua como rede de segurança quando o paciente não aceitou o WhatsApp ou o envio falha (Rafael, 10:01).

### Negativas

- O envio por WhatsApp depende de um template aprovado no gerenciador da Meta e de uma chamada HTTP por lembrete (Rafael, 10:25).
- O WhatsApp depende de aceite do paciente, que no painel fica no cadastro (`aceita_whatsapp`); no app, a fonte diz só que "entra na próxima versão" (Beatriz, 10:09).
- A escolha do canal continua global, e não por clínica, o que já era a regra do SMS (ADR-005).

## Evidências

- Commits que implementam: `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`.
- Arquivos no HEAD: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/CanalLembrete.php`, `config/lembretes.php`, `app/Models/Paciente.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).

## Divergências entre fontes

- **Piloto e commits.** O Slack de 2023-09-12 diz que o piloto de 40 clínicas rodou em julho e agosto, mas o primeiro commit do canal de WhatsApp é de 2023-09-05 (`174d1ba`) e o opt-in, de 2023-09-06 (`e1dc55f`). Não dá para reconciliar: o piloto não tem commit no histórico e as fontes não dizem como rodou (ver Needs Input). Adotado o Slack para o piloto e os commits para a implementação que está no HEAD.
- **Data.** O anúncio e `16d93d2` são do mesmo dia, 2023-09-12; os primeiros commits são de uma semana antes. Adotada a data do anúncio, que registra a decisão de tornar o WhatsApp o canal principal.
- **Estado do e-mail.** `docs/ARQUITETURA.md` (2019) descreve o e-mail como o canal; o HEAD não o tem mais (ver Needs Input). Adotado o código.

## Needs Input

- Como o piloto de julho e agosto rodou: quais clínicas, com que código, e quando foi decidido fazê-lo. A decisão de pilotar é anterior ao anúncio, e nenhuma fonte a registra.
- Quais BSPs foram comparados e quais preços. Juliana diz só "olhamos dois BSPs".
- O e-mail nunca esteve na cadeia de canais. O e-mail deixou de ser o canal padrão em `ecca671` (2020-03-16), pela decisão da ADR-005. Em `16d93d2` a opção `LEMBRETES_CANAL=email` acabou e a cadeia nasceu só com `whatsapp` e `sms`. Falta saber por que o e-mail não entrou como fallback e por que o arquivo foi apagado em `5b4aca3`. Esse commit (2023-12-05, "chore: remove canal de e-mail dos lembretes") só apagou o arquivo sem uso, `app/Lembretes/Canais/EmailCanal.php` (existe só na história da main). O anúncio de 2023-09-12 não menciona o e-mail e nenhuma fonte dá o motivo.
- Se o aceite do WhatsApp entrou no app do paciente na "próxima versão". O app não está no repositório.
