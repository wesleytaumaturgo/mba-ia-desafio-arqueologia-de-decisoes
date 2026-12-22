# ADR-006: Interface `CanalLembrete`: o job não chama o provedor direto

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:** nenhuma. A [ADR-005](ADR-005-sms-via-twilio-como-canal-dos-lembretes.md) e a [ADR-014](ADR-014-whatsapp-cloud-api-como-canal-principal-dos-lembretes-com-sms-de-fallback.md) declaram que dependem desta.

## Contexto

Na mesma conversa de 2020-03-10 em que o time decidiu mandar lembretes por SMS (ADR-005), Helena Duarte pediu que o sistema ficasse preparado para o WhatsApp: "e um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`, 2020-03-10 10:22). Até então o job `EnviarLembreteAgendamento` enviava o e-mail diretamente, com a classe `App\Mail\LembreteConsulta` (`2187466` e `2fb26b9`).

## Opções consideradas

1. **O job chama o provedor diretamente** (o Twilio, no caso do SMS). É a alternativa implícita na fala de Rafael Lima: "então o job não chama o Twilio direto". Descartada.
2. **Uma interface com uma implementação por canal.** Escolhida.

As fontes não trazem outra alternativa discutida. Ver Needs Input.

## Decisão

"Cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. Quando vier whatsapp é só mais uma" (Rafael, 2020-03-10 10:24). Rafael fez a interface no mesmo dia e Marcos Teixeira plugou o Twilio por cima (10:30 e 10:31).

No commit `850b301` (2020-03-10, "interface de canal pros lembretes") nasceram `app/Lembretes/CanalLembrete.php`, com os métodos `nome()` e `enviar(Paciente $paciente, $mensagem)`, e a implementação de e-mail `app/Lembretes/Canais/EmailCanal.php`. O mesmo commit alterou o job `app/Jobs/EnviarLembreteAgendamento.php` e o `AppServiceProvider`, e removeu `app/Mail/LembreteConsulta.php` e a view `resources/views/emails/lembrete.blade.php`. O SMS entrou como segunda implementação em `8aad430` (ADR-005).

## Consequências

### Positivas

- Em 2023-09-12, ao anunciar o WhatsApp como canal principal, Marcos disse que o WhatsApp "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job", e Juliana Prado: "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12 10:05 e 10:06).
- A interface continua em `app/Lembretes/CanalLembrete.php` no HEAD.

### Negativas

- As fontes não registram consequência negativa desta decisão.

## Evidências

- Commits: `850b301`, `8aad430`.
- Arquivos no HEAD: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`. Removido na história da main: `app/Lembretes/Canais/EmailCanal.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 10:22 a 10:31), `contexto/slack/geral.md` (2023-09-12).

## Divergências entre fontes

- Nenhuma. O Slack de 2020 e o commit `850b301` coincidem na data e na forma da interface.

## Needs Input

- Não há registro de outra alternativa avaliada para a extensão de canais (por exemplo, um único serviço de envio com `switch`); falta saber se houve.
