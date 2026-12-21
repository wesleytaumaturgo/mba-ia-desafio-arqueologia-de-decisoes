# ADR-015: Remoção do canal de e-mail dos lembretes

- **Status:** Accepted
- **Data:** 2023-12-05
- **Relações:** nenhuma. A ligação com a [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) é inferência, não relação declarada: nenhuma fonte diz que a remoção do e-mail decorre do WhatsApp como canal principal.

> A data é a do commit `5b4aca3`, o único registro da decisão. Nenhuma ata, e-mail ou conversa do Slack a menciona. Ver Needs Input.

## Contexto

O e-mail foi o canal original dos lembretes. O `docs/ARQUITETURA.md` (2019) diz que "os pacientes não acessam o sistema: só recebem os lembretes por e-mail" (linha 9) e que o paciente "recebe um e-mail de lembrete com até 24 horas de antecedência" (linha 49), enviado de forma síncrona pelo SMTP do `.env` (linha 51). Em 2020-03-10 o envio passou a ficar atrás da interface `CanalLembrete` (`850b301`, "interface de canal pros lembretes", ADR-006), e a classe `app/Lembretes/Canais/EmailCanal.php` ficou como uma das implementações, ao lado do SMS (ADR-005).

Em 2023-09-12 o WhatsApp virou o canal principal, com SMS de fallback (ADR-014). O commit `16d93d2` (2023-09-12) mudou `config/lembretes.php` para `'canais' => ['whatsapp', 'sms']` e criou `app/Lembretes/FabricaDeCanais.php`, cujo `match` conhece só `whatsapp` e `sms`. Desde então a fábrica não monta o `EmailCanal`, que continuou no repositório (com o método `aceita` acrescentado por `16d93d2`) até o commit `5b4aca3`.

## Opções consideradas

Nenhuma alternativa foi registrada. As fontes não trazem comparação entre remover o canal, mantê-lo na cadeia como última opção ou deixar a classe sem uso. Ver Needs Input.

## Decisão

Remover o canal de e-mail dos lembretes. O commit `5b4aca3` (2023-12-05, "chore: remove canal de e-mail dos lembretes") apaga `app/Lembretes/Canais/EmailCanal.php` (31 linhas) e não mexe em mais nenhum arquivo.

No HEAD, os canais são `app/Lembretes/Canais/LogCanal.php`, `app/Lembretes/Canais/SmsTwilio.php` e `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php` lista só `whatsapp` e `sms`, e nenhum arquivo em `app/Lembretes/` nem em `config/lembretes.php` cita e-mail.

A relação com a [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) é inferência: a remoção é de 2023-12-05, quase três meses depois do anúncio do WhatsApp (2023-09-12), e o anúncio não menciona o e-mail. Por isso esta ADR não declara relação com a ADR-014 nos metadados.

## Consequências

### Positivas

- Nenhuma fonte registra o benefício esperado ou obtido com a remoção. Ver Needs Input.

### Negativas

- O e-mail deixou de existir como canal de lembrete. Com a cadeia atual (WhatsApp e SMS, ADR-014), um paciente que nenhum dos dois canais aceita ou alcança não recebe o lembrete por outro meio, e `CanalComFallback` lança `FalhaNoEnvioDoLembrete` quando nenhum canal envia.
- O `docs/ARQUITETURA.md` (2019) continua descrevendo o e-mail como o canal dos lembretes e não foi atualizado; ver Divergências.

## Evidências

- Commits: `5b4aca3` (a remoção), `16d93d2` (a cadeia `whatsapp`, `sms` sem o e-mail), `850b301` (a interface `CanalLembrete`, em cuja história nasce o canal de e-mail).
- Arquivos no HEAD: `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php`, `docs/ARQUITETURA.md`. Removido na história da main: `app/Lembretes/Canais/EmailCanal.php`.
- Rastros: `docs/ARQUITETURA.md` (linhas 9, 49 e 51). Nenhum rastro em `contexto/` trata da remoção.

## Divergências entre fontes

- **Canal dos lembretes.** `docs/ARQUITETURA.md` (2019) descreve o e-mail como o canal dos lembretes. O HEAD não o tem mais, e o histórico mostra a remoção em `5b4aca3`. Adotados o código e o histórico; o documento vale só como rastro de 2019.

## Needs Input

- **Por que o canal de e-mail foi removido.** Nenhuma fonte dá o motivo, e o commit não tem corpo.
- **Quais alternativas foram avaliadas**, como manter o e-mail na cadeia como última opção.
- **Quem decidiu e quando.** Só existe o commit de 2023-12-05; a data da decisão pode ser anterior.
- **Se a remoção decorre da [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md).** É o que a ordem dos fatos sugere, mas nenhuma fonte o afirma.
