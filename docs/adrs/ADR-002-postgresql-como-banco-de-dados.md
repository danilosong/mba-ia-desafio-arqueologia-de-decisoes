# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. A ata do kickoff registra a escolha apenas em "Outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, item 2). O commit inicial, um dia antes da reunião, já vem com `DB_CONNECTION=pgsql` no `.env.example` (`c5c258b`).

## Opções consideradas

- **PostgreSQL** (escolhida).
- **Needs Input:** as fontes não registram nenhuma alternativa avaliada. A ata só diz que o Postgres "já" estava configurado; não há discussão anterior nem no Slack (o canal #arquitetura só foi criado em 2019-05-14).

## Decisão

Usar PostgreSQL como banco único da aplicação.

**Needs Input — motivo:** nenhuma fonte diz por que o PostgreSQL foi escolhido. A ata trata a escolha como fato consumado ("o Rafael já deixou configurado") e o Rafael saiu da empresa em 2024-06-28 (`contexto/slack/arquitetura.md`). O que falta saber: qual foi o critério (experiência do Rafael, recursos do Postgres como schemas e `search_path`, custo, outra razão) e se houve alternativa avaliada. Não é possível afirmar, a partir das fontes, que a escolha já tinha em vista o isolamento por schema da [ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md), embora as duas tenham sido registradas na mesma reunião.

## Consequências

### Positivas

- O isolamento por schema com troca de `search_path` ([ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md)) foi construído sobre o PostgreSQL (`docs/ARQUITETURA.md`).
- O banco seguiu o mesmo desde 2019: a migração para a AWS levou o banco para o RDS PostgreSQL (`docs/postmortems/2022-04-12-deploy-travado.md`), e o ambiente de desenvolvimento acompanhou as versões (Postgres 13 em `ea99585`, 15 em `3962b4f`, 16 em `c83bd4a`).

### Negativas

- **Needs Input:** as fontes não registram consequências negativas atribuídas à escolha do banco em si. Os problemas de 2022 (tempo de migration por schema) são atribuídos ao modelo de tenancy, não ao Postgres (ver [ADR-015](ADR-015-schema-unico-com-tenant-id.md)).

## Evidências

- Commits: `c5c258b` (projeto inicial já com `DB_CONNECTION=pgsql`), `c83bd4a` (Postgres 16 no compose).
- Arquivos: `.env.example`, `config/database.php`, `docker-compose.yml`, `docker/postgres/criar-banco-testes.sql`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL").
