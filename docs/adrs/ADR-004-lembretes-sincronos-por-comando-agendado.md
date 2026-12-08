# ADR-004: Envio síncrono de lembretes por comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail" (`contexto/atas/2019-04-02-kickoff-tecnico.md`, item 1). No kickoff ficou definido, sem detalhes, "Lembretes: comando agendado no cron (detalhes com a Juliana)". Faltava decidir como o envio seria executado.

## Opções consideradas

1. **Comando agendado que envia os e-mails na hora, de forma síncrona**, dentro da própria execução.
2. **Needs Input:** as fontes não registram outra opção avaliada em 2019. A frase "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, 2019-06-03) indica que o envio assíncrono foi lembrado como possibilidade futura, mas não há registro de que tenha sido comparado formalmente.

## Decisão

Opção 1. Em 2019-06-03 Juliana anuncia no #arquitetura: "comando `lembretes:enviar` no cron a cada 10 min, pega quem tem atendimento nas próximas 24h e manda", e Rafael responde: "boa. por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`).

O `docs/ARQUITETURA.md` descreve o funcionamento: o comando é agendado no `app/Console/Kernel.php` a cada 10 minutos, o cron do servidor chama `schedule:run` a cada minuto, e o comando "envia o e-mail na hora (de forma síncrona, pelo SMTP configurado no `.env`) e grava `lembrete_enviado_em`".

Implementado em `2187466` (2019-06-04): `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` e a coluna `lembrete_enviado_em`.

## Consequências

### Positivas

- Nenhuma infraestrutura nova além do cron e do SMTP do provedor da VPS.
- Com 3 clínicas, a execução levava cerca de 20 segundos (Juliana, 2020-02-11).

### Negativas

- O tempo do comando cresce com o volume: em 2020-02-10 levou 14 minutos. Como o cron dispara a cada 10 minutos, duas execuções se sobrepunham e pegavam os mesmos agendamentos, e pacientes receberam o lembrete duas ou três vezes (`contexto/slack/arquitetura.md`, 2020-02-11).
- O envio dependia da velocidade do SMTP da VPS, "uma conexão smtp por e-mail, e o smtp da VPS fica lento de tarde" (Juliana, 2020-02-11).

## Substituição

Substituída pela [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md): o comando vira `lembretes:enfileirar` e o envio passa para um job em fila (`d79772d`, 2020-02-17, apaga `app/Console/Commands/EnviarLembretes.php`).

## Evidências

- Commits: `2187466` (lembrete de consulta por email), `136dc02` (testes do comando de lembrete), `d79772d` (substituição).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2); `docs/ARQUITETURA.md` (seção "Lembretes").
