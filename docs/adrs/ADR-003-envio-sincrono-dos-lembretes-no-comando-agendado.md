# ADR-003: Envio síncrono dos lembretes dentro do comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Relações:**
  - Superseded by: [ADR-004: Fila Redis e worker dedicado para os lembretes](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

O MVP incluía "lembrete do atendimento para o paciente por e-mail" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1). Na mesma ata, o envio de e-mail ficou no SMTP do provedor da VPS "por enquanto" e os lembretes ficaram como "comando agendado no cron (detalhes com a Juliana)" (seção 2). Em 2019 o sistema atendia três clínicas parceiras.

## Opções consideradas

Nenhuma alternativa foi registrada em 2019. As fontes mostram só a forma escolhida: um comando Artisan agendado, que busca os agendamentos e envia cada e-mail na hora.

## Decisão

Um comando, `lembretes:enviar`, agendado a cada 10 minutos no `app/Console/Kernel.php`, passa por todas as clínicas, pega quem tem atendimento nas próximas 24 horas e envia o e-mail de forma síncrona, com "uma conexão smtp por e-mail" (Slack #arquitetura, 2020-02-11 09:22, Juliana Prado), gravando `lembrete_enviado_em` (Slack #arquitetura, 2019-06-03 15:40; `docs/ARQUITETURA.md`, seção Lembretes). O cron do servidor chama o `schedule:run` a cada minuto.

A decisão de manter o envio síncrono aparece na resposta de Rafael Lima: "por enquanto síncrono mesmo, são 3 clínicas" (Slack #arquitetura, 2019-06-03 15:42). Foi implementada em `2187466` (2019-06-04, "lembrete de consulta por email"), que criou `app/Console/Commands/EnviarLembretes.php` e `app/Mail/LembreteConsulta.php`.

## Consequências

### Positivas

- O lembrete por e-mail entrou no MVP, que foi ao ar para as três parceiras em 2019-07-01 (Slack #arquitetura, 2019-07-01 09:00). Quando Juliana escreveu o comando, com 3 clínicas, ele rodava em cerca de 20 segundos (Slack #arquitetura, 2020-02-11 09:21).

### Negativas

- Em 2020-02-11 a Clínica Movimento reclamou de lembretes recebidos duas ou três vezes. Marcos Teixeira achou no log que o `lembretes:enviar` das 18h tinha levado 14 minutos; como o cron chama a cada 10 minutos, a execução seguinte começava antes de a anterior acabar e as duas pegavam os mesmos agendamentos (Slack #arquitetura, 2020-02-11 09:14 a 09:16).
- Juliana explicou a lentidão: o envio é síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS fica lento à tarde (2020-02-11 09:22).
- O paliativo `withoutOverlapping` foi avaliado e resolvia a duplicação, não o tempo: a execução seguinte só pularia e os lembretes atrasariam (2020-02-11 09:30 a 09:31). A mudança que veio a seguir é a ADR-004.

## Evidências

- Commits: `2187466` (criação), `d79772d` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar", em que o comando deixa de enviar).
- Arquivos: `app/Console/Kernel.php`, `docs/ARQUITETURA.md`. Existiram na história e foram removidos: `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`) e `app/Mail/LembreteConsulta.php` (removido em `850b301`).
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2).

## Divergências entre fontes

- **Data.** O Slack diz "lembrete por e-mail pronto" em 2019-06-03, e o commit `2187466` é de 2019-06-04. Adotada a data do rastro (2019-06-03), que registra a decisão; o commit entra como evidência.
- **Estado atual.** `docs/ARQUITETURA.md` (julho de 2019) ainda descreve o envio síncrono pelo `lembretes:enviar` como vigente. O código e o Slack de 2020 mostram que isso mudou em 2020-02 (`d79772d`). Adotados o código e o Slack; o documento vale como rastro de 2019 e não descreve o sistema de hoje.

## Needs Input

- Não há registro de alternativas avaliadas em 2019 (por exemplo, fila desde o início) nem de por que o envio ficou no comando. Só se sabe o motivo dado por Rafael: eram 3 clínicas.
