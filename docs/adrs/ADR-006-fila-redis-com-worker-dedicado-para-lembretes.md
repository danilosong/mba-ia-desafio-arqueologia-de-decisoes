# ADR-006: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)

## Contexto e problema

Em 2020-02-11, a Clínica Movimento reclamou de pacientes recebendo o lembrete duas ou três vezes. O `lembretes:enviar` havia levado 14 minutos; como o cron o chamava a cada 10 minutos, execuções se sobrepunham e pegavam os mesmos agendamentos. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (`contexto/slack/arquitetura.md`, 2020-02-11; [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)).

O `withoutOverlapping` no schedule foi levantado como paliativo, mas Juliana observou que ele "resolve a duplicação, não o tempo": a execução seguinte só pula e os lembretes atrasam. Rafael decidiu "tirar o envio de dentro do comando, e o withoutOverlapping entra junto".

## Opções consideradas (para o backend da fila)

1. **Driver `database`** do Laravel: o mais fácil, sem subir nada novo, só a tabela `jobs`.
2. **Amazon SQS.**
3. **Redis**, num contêiner na VPS, com worker em contêiner separado.

## Decisão

Opção 3: "fechado: redis + worker dedicado" (Rafael, 2020-02-12). Detalhes registrados no mesmo dia:

- o comando vira `lembretes:enfileirar`, que só seleciona o que tem de sair e despacha **um job por lembrete**;
- job `EnviarLembreteAgendamento`, na fila **`notificacoes`**, separada da `default` "pq vai ter outras coisas lá";
- uma trava para não despachar o mesmo lembrete duas vezes, "com um lock no cache por agendamento" (Juliana e Marcos).

Motivos dos descartes, segundo o #arquitetura:

- `database`: "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", e "ainda tem a dúvida de em qual schema essa tabela ficaria" (Rafael);
- SQS: "a gente nem tá na aws" (Juliana); "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).

Implementação: `e4cf1d5` (Redis e worker no docker-compose, supervisor do worker), `2fb26b9` (job de envio), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela `failed_jobs`), `8142e75` (evita lembrete duplicado na fila). Em produção desde 2020-02-17.

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e as reclamações de duplicidade pararam (`contexto/slack/arquitetura.md`, 2020-02-17 e 2020-02-18).
- Lembretes que falham podem ser reprocessados: os jobs que esgotam as tentativas vão para a tabela `failed_jobs` (`6252025`), e no incidente de 2022-04-12 "os jobs de lembrete ficaram no Redis e puderam ser reprocessados", reenviados com `queue:retry` (`docs/postmortems/2022-04-12-deploy-travado.md`).
- O Redis introduzido aqui passou a ser usado também para sessões e cache ([ADR-013](ADR-013-sessoes-e-cache-no-redis.md)).

### Negativas

- Mais um serviço e mais um processo para operar (Redis e o contêiner `worker`).
- Os parâmetros de timeout e tentativas precisam ser coerentes entre job, worker e conexão: em 2024-03-11, com o Twilio instável, o worker (timeout padrão de 60 s) matava o job (timeout de 120 s), que voltava à fila e às vezes repetia um SMS já enviado. O ajuste (`83763e2`: job com `$timeout = 30`, `$tries = 3`, `$backoff` 30/120/300; worker com `--tries=3 --timeout=60`; `retry_after` 90) é configuração e não tem ADR própria (`contexto/slack/arquitetura.md`, 2024-03-12).
- A revisão do SQS ficou condicionada a uma ida para a AWS. A ida aconteceu em 2021 ([ADR-011](ADR-011-migracao-da-vps-para-aws.md)), mas a fila continuou em Redis (ElastiCache); não há registro de que o SQS tenha sido reavaliado.

## Evidências

- Commits: `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`, `83763e2`.
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12); `docs/postmortems/2022-04-12-deploy-travado.md`.
