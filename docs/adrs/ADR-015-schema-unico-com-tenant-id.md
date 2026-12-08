# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md)
  - depends on [ADR-014](ADR-014-criptografia-de-campos-sensiveis.md)

## Contexto e problema

Em 2022-04-12, o deploy da release 2.14 exigiu uma coluna nova em `agendamentos` de todos os schemas de clínica. O `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas cujos schemas ainda não tinham sido migrados ficaram com erro 500 no painel e no app (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy".

Na reunião de 2022-05-20, Rafael enunciou os dois problemas que qualquer opção precisava resolver: (1) o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023); (2) durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo (`contexto/atas/2022-05-20-reuniao-tenancy.md`).

## Opções consideradas

1. **(a) Manter um schema por clínica, migrando em paralelo** (protótipo da Juliana: 8 processos reduziriam 5h30 para ~50 min).
2. **(b) Um banco por clínica** (levantada pelo Thiago por completude).
3. **(c) Schema único com Row Level Security (RLS) do Postgres** (proposta da Beatriz).
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (proposta do Rafael e do Marcos).

## Decisão

Opção (d), conforme a ata: todas as tabelas da clínica ganham `tenant_id`; uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API); o `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal. Motivo: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

Motivos dos descartes, segundo a ata:

- (a) "Só reduz o tempo; não muda a natureza do problema": o tempo continua crescendo, o estado misto continua existindo e o paralelismo é limitado pela carga do banco; índices em paralelo em tabelas grandes podem derrubar o desempenho;
- (b) piora a migração (380 bancos) e complica custo e gestão de conexões, e "o limite de conexões do RDS já é uma preocupação hoje";
- (c) conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e ver dados de outra clínica) e "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

**Condição:** a unificação só começaria depois de estar em produção a criptografia de campos pedida pela DPO ([ADR-014](ADR-014-criptografia-de-campos-sensiveis.md)), com os dados existentes convertidos.

Implementação: `396964c` (escopo global e trait), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove o schema por clínica). A janela de migração em produção foi num sábado e foi dada como concluída em 2022-06-27: "janela de sábado concluída, contagens batendo em todas as tabelas" (Thiago). Na API, a clínica passou a ser identificada pelo dono do token em `9356b12` (2022-07-12).

## Divergência entre fontes sobre o motivo

- **Ata de 2022-05-20 (Marcos Teixeira, redator):** o motivo é o deploy. A economia de RDS aparece como "efeito colateral bem-vindo" citado pelo Thiago, mas "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **#geral, 2023-10-17:** Helena, montando uma apresentação para o conselho, afirma que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Motivos: (1) é o registro formal e contemporâneo da reunião em que a decisão foi tomada, com as opções e os responsáveis; (2) ela trata explicitamente a economia e a descarta como motivo, por pedido do decisor; (3) o postmortem que originou a reunião e a sua ação ("Avaliar o modelo de multi-tenancy") tratam só do deploy; (4) a mensagem de 2023 é de memória, um ano e meio depois, e a concordância do Thiago confirma que a conta caiu (um efeito), não que a economia tenha motivado a escolha. O registro de que a conta de infraestrutura caiu fica como consequência.

## Consequências

### Positivas

- Uma migration roda uma vez para todas as clínicas; não há mais estado misto entre clínicas durante o deploy.
- Provisionar clínica nova deixa de exigir criar schema (o `tenants:criar` foi removido em `827b1b7`).
- Menos conexões e metadados no banco; segundo o Thiago (2023-10-17), a conta de infraestrutura "caiu bastante" depois da unificação.

### Negativas

- A separação física deixa de existir: o isolamento depende do escopo global. Uma consulta que fuja dele (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações registradas na ata: testes de isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) e revisão obrigatória desses usos.
- A ata previa que os jobs carregariam o `tenant_id` no payload; a conferência do código no HEAD mostra outra coisa, registrada como risco no [HLD](../HLD.md#10-riscos).
- A reescrita do `lembretes:enfileirar` na unificação introduziu um erro de fuso (lembretes saindo 3 h adiantados), corrigido em `81c9949` (`contexto/slack/geral.md`, 2022-11-08).

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`.
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-06-27); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
