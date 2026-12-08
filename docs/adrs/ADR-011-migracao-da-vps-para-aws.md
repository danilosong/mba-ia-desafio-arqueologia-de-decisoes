# ADR-011: Migração da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-05-11
- **Decisores:** Needs Input (a migração é anunciada por Rafael Lima; não há registro de quem decidiu nem quando)
- **Relações:**
  - relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Até 2021 a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, deploy por `scripts/deploy.sh` via SSH e backup feito pelo provedor (`docs/ARQUITETURA.md`, seção "Infraestrutura"; `contexto/atas/2019-04-02-kickoff-tecnico.md`, item 2). Em 2020-02-12, ao escolher a fila, Rafael registrou: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

A decisão de sair da VPS aparece nas fontes **só depois de executada**: "pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (Rafael, `contexto/slack/arquitetura.md`, 2021-06-07).

## Opções consideradas

- **AWS com banco e Redis gerenciados** (RDS PostgreSQL e ElastiCache), aplicação e worker em instâncias/contêineres (escolhida).
- **Needs Input:** nenhuma fonte registra as alternativas avaliadas (continuar na VPS, VPS maior, outro provedor de nuvem) nem a comparação entre elas. A discussão, se houve, não está no #arquitetura nem nas atas exportadas.

## Decisão

Migrar a produção para a AWS, usando serviços gerenciados para banco (RDS PostgreSQL) e Redis (ElastiCache). O estado resultante é descrito no postmortem de 2022: Postgres gerenciado (RDS), duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, Redis gerenciado (ElastiCache) para fila e sessões, Sentry para erros e deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`).

A data registrada é a do commit `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer": `TrustProxies` passa a confiar em `'*'` e o log vai para `stderr`). **Atenção:** a ligação desse commit com a AWS é inferência, não fonte: a mensagem não cita a AWS; ele foi escolhido porque prepara a aplicação para o balanceador que o postmortem descreve na AWS e é o registro mais antigo compatível com a migração. A data real da decisão é Needs Input. A migração terminou em 2021-06-04 (a "sexta" da mensagem de 2021-06-07). Seguiram-se `cad4e26` (2021-06-08, remove o script de deploy, o crontab e o supervisor da VPS), `d93c79b` (2021-06-15, scheduler em contêiner próprio com `schedule:work`) e `3f8c39d` (2021-06-22, rota `/health`).

**Needs Input — motivo e data da decisão:** as fontes não dizem por que a empresa saiu da VPS nem quando isso foi decidido. Fatos anteriores que podem estar relacionados, mas que **nenhuma fonte liga à migração**: o Postgres "apertado na VPS de tarde" (2020-02-12), o SMTP da VPS lento (2020-02-11) e o disco da VPS a 85% (2020-05-06). Não é possível afirmar que algum deles tenha sido o motivo. Também falta saber se a reavaliação do SQS prometida em 2020 aconteceu: a fila continuou em Redis, agora no ElastiCache.

## Consequências

### Positivas

- Banco e Redis passam a ser gerenciados; a criptografia de disco do banco gerenciado foi citada pela DPO em 2022 (`contexto/emails/2022-05-03-dpo-criptografia.md`).
- Permitiu escalar a aplicação horizontalmente: a segunda instância atrás do balanceador entrou em 2021-08-09 (`contexto/slack/arquitetura.md`, 2021-08-10).
- Abriu caminho para o armazenamento de anexos no S3 ([ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md)) e para as sessões no ElastiCache ([ADR-013](ADR-013-sessoes-e-cache-no-redis.md)).
- O crontab da VPS foi removido (`cad4e26`) e, no compose de desenvolvimento, o scheduler ganhou contêiner próprio com `schedule:work` (`d93c79b`); o worker já era dedicado desde 2020 ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

### Negativas

- Mais de uma instância expôs o estado local que existia no disco do servidor: anexos sumindo e usuários deslogados em 2021-08-10 ([ADR-005](ADR-005-anexos-em-disco-local.md)).
- O limite de conexões do RDS virou preocupação (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
- A infraestrutura de produção não está descrita no repositório (não há IaC nem pipeline versionados); o que se sabe dela vem do postmortem e do Slack.

## Evidências

- Commits: `69b2887`, `cad4e26`, `d93c79b`, `3f8c39d`.
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh`, `scripts/crontab`, `docker-compose.yml`, `routes/web.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura"); `docs/ARQUITETURA.md` (seção "Infraestrutura").
