# ADR-010: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - Depends on: [ADR-009: Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md). Fonte: `contexto/slack/arquitetura.md:123` ("eu crio o bucket com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele"): o bucket e a role da aplicação são criados na AWS, a infraestrutura da migração.
  - Relates to: [ADR-011: Sessões no Redis](ADR-011-sessoes-no-redis.md)

## Contexto

Em 2019, os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor, em storage/app/anexos, e o download passava pelo Laravel (`GET /anexos/{id}`), que conferia o login antes de entregar o arquivo (`docs/ARQUITETURA.md`, seção Anexos; `33e9bfb`, 2019-06-07, "upload de anexos no agendamento").

Em 2021-08-09, Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame subido de manhã dava 404 ao abrir, reproduzível "uma vez sim, uma vez não". Juliana Prado explicou: o anexo vai para storage/app/anexos, disco local do servidor, e "upload caiu numa instância e o download na outra" (`contexto/slack/arquitetura.md`, 2021-08-10 09:12 a 10:45). Rafael Lima mandou tirar a segunda instância por enquanto e Thiago a removeu (10:50 e 10:51).

## Opções consideradas

1. **Voltar a uma única instância.** Foi feito de imediato, "por enquanto", como contenção (10:50 e 10:51). Não foi a decisão: a segunda instância voltou ao balanceador em 2021-08-18 (08:50).
2. **Anexos no S3, com download por URL pré-assinada.** Escolhida.

As fontes não trazem outra alternativa discutida (por exemplo, disco compartilhado entre as instâncias). Ver Needs Input.

## Decisão

"Anexos vão pro S3. Download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. O arquivo nunca fica público" (Rafael, 2021-08-10 11:05).

Divisão do trabalho no Slack (11:08 a 11:12):

- Thiago: o bucket, com bloqueio de acesso público e criptografia, e uma role da aplicação só com `put` e `get` nele (bucket e role prontos em produção em 2021-08-12 10:15); o disco `s3` e um serviço S3 local no compose de desenvolvimento (minio); e um comando para copiar o que estava em storage/app/anexos.
- Juliana: o código de upload e de download.

Commits:

- `72295a3` (2021-08-10, "feat: disco s3 e serviço s3 local no compose").
- `1eec607` (2021-08-11, "feat: anexos no s3 com url temporária"), de onde nasce `app/Anexos/ArmazenamentoAnexos.php`.
- `220dd2e` (2021-08-12, "chore: comando para migrar anexos locais para o s3"), que cria `app/Console/Commands/MigrarAnexosParaS3.php`; o comando copia arquivo por arquivo e atualiza o caminho no banco (Slack, 2021-08-12 11:40).
- `6ac7756` (2021-08-24, "fix: content-type dos anexos").

No HEAD, `app/Anexos/ArmazenamentoAnexos.php` usa o disco `s3` e gera a URL com `temporaryUrl` válida por 10 minutos (`VALIDADE_MINUTOS = 10`).

## Consequências

### Positivas

- Em 2021-08-18, Thiago informou: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador"; Marcos Teixeira testou upload e download alternando de instância, "tudo ok" (08:50 e 10:02). Em 2021-08-19, Juliana apagou os arquivos do disco local depois de conferir as contagens (11:40).
- O arquivo "nunca fica público" e o download vale por poucos minutos (Rafael).

### Negativas

- Foi preciso migrar cerca de 41 mil arquivos existentes, com um comando próprio (`220dd2e`) e uma conferência de contagens antes de apagar o disco local.
- O ambiente de desenvolvimento passou a precisar de um serviço S3 local (minio no compose na época, `72295a3`).

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `33e9bfb`.
- Arquivos no HEAD: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `docker-compose.yml`, `docs/ARQUITETURA.md`. Removido na história da main: `app/Console/Commands/MigrarAnexosParaS3.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).

## Divergências entre fontes

- **Onde ficam os anexos.** `docs/ARQUITETURA.md` (2019) diz que ficam em disco local (storage/app/anexos, disco `anexos`) e que o download passa pelo Laravel. O Slack de 2021-08-10 e o código (`app/Anexos/ArmazenamentoAnexos.php`) mostram o S3. Adotados o Slack e o código; o documento descreve o estado anterior.
- **Serviço S3 local.** O Slack e `72295a3` falam em minio no compose de desenvolvimento; o `docker-compose.yml` do HEAD usa adobe/s3mock. É detalhe do ambiente de desenvolvimento e não altera a decisão; para o estado atual vale o HEAD.

## Needs Input

- Não há registro de alternativas ao S3 (disco compartilhado, por exemplo) nem do motivo de escolher o S3 em vez de outro armazenamento; as fontes só mostram a escolha, tomada no mesmo dia do incidente.
- A fonte diz "expirando em poucos minutos"; o valor de 2021 não consta de rastro. O de hoje é 10 minutos, no HEAD.
