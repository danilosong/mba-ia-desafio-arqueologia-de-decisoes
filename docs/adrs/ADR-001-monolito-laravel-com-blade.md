# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:** nenhuma

## Contexto e problema

Em abril de 2019 a Horalis precisava entregar um MVP de agendamento para três clínicas parceiras em **três meses** (produção no começo de julho de 2019), prazo descrito como "inegociável" porque a primeira mensalidade das parceiras começava a contar em julho. O escopo era de formulários e listagens: agenda por profissional, cadastro de pacientes, marcação/remarcação/cancelamento, lembrete por e-mail e relatório simples (`contexto/atas/2019-04-02-kickoff-tecnico.md`, itens 1 e 2).

A pergunta era: com que stack e em que forma (monólito ou back-end + front-end separados) construir o sistema?

## Opções consideradas

1. **Monólito PHP/Laravel com telas Blade renderizadas no servidor**, sem front-end separado.
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Registrada na ata do kickoff: "um monólito em **PHP com Laravel**, com as telas renderizadas no servidor em **Blade**. Sem front-end separado."

Motivos registrados na ata:

- o time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo não há espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado". Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

No código, o projeto nasce como Laravel 5.8 (`c5c258b`, 2019-04-01) e, no mesmo dia, o scaffolding de front-end do skeleton (Vue, Sass, webpack.mix) é removido com a mensagem "remove frontend do skeleton, vamos de blade puro" (`92b00f0`).

## Consequências

### Positivas

- Um único projeto para desenvolver, revisar e implantar; o MVP entrou em produção em 2019-07-01 (`contexto/slack/arquitetura.md`, "MVP no ar pras três parceiras").
- Sem build de JavaScript: cada tela é uma view Blade e o visual vem de `public/css/painel.css` (`docs/ARQUITETURA.md`).
- Quando surgiu o app do paciente (2021), a API foi colocada dentro do mesmo monólito, em `routes/api.php`, sem criar um novo serviço ([ADR-009](ADR-009-api-rest-versionada-na-url.md)).

### Negativas

- A revisão anunciada para "se houver app ou front mais rico" ficou para o futuro; o painel continua sem interatividade no cliente.
- Painel, API, comandos agendados e jobs compartilham o mesmo código e o mesmo deploy: no incidente de 2022-04-12, painel, app e lembretes falharam juntos (`docs/postmortems/2022-04-12-deploy-travado.md`, seção "Impacto"). O postmortem atribui a causa raiz ao modelo de schemas e à pipeline, não ao monólito.
- O stack foi atualizado várias vezes para acompanhar o framework (Laravel 6, 8, 9 e 10; `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`), o que é custo recorrente da escolha. Essas atualizações não mudam a decisão e não têm ADR própria (ver [README](README.md#candidatos-avaliados-que-não-viraram-adr)).

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove frontend do skeleton), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2, versão do HEAD).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2, de onde saem motivo e alternativa); `docs/ARQUITETURA.md` (seção "Visão geral").
