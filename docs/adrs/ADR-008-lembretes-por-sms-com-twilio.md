# ADR-008: Lembretes por SMS com o provedor Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, com Juliana Prado e Marcos Teixeira
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto e problema

Em 2020-03-10, Helena relatou que seis clínicas diziam a mesma coisa: "paciente não lê e-mail". A Odonto Vila Mariana mediu faltas de 22% em fevereiro de 2020. As clínicas pediam SMS e, muitas, WhatsApp (`contexto/slack/arquitetura.md`, 2020-03-10).

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24 h antes e de novo 2 h antes), proposta do Marcos.
2. **WhatsApp**, pedido por muitas clínicas; Juliana: "whatsapp oficial hoje é bem burocrático".
3. **SMS por um provedor externo**: Juliana: "sms dá pra fazer rápido".

## Decisão

Opção 3, com o **Twilio** como provedor. Sobre a opção 1, Helena: "o paciente não abre o e-mail, não é questão de horário", e Rafael: "ficar só no e-mail não resolve as faltas. vamos de SMS". Sobre o provedor: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (Rafael).

O SMS foi implementado como uma implementação da interface `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)) em `8aad430` (2020-03-12, `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php`); o mesmo commit cria a escolha do canal por `.env` (`LEMBRETES_CANAL`, ainda com padrão `email`), e `ecca671` (2020-03-16) torna `sms` o padrão. Em produção nas três clínicas parceiras em 2020-03-16, com previsão de chegar às demais "na semana que vem se não aparecer problema" (Marcos); não há registro de quando isso ocorreu.

**Needs Input — escolha do provedor:** a fonte registra que o Twilio foi o provedor "olhado" pelo Rafael, mas não registra outros provedores comparados nem o custo considerado na decisão (Marcos mandou a "planilha" de custo à Helena depois, em 2020-03-11, e ela não está nos rastros).

## Consequências

### Positivas

- Lembretes chegam por um canal que o paciente lê mais que o e-mail (motivo da decisão).
- Por estar atrás da interface `CanalLembrete`, o SMS pôde depois virar fallback do WhatsApp sem reescrever o job ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).

### Negativas

- Custo por mensagem ("uns centavos", Marcos, 2020-03-11). Em 2023, Rafael resumiu o SMS como "caro por mensagem e paciente lê muito menos que whatsapp" (`contexto/slack/geral.md`, 2023-09-12).
- Dependência de um provedor externo: em 2024-03-11 a instabilidade do Twilio prendeu jobs e gerou SMS repetidos (`contexto/slack/arquitetura.md`, 2024-03-12).
- Exige normalizar telefones para o formato internacional (`13eb367`, "corrige telefone sem ddd no sms"; `app/Lembretes/Telefone.php`).

## Emenda

Emendada pela [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) (2023-09-12): o SMS deixa de ser o canal principal e passa a ser **fallback** do WhatsApp, usado quando o paciente não tem aceite de WhatsApp ou quando a mensagem de WhatsApp falha. O Twilio continua no HEAD (`app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`).

## Evidências

- Commits: `8aad430` (canal de sms), `ecca671` (config dos lembretes no env), `13eb367` (telefone sem DDD), `16d93d2` (SMS vira fallback).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, 2020-03-11, 2020-03-16, 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
