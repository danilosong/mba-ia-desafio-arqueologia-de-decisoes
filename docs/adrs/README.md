# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o formato MADR, com status, data da decisão, relações e evidências (hash de commit, caminho de arquivo e rastro de onde saiu o porquê). O que as fontes não respondem está marcado como **Needs Input**.

Para o retrato do sistema **hoje**, leia o [HLD](../HLD.md) e os [diagramas C4](../c4/).

## Linha do tempo

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 | — |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 | — |
| [ADR-003](ADR-003-isolamento-de-clinicas-por-schema.md) | Isolamento das clínicas com um schema PostgreSQL por clínica | Superseded | 2019-04-02 | depends on 002; superseded by 015 |
| [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Envio síncrono de lembretes por comando agendado no cron | Superseded | 2019-06-03 | superseded by 006 |
| [ADR-005](ADR-005-anexos-em-disco-local.md) | Anexos guardados no disco local do servidor | Superseded | 2019-06-07 | superseded by 012 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | 2020-02-12 | supersedes 004 |
| [ADR-007](ADR-007-interface-canal-lembrete.md) | Interface `CanalLembrete` para desacoplar o envio de lembretes do canal | Accepted | 2020-03-10 | — |
| [ADR-008](ADR-008-lembretes-por-sms-com-twilio.md) | Lembretes por SMS com o provedor Twilio | Accepted | 2020-03-10 | depends on 007; amended by 016 |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | API REST no próprio monólito, com a versão na URL (`/api/v1`) | Accepted | 2021-02-17 | depends on 001 |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 | depends on 009 |
| [ADR-011](ADR-011-migracao-da-vps-para-aws.md) | Migração da VPS para a AWS com serviços gerenciados | Accepted | 2021-05-11 | relates to 006 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md) | Anexos no S3, com download por URL pré-assinada temporária | Accepted | 2021-08-10 | supersedes 005; depends on 011 |
| [ADR-013](ADR-013-sessoes-e-cache-no-redis.md) | Sessões (e cache) da aplicação no Redis | Accepted | 2021-08-10 | depends on 006; relates to 012 |
| [ADR-014](ADR-014-criptografia-de-campos-sensiveis.md) | Criptografia em nível de campo para CPF e notas clínicas, com hash HMAC do CPF | Accepted | 2022-05-04 | — |
| [ADR-015](ADR-015-schema-unico-com-tenant-id.md) | Schema único com coluna `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | supersedes 003; depends on 014 |
| [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 | amends 008; depends on 007 |

### Leitura por fase

- **2019, MVP em três meses:** monólito Laravel/Blade (001), PostgreSQL (002), um schema por clínica por causa da LGPD (003), lembretes síncronos no cron (004) e anexos no disco local (005).
- **2020, crescimento dos lembretes:** fila Redis com worker (006, substitui 004), interface de canal (007) e SMS via Twilio (008).
- **2021, app do paciente e nuvem:** API REST `/api/v1` (009) com Sanctum (010), migração para a AWS (011) e, com duas instâncias, anexos no S3 (012, substitui 005) e sessões no Redis (013).
- **2022, depois do deploy de 5h30:** criptografia de campos exigida pela DPO (014) como condição para o schema único com `tenant_id` (015, substitui 003).
- **2023:** WhatsApp como canal principal com SMS de fallback (016, emenda 008).
- **2024–2025:** o histórico tem só manutenção, correções e refatorações; nenhuma nova decisão arquitetural foi encontrada (ver candidatos abaixo).

### Onde as fontes não respondem (Needs Input)

| ADR | O que falta saber |
|-----|-------------------|
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | Por que PostgreSQL e se houve alternativa ("o Rafael já deixou configurado"). |
| [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Se outra forma de envio foi avaliada em 2019. |
| [ADR-005](ADR-005-anexos-em-disco-local.md) | Por que disco local; alternativas; quem decidiu; vantagens consideradas. |
| [ADR-008](ADR-008-lembretes-por-sms-com-twilio.md) | Outros provedores de SMS comparados e custo considerado. |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | Por que o GraphQL previsto em 2019 foi abandonado; se as mudanças dentro da v1 foram avaliadas quanto à compatibilidade. |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | Se a ausência de expiração dos tokens é intencional. |
| [ADR-011](ADR-011-migracao-da-vps-para-aws.md) | Motivo, data, decisores e alternativas da saída da VPS. |
| [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md) | Outras alternativas para compartilhar arquivos entre instâncias. |
| [ADR-013](ADR-013-sessoes-e-cache-no-redis.md) | Por que o cache também foi para o Redis; outras opções para sessão; consequências negativas. |
| [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | Por que o WhatsApp exige opt-in (`aceita_whatsapp`). |

### Onde as fontes divergem

- [ADR-015](ADR-015-schema-unico-com-tenant-id.md): a ata de 2022-05-20 diz que o motivo da unificação é o deploy e que a economia de RDS "não foi motivo da escolha"; em 2023-10-17, no #geral, Helena diz que a unificação "foi pra economizar no RDS" e Thiago concorda. A ADR adota a ata e explica por quê.

## Grafo de relações

Setas cheias: `supersedes`, `amends` e `depends on`. Setas tracejadas: `relates to`. ADRs em cinza estão com status Superseded.

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel + Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clínica"]
    A004["ADR-004 Lembretes síncronos no cron"]
    A005["ADR-005 Anexos em disco local"]
    A006["ADR-006 Fila Redis + worker"]
    A007["ADR-007 Interface CanalLembrete"]
    A008["ADR-008 SMS com Twilio"]
    A009["ADR-009 API REST /api/v1"]
    A010["ADR-010 Sanctum"]
    A011["ADR-011 Migração para AWS"]
    A012["ADR-012 Anexos no S3"]
    A013["ADR-013 Sessões e cache no Redis"]
    A014["ADR-014 Criptografia de campos"]
    A015["ADR-015 Schema único com tenant_id"]
    A016["ADR-016 WhatsApp com fallback SMS"]

    A003 -->|depends on| A002
    A015 -->|supersedes| A003
    A015 -->|depends on| A014
    A006 -->|supersedes| A004
    A012 -->|supersedes| A005
    A012 -->|depends on| A011
    A008 -->|depends on| A007
    A016 -->|amends| A008
    A016 -->|depends on| A007
    A009 -->|depends on| A001
    A010 -->|depends on| A009
    A011 -.->|relates to| A006
    A013 -->|depends on| A006
    A013 -.->|relates to| A012

    classDef superseded fill:#e0e0e0,stroke:#888,color:#555
    class A003,A004,A005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Para virar ADR, a decisão precisa ser **estrutural** (muda a forma do sistema e é cara de desfazer), **evidente** (há registro de que foi tomada e implementada) e **estável** (vale por tempo suficiente para orientar quem chega). Os itens abaixo falham em pelo menos um E.

| # | Candidato | Evidência | Por que não é ADR (3 Es) |
|---|-----------|-----------|--------------------------|
| 1 | Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; revertido em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não estável.** Foi um teste com prazo ("é teste. duas semanas e a gente decide", Rafael) e foi revertido por não compensar. Um experimento desfeito não orienta o sistema; registrá-lo como ADR, mesmo como Rejected, trataria uma POC como decisão. Fica como histórico do git e do Slack. |
| 2 | Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não estrutural.** Ferramenta de formatação de código; não muda componentes, dados nem integrações, e trocar de novo é barato. |
| 3 | Upgrades de Laravel e PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05: "a api não mudou nada pra fora [...] só dependência") | **Não estrutural.** Manutenção dentro da mesma decisão de stack ([ADR-001](ADR-001-monolito-laravel-com-blade.md)); não houve alternativa avaliada nem mudança de forma. O mesmo vale para as versões de Postgres e Redis no compose (`ea99585`, `3962b4f`, `c83bd4a`). |
| 4 | Ajuste de timeout, tentativas e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não estrutural.** Parametrização operacional dentro da fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md); muda números de configuração, não a arquitetura. Está registrado como consequência na ADR-006. |
| 5 | Correção do fuso no `lembretes:enfileirar` | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não estrutural.** Correção de bug (comparação em UTC); não há escolha entre alternativas. Citada como consequência na [ADR-015](ADR-015-schema-unico-com-tenant-id.md). |
| 6 | Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05); `16d93d2` | **Não evidente como decisão própria.** O e-mail já tinha saído da cadeia de canais em `16d93d2` ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)) e, desde `ecca671` (2020), o padrão era SMS. O commit apaga uma classe sem uso; é limpeza de código, sem rastro de discussão. |
| 7 | Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não estrutural e não evidente.** Mecanismo interno do framework (evento síncrono com dois listeners: log e lista de espera), local a um model, sem infraestrutura nova e barato de desfazer; não há nenhum rastro de discussão ou alternativa. |
| 8 | Regras de deploy (sem deploy na sexta, congelamento de fim de ano, deploy fora do horário comercial) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` (ações) | **Não estrutural.** Processo de operação do time, não decisão sobre a forma do sistema. |
| 9 | Microsserviço de agenda em 2020 e app consumindo GraphQL | `docs/ARQUITETURA.md` ("Próximos passos"), `fd9a487`, `dd800dc` | **Não evidente.** Eram planos; nenhum commit os implementou. A agenda continua no monólito e a API é REST ([ADR-009](ADR-009-api-rest-versionada-na-url.md), que registra o GraphQL como Needs Input). |
| 10 | Extração da disponibilidade da agenda para um serviço | `e3b2252`, `a09664a`, `8cd4f7d` | **Não estrutural.** Refatoração interna (`app/Agenda/Disponibilidade.php`) que reorganiza código sem mudar componentes externos, dados ou contratos. |
| 11 | Identificação do tenant na API: header `X-Clinica` trocado pelo dono do token | `827b1b7`, `9356b12`; `contexto/slack/arquitetura.md` (2021-02-18) | **Não é decisão independente.** É parte da implementação da [ADR-015](ADR-015-schema-unico-com-tenant-id.md) (a ata pede "Ajustar API `/api/v1` [...] para carregar o tenant (token [...])") e está registrado na [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md). |
| 12 | Remoção do Mailhog do compose de desenvolvimento | `9ca4b39` | **Não estrutural.** Ajuste do ambiente local, consequência de nenhum lembrete sair mais por e-mail (candidato 6). |
| 13 | Entrypoint que aguarda o Postgres e roda migrations e seed na subida | `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | **Não estrutural.** Conveniência do ambiente de desenvolvimento (`docker/entrypoint.sh`); não afeta a arquitetura de produção. |
