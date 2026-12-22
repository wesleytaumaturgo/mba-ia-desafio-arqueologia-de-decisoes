# ADR-012: Criptografia de CPF e notas clínicas por campo, com hash do CPF para a busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** nenhuma. A [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) declara que depende desta.

## Contexto

Em 2022-05-02 (a "call de ontem" do e-mail de 05-03), Rafael Lima e Helena Duarte consultaram a DPO, Paula Mendes (consultoria externa), sobre unificar os dados das clínicas numa base só. Ela respondeu por escrito em 2022-05-03, 17:42: unificar "não é proibido, mas muda o nível de proteção que hoje vem 'de graça' pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`). Nessa data cada clínica ainda tinha o seu schema (ADR-002); o que a DPO avaliava era a unificação que viria a ser a ADR-013.

A orientação dela tinha quatro pontos: (1) notas clínicas (dado de saúde, sensível) e CPF gravados já criptografados pela aplicação, campo a campo; (2) a criptografia em repouso do banco gerenciado na AWS, já ativa, "não basta", porque protege contra levarem o disco ou um backup, não contra acesso pela aplicação, consultas ou rotinas com acesso ao banco; (3) a busca por CPF, que a recepção faz "o tempo todo", precisa continuar funcionando; (4) unificar só depois de a criptografia estar em produção e os dados existentes convertidos.

## Opções consideradas

1. **Manter só a criptografia em repouso do RDS.** Descartada pela DPO: protege "contra outro tipo de risco" e deixa os dados em texto claro para quem consulta o banco ou para uma consulta que traga registros de outra clínica (ponto 2 do e-mail).
2. **Criptografar campo a campo depois da unificação ("criptografar depois").** Descartada pela DPO: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'" (ponto 4).
3. **Criptografar campo a campo antes de unificar, com um hash com chave do CPF ao lado, para a busca.** Escolhida. A DPO descreveu o hash como "uma espécie de impressão digital" do CPF, calculado com uma chave secreta, sempre igual para o mesmo CPF e que não permite voltar ao número; a chave "deve ficar separada do banco, como a chave de criptografia" (ponto 3).

As fontes não trazem outra forma de manter a busca por CPF (por exemplo, um índice cego diferente do HMAC).

## Decisão

"Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (Rafael Lima, resposta à DPO, 2022-05-04 09:15). Rafael encaminhou o resumo ao time às 09:21 e levou o tema para a reunião de 2022-05-20 (`contexto/emails/2022-05-03-dpo-criptografia.md`).

A ata de 2022-05-20 fixa os termos técnicos: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel, coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca por CPF, e os dados existentes convertidos em todos os schemas (`contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração").

Implementação nos commits:

- `1be1d22` (2022-05-10, "feat: criptografia de cpf e notas clínicas"): cast `encrypted` em `cpf` (`app/Models/Paciente.php`) e em `notas_clinicas` (`app/Models/Agendamento.php`), e a migration, criada em `database/migrations/tenant/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php` (a pasta `tenant/` era a das migrations por schema de clínica). Ela só foi para `database/migrations/` em `08fab1a` (2022-06-09, "feat: tabelas da clínica no schema public com tenant_id"); o caminho no HEAD é `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.
- `98ff77d` (2022-05-12, "feat: busca de paciente por cpf com hash"): cria `app/Criptografia/HashCpf.php`, a migration, criada em `database/migrations/tenant/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php` (movida para `database/migrations/` em `08fab1a`; o caminho no HEAD é `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`), e a busca por CPF em `app/Http/Controllers/PacienteController.php`; a chave entra em `config/app.php` e no `.env.example`.
- `1896d92` (2022-05-17, "chore: comando para criptografar dados existentes"): cria `app/Console/Commands/CriptografarDadosPacientes.php`.
- `0b019de` (2022-05-24, "test: criptografia de campos e busca por cpf"): `tests/Feature/CriptografiaTest.php` e `tests/Unit/HashCpfTest.php`.

No HEAD, `app/Models/Paciente.php` tem `'cpf' => 'encrypted'` e gera o `cpf_hash` ao salvar quando o CPF muda; `app/Models/Agendamento.php` tem `'notas_clinicas' => 'encrypted'`; `app/Criptografia/HashCpf.php` calcula `hash_hmac('sha256', <só os dígitos do CPF>, config('app.cpf_hash_key'))`, e `config/app.php` lê essa chave de `CPF_HASH_KEY`.

## Consequências

### Positivas

- Quem olha a tabela diretamente vê só o texto embaralhado; só a aplicação, com a chave, lê (e-mail da DPO, ponto 1).
- A busca por CPF continua funcionando, comparando o `cpf_hash` (ponto 3).
- Cumpre a parte dos casts e do `cpf_hash` da condição que a ata de 2022-05-20 impôs à unificação dos schemas (ela "só começa depois" de a criptografia estar em produção, ADR-013): os dois estão em produção desde 2022-05-17, segundo a ata. A condição também exige os dados existentes convertidos em todos os schemas, e nenhuma fonte confirma isso (ver Needs Input).

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente; foi preciso uma coluna extra (`cpf_hash`) mantida junto com ele (e-mail da DPO, ponto 3; `98ff77d`).
- Os dados que já existiam tiveram de ser convertidos com um comando próprio, `CriptografarDadosPacientes` (ata de 2022-05-20; `1896d92`).
- A busca passa a depender de uma chave secreta separada, `CPF_HASH_KEY` (`config/app.php`).

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos no HEAD: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `config/app.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03 e 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").

## Divergências entre fontes

- **Data.** A decisão é registrada no e-mail de Rafael de 2022-05-04, e o primeiro commit é de 2022-05-10 (`1be1d22`). Adotada a data do e-mail, que registra o aceite; os commits são a implementação.
- **Quando entrou em produção.** A ata de 2022-05-20 diz que os casts e o `cpf_hash` "já estão em produção desde 17/05" (Rafael e Juliana). Os commits são de 2022-05-10 (`1be1d22`), 2022-05-12 (`98ff77d`) e 2022-05-17 (`1896d92`); o histórico não traz data de deploy. Não há conflito, mas a data de 17/05 como entrada em produção vem só da ata.

## Needs Input

- Onde a chave do `cpf_hash` e a chave de criptografia ficam em produção e como são rotacionadas. A DPO pediu chave "separada do banco"; no HEAD o código só lê `CPF_HASH_KEY` do ambiente (`config/app.php`), e nenhuma fonte descreve o procedimento.
- Se a conversão dos dados existentes (`cpf` e `notas_clinicas`) foi confirmada em todos os schemas. A ata de 2022-05-20 diz "falta confirmar" e atribui a Juliana Prado, com prazo em 2022-05-27; nenhuma fonte registra a confirmação.
- Se as demais recomendações da DPO foram feitas: atualizar o relatório de impacto (RIPD de 2021) e restringir e registrar o acesso direto ao banco de produção. A ata só registra "Avisar a Paula para atualizar o RIPD", após a data da migração.
