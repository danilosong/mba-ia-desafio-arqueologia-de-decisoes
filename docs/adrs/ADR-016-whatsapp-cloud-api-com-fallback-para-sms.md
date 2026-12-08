# ADR-016: WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, com Marcos Teixeira, Juliana Prado e Beatriz Nogueira
- **Relações:**
  - amends [ADR-008](ADR-008-lembretes-por-sms-com-twilio.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS via Twilio ([ADR-008](ADR-008-lembretes-por-sms-com-twilio.md)). O WhatsApp já era pedido pelas clínicas em 2020, quando foi considerado "bem burocrático" (Juliana), e Helena pedira "deixa preparado" (`contexto/slack/arquitetura.md`, 2020-03-10). Em 2023 foi feito um piloto com 40 clínicas em julho e agosto, no qual as faltas caíram de 18% para 11% (Rafael, `contexto/slack/geral.md`, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS**, "já que funcionava" (pergunta do Thiago).
2. **WhatsApp por um BSP** (intermediário), que o Thiago achava "o caminho mais comum"; o time olhou dois BSPs ("olhamos dois BSPs", Juliana).
3. **WhatsApp direto pela Cloud API da Meta**, com SMS como fallback.

## Decisão

Opção 3, anunciada por Rafael em 2023-09-12: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback", e "o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes" (`contexto/slack/geral.md`).

Motivos registrados:

- contra a opção 1: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael);
- contra a opção 2: os BSPs "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana);
- a favor da opção 3: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

Implementação, sobre a interface `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)):

- `174d1ba` (2023-09-05): `app/Lembretes/Canais/WhatsAppCloud.php`, mensagem por template (`lembrete_consulta`) na Graph API;
- `e1dc55f` (2023-09-06): coluna `aceita_whatsapp` em `pacientes` e o aceite no cadastro do paciente no painel;
- `16d93d2` (2023-09-12): `CanalComFallback` e `FabricaDeCanais`, com a cadeia `['whatsapp', 'sms']` em `config/lembretes.php`; cada canal declara se `aceita()` o paciente e a cadeia tenta o próximo em caso de falha;
- `0e38e8f` (2023-09-19): testes do fallback.

**Needs Input — opt-in:** as fontes registram que o WhatsApp só é enviado a pacientes com `aceita_whatsapp` marcado, mas não dizem por que o aceite explícito foi exigido (exigência da Meta, orientação da DPO ou outra razão).

## Consequências

### Positivas

- Faltas menores nas clínicas do piloto (18% para 11%).
- Pacientes sem aceite ou com falha no WhatsApp recebem SMS "como antes" (Rafael).
- A mudança exigiu pouca alteração no job ("quase não mexemos no job", Marcos), graças à interface de 2020.
- Sem intermediário adicional guardando dados de pacientes.

### Negativas

- Dois provedores externos para operar e pagar (Meta e Twilio).
- Depende de template aprovado no gerenciador da Meta e de um número configurado (`WHATSAPP_PHONE_NUMBER_ID`); a versão da Graph API fica fixada em configuração (`v18.0` por padrão em `config/lembretes.php`).
- O aceite no app ficou para uma versão posterior do app (Beatriz, 2023-09-12); no HEAD, a API `/api/v1` não expõe o campo.
- O e-mail deixou de fazer parte da cadeia de canais neste commit; a classe `EmailCanal`, que ficou sem uso, foi removida depois em `5b4aca3` (2023-12-05). Essa remoção é limpeza de código e não tem ADR própria (ver [README](README.md#candidatos-avaliados-que-não-viraram-adr)).

## Evidências

- Commits: `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`, `5b4aca3`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).
