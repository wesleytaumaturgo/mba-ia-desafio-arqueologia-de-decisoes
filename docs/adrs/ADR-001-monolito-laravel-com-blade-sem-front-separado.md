# ADR-001: Monólito Laravel com telas em Blade, sem front-end separado

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma. A [ADR-007](ADR-007-api-rest-versionada-na-url-no-mesmo-monolito.md) declara que depende desta.

## Contexto

A reunião de kickoff técnico de 2019-04-02 (Helena Duarte, Rafael Lima e Juliana Prado) fixou o prazo do MVP em três meses, com as três clínicas parceiras usando em produção no começo de julho, e o prazo foi tratado como inegociável porque a primeira mensalidade das parceiras começa a contar em julho. As telas do MVP eram agenda por profissional, cadastro de pacientes, marcação, remarcação e cancelamento pela recepção, lembrete por e-mail e relatório mensal simples. App para o paciente ficou fora do MVP (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2).

Os motivos registrados na ata para a forma de construir o sistema: o time (Rafael e Juliana) domina PHP e Laravel; com três meses não havia espaço para aprender stack nova nem para manter dois projetos (API e front); as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

## Opções consideradas

1. **Monólito PHP com Laravel e telas renderizadas no servidor em Blade, sem front separado.** Escolhida.
2. **Back-end em Node com uma SPA em React.** Descartada na ata porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado.

## Decisão

Construir o Horalis como um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado. A ata registra a decisão com a palavra "Decidido" na seção 2.

O primeiro commit do repositório (`c5c258b`, 2019-04-01, "projeto inicial (laravel 5.8)") trouxe o skeleton padrão do Laravel, com `package.json`, `webpack.mix.js` e um componente Vue de exemplo. O commit seguinte (`92b00f0`, 2019-04-01, "remove frontend do skeleton, vamos de blade puro") apagou esse front do skeleton. O layout do painel nasceu em Blade em `5a498bb` (2019-04-04, "layout base do painel"), que cria `resources/views/layouts/painel.blade.php`; é o primeiro commit que implementa a decisão depois da ata de 2019-04-02. As telas da agenda são servidas por controllers do próprio monólito (`app/Http/Controllers/AgendaController.php`). O documento de arquitetura de 2019 descreve a mesma forma: "Não existe front-end separado nem build de JavaScript: cada tela é uma view Blade" (`docs/ARQUITETURA.md`, seção Visão geral).

## Consequências

### Positivas

- Um único projeto para manter, dentro do prazo de três meses; o time trabalhou numa stack que já dominava (ata, seção 2).
- O MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura, `contexto/slack/arquitetura.md`, mensagem de 2019-07-01 09:00).
- O painel continua em Blade no HEAD (`resources/views/layouts/painel.blade.php`).

### Negativas

- Não há interface dinâmica separada: a ata aceita isso porque as telas do MVP são formulários e listagens. A própria ata registra que Rafael comentou que pode fazer sentido rever a escolha "se houver app ou front mais rico, mas não agora".
- Quando o app do paciente foi planejado, em 2021-02-17, Beatriz Nogueira perguntou se "hoje tudo é Blade" e Rafael confirmou, decidindo que a API ficaria no mesmo monólito, em `routes/api.php` (Slack #arquitetura, 2021-02-17 10:02 e 10:03). Esse desdobramento está na ADR-007.

## Evidências

- Commits: `5a498bb` (implementa, 2019-04-04); `c5c258b` e `92b00f0` (anteriores à ata, 2019-04-01).
- Arquivos: `resources/views/layouts/painel.blade.php`, `app/Http/Controllers/AgendaController.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `contexto/slack/arquitetura.md`.

## Divergências entre fontes

- **Data de início.** A ata é de 2019-04-02 e diz que Rafael criaria o repositório e o projeto Laravel "até 05/04", mas `c5c258b` e `92b00f0` são de 2019-04-01, um dia antes da reunião. Adotada a data da ata (2019-04-02) como a data da decisão, porque é o único documento que registra a decisão como "Decidido" e traz os motivos; os commits de 2019-04-01 ficam como evidência de que o código começou um dia antes, e o commit que implementa a decisão depois da ata é `5a498bb` (2019-04-04). A ata não explica a diferença.
- **Versão do Laravel.** `docs/ARQUITETURA.md` descreve Laravel 5.8, o que era verdade em 2019 (`c5c258b`). O HEAD está em Laravel 10 (`composer.json`). Este ADR trata da forma do sistema (monólito com Blade), não da versão do framework.

## Needs Input

- Nenhum item estrutural. A ata traz decisão, alternativa e motivos.
- A ata cita Postgres, VPS e SMTP do provedor como "outros pontos de stack" sem alternativas nem motivos; por isso não são decisões registradas aqui. O Postgres está avaliado como [D15 no índice](README.md#candidatos-descartados); a VPS é contexto da [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md); o SMTP era "por enquanto" (`contexto/atas/2019-04-02-kickoff-tecnico.md:49`).
