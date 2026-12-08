# ADR-009: API REST no próprio monólito, com a versão na URL (`/api/v1`)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, com Marcos Teixeira
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em 2021-02-17, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade"; o app precisaria de uma API (`contexto/slack/arquitetura.md`, 2021-02-17).

Beatriz trouxe a restrição que guiou a decisão: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada [...] então a gente não pode quebrar contrato".

## Opções consideradas

1. **REST com a versão na URL** (`/api/v1/...`); mudança incompatível vira `/api/v2` e a v1 continua viva até o pessoal atualizar (proposta da Beatriz).
2. **REST com a versão em header**, levantada pelo Marcos: "versão no header não seria mais 'correto'?".
3. **API GraphQL**, prevista no `docs/ARQUITETURA.md` de 2019 em "Próximos passos": "App do paciente em React Native, consumindo uma API GraphQL".

## Decisão

Opção 1, com a API dentro do mesmo monólito: "a api mora no mesmo monolito, em routes/api.php" (Rafael) e "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (Rafael, 2021-02-17). A autenticação é a [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md).

Sobre a opção 2, Beatriz: "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url"; Rafael: "vai de URL. simples".

**Needs Input — GraphQL:** a conversa de 2021 não menciona GraphQL. As fontes não dizem quando nem por que o plano de 2019 foi abandonado em favor de REST; o que falta saber é se a opção chegou a ser avaliada em 2021.

Implementação: `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento), `4f09b9c` (testes da v1); `/api/v1` em produção em 2021-03-24.

## Consequências

### Positivas

- O app reaproveita o modelo de dados e as regras do painel, sem um segundo serviço.
- O contrato se manteve estável: "o app 3.0 continua usando /api/v1, não precisou de v2" (Beatriz, 2023-08-01). O upgrade para Laravel 10 "não mudou nada pra fora" (Rafael, 2023-07-05).
- A v1 continuou recebendo mudanças sem abrir uma v2: paginação de 20 itens em `1cd87ff`, dados do profissional e do serviço em `5da94bb`, reagendamento pelo parâmetro opcional `reagendar_de` em `09c6423`. **Needs Input:** as fontes não dizem se essas mudanças foram avaliadas quanto à compatibilidade com versões antigas do app (a paginação, por exemplo, muda o formato da lista).

### Negativas

- Compromisso de não quebrar a v1 enquanto houver app antigo instalado; qualquer mudança incompatível exige manter duas versões em paralelo.
- A API compartilha o deploy do painel: no incidente de 2022-04-12 o app também recebeu erro 500 em `GET /api/v1/agendamentos` (`docs/postmortems/2022-04-12-deploy-travado.md`).
- O contrato ficou documentado num workspace do Postman, fora do repositório, e o link chegou a ficar quebrado (`contexto/slack/arquitetura.md`, 2021-02-22 e 2022-01-19).

## Evidências

- Commits: `c1f87bc`, `5d1b376`, `b267361`, `4f09b9c`, `09c6423`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`, `tests/Feature/Api/AgendamentosTest.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` ("Próximos passos").
