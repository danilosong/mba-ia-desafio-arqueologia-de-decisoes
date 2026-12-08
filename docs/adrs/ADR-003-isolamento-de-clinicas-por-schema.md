# ADR-003: Isolamento das clínicas com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte, com orientação do advogado da empresa (Dr. Otávio)
- **Relações:**
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Helena levou ao kickoff a orientação do advogado da empresa: os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, item 3).

## Opções consideradas

1. **Um schema por clínica** no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A ata registra: "isolamento por **um schema por clínica** no banco [...] A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição."

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica". O `docs/ARQUITETURA.md` (2019) repete o mesmo motivo: "O isolamento por schema existe por causa da LGPD [...] Essa foi a orientação do advogado da empresa." As duas fontes concordam.

Implementação (2019-05):

- `3b304c1` cria a tabela `tenants` (com a coluna `schema`) e o `GerenciadorSchemas`;
- `7a4da6a` separa as migrations da clínica em `database/migrations/tenant` e cria o middleware `DefinirSchemaTenant`, que troca o `search_path` para `clinica_<slug>, public`;
- `797ec44` cria o comando `tenants:migrate`, que roda as migrations da clínica schema por schema;
- `47031f4` cria o comando `tenants:criar` para provisionar clínica nova.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica, que era o objetivo pedido pelo advogado.
- Com poucas clínicas, o custo de migrar era baixo: "em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos" (`docs/postmortems/2022-04-12-deploy-travado.md`).

### Negativas

- Toda migration de tabela de clínica precisava ir para `database/migrations/tenant`; se fosse para a pasta normal, "a tabela é criada só no `public` e a tela quebra" (`docs/ARQUITETURA.md`).
- O tempo de migration cresceu com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 para as clínicas ainda não migradas (postmortem). Ajustes paliativos foram feitos no comando (`6d40f5d` mostra progresso, `827eee1` segue se um schema falhar, `d2bbdab` registra tempo por schema), mas não mudaram a natureza do problema.
- A pergunta sobre em qual schema colocar uma tabela nova apareceu ao menos duas vezes: a tabela de fila (`contexto/slack/arquitetura.md`, 2020-02-12) e a tabela de tokens da API (2021-02-18).

## Substituição

Substituída pela [ADR-015](ADR-015-schema-unico-com-tenant-id.md) (reunião de 2022-05-20). O código foi removido em `827b1b7` (2022-06-28, "refactor: remove schema por clínica"), que apaga `DefinirSchemaTenant`, `TenantsMigrate` e `CriarTenant`, e a coluna `schema` da tabela `tenants` sai na migration `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `827b1b7`.
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14); `docs/postmortems/2022-04-12-deploy-travado.md`.
