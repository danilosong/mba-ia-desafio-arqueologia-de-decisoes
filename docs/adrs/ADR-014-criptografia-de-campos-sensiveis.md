# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com hash HMAC do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO, consultoria externa); implementação com Juliana Prado
- **Relações:** nenhuma

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar deixar de separar as clínicas em schemas e guardar os dados de todas juntos ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)). Rafael e Helena consultaram a DPO, Paula Mendes. A resposta de 2022-05-03 diz que a unificação "não é proibido, mas muda o nível de proteção que hoje vem [...] pela separação" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

A recepção busca pacientes por CPF "o tempo todo", então a solução não podia impedir essa busca.

## Opções consideradas

1. **Confiar só na criptografia em repouso do banco gerenciado**, já ativa na AWS. A DPO explica por que não basta: protege contra "alguém levar o disco ou um backup", mas "não protege contra acesso pela aplicação nem contra consultas: qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro".
2. **Criptografar depois, junto ou após a unificação**, que a DPO não recomenda: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".
3. **Criptografia campo a campo pela aplicação** para notas clínicas e CPF, com uma "impressão digital" do CPF (hash com chave secreta, guardada fora do banco) para a busca, e com a conversão dos dados existentes **antes** da unificação.

## Decisão

Opção 3. Rafael responde em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu", e repassa ao time: "CPF e notas clínicas criptografados campo a campo + hash do CPF para busca, e só depois disso a gente mexe na estrutura do banco" (`contexto/emails/2022-05-03-dpo-criptografia.md`).

A ata de 2022-05-20 detalha a forma: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel e coluna `cpf_hash` com HMAC-SHA256 e chave própria, com os dados existentes convertidos em todos os schemas (`contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração").

Implementação:

- `1be1d22` (2022-05-10): casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; coluna `cpf` passa a `text`;
- `98ff77d` (2022-05-12): `app/Criptografia/HashCpf.php` (`hash_hmac('sha256', ...)` com `config('app.cpf_hash_key')`, vindo de `CPF_HASH_KEY`), coluna `cpf_hash` indexada e busca por CPF pelo hash;
- `1896d92` (2022-05-17): comando `pacientes:criptografar` para converter os dados existentes;
- `0b019de` (2022-05-24): testes de criptografia e de busca por CPF.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê CPF e notas clínicas cifrados; só a aplicação, com a chave, consegue ler.
- A busca por CPF continua funcionando por igualdade no `cpf_hash`.
- Foi a condição que liberou a unificação dos schemas ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)).

### Negativas

- Exigiu converter os dados existentes antes da unificação (`1896d92`), etapa que a ata de 2022-05-20 ainda listava como pendente de confirmação em todos os schemas.
- A busca por CPF passa a depender de uma chave separada (`CPF_HASH_KEY`), que a DPO pediu para ficar fora do banco, "como a chave de criptografia". Riscos de operação dessas chaves estão no [HLD](../HLD.md#10-riscos), por serem observação sobre o código, não consequência registrada nas fontes.
- Recomendações da DPO que não dependem de código (atualizar o RIPD, restringir e registrar o acesso direto ao banco de produção) não têm evidência de cumprimento nas fontes.

## Evidências

- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
