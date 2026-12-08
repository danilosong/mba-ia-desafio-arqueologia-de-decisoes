# ADR-013: Sessões (e cache) da aplicação no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (implementação: Thiago Fonseca)
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

No mesmo incidente de 2021-08-10 que expôs os anexos em disco local ([ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md)), havia outra reclamação: "gente sendo deslogada do nada" (Thiago). Juliana explicou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (`contexto/slack/arquitetura.md`, 2021-08-10). Desde 2019, a sessão era a padrão do Laravel, em arquivo (`docs/ARQUITETURA.md`, seção "Autenticação").

## Opções consideradas

- **Sessão no Redis**, usando o Redis que já existia para a fila, no ElastiCache (escolhida).
- **Needs Input:** as fontes não registram outras opções avaliadas (por exemplo, sessão no banco ou afinidade de sessão no balanceador).

## Decisão

Rafael, 2021-08-10: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".

Implementado em `4e96d46` (2021-08-17, "feat: sessões no redis"), que muda `SESSION_DRIVER` para `redis` e, no mesmo commit, também o `CACHE_DRIVER` de `file` para `redis`.

**Needs Input — cache:** a mudança do cache para o Redis está no commit, mas não aparece na conversa. As fontes não dizem por que ela foi feita junto. O que falta saber: se a intenção era tornar compartilhadas entre instâncias as travas que usam o cache (como a trava `lembretes:enfileirado:{id}` do `lembretes:enfileirar`) ou se foi só alinhamento de configuração.

## Consequências

### Positivas

- O usuário não perde a sessão ao cair em outra instância; as duas instâncias voltaram ao balanceador em 2021-08-18 (`contexto/slack/arquitetura.md`).
- Nenhum serviço novo: reaproveita o Redis introduzido para a fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

### Negativas

- **Needs Input:** as fontes não registram consequências negativas da mudança. A concentração de fila, sessões e cache no mesmo Redis é uma observação sobre o HEAD e está nos riscos do [HLD](../HLD.md#10-riscos).

## Evidências

- Commits: `4e96d46`.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` (seção "Autenticação"); `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
