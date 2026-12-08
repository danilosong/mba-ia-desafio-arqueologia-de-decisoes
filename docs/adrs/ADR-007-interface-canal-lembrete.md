# ADR-007: Interface `CanalLembrete` para desacoplar o envio de lembretes do canal

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima
- **Relações:** nenhuma

## Contexto e problema

Em 2020-03-10 o time decidiu adicionar SMS aos lembretes ([ADR-008](ADR-008-lembretes-por-sms-com-twilio.md)). Na mesma conversa, Helena pediu: "e um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`). Até então o job de lembrete enviava e-mail diretamente com uma classe `Mailable` (`app/Mail/LembreteConsulta.php`).

A questão era como o job de envio deveria conhecer o canal, sabendo que outros canais viriam.

## Opções consideradas

1. **O job chama o provedor de SMS diretamente** (o que Rafael explicitamente rejeitou: "então o job não chama o Twilio direto").
2. **Uma interface `CanalLembrete`** com `enviar($paciente, $mensagem)`, da qual e-mail e SMS são implementações.

Sobre a escolha do canal, Juliana perguntou se seria a clínica nas configurações; Rafael decidiu "por enquanto simples: um canal pra todo mundo, configurado no .env".

## Decisão

Opção 2. Rafael: "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela [...] o SMS é outra implementação. quando vier whatsapp é só mais uma" (`contexto/slack/arquitetura.md`, 2020-03-10).

Implementado em `850b301` (2020-03-10, "interface de canal pros lembretes"): cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, remove o `Mailable`, e o `AppServiceProvider` passa a resolver qual implementação injetar no job. A seleção do canal por `.env` (`LEMBRETES_CANAL`, padrão `email`) vem junto com o SMS em `8aad430`; `ecca671` troca o padrão para `sms`; um canal de log para desenvolvimento vem em `8e6ba6a`.

## Consequências

### Positivas

- O canal de SMS entrou como nova implementação (`8aad430`) sem reescrever o job.
- Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos), e Juliana registrou: "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12; [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).
- O ambiente de desenvolvimento usa um `LogCanal` que registra a mensagem em log sem chamar provedor externo (`8e6ba6a`, "canal log pros lembretes em dev").

### Negativas

- A escolha de "um canal pra todo mundo, configurado no .env" não permitia canal por clínica nem por paciente; essa limitação só foi tratada em 2023, com a cadeia de fallback e o opt-in por paciente ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).
- A interface evoluiu desde 2020: no HEAD ela tem `nome()`, `aceita()` e `enviar()` (`16d93d2`), e não só o `enviar($paciente, $mensagem)` original.

## Evidências

- Commits: `850b301`, `ecca671`, `8e6ba6a`, `16d93d2`.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php`, `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
