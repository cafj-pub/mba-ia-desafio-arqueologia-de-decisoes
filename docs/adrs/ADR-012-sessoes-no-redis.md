# ADR-012: Sessões (e cache) da aplicação no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

No mesmo dia do problema dos anexos (ADR-011), 2021-08-10, houve outra reclamação: usuários "sendo deslogados do nada". A sessão era a padrão do Laravel, em arquivo (`storage/framework/sessions`), descrita em `docs/ARQUITETURA.md`. Com duas instâncias, "trocou de instância, perdeu a sessão" (Juliana).

## Direcionadores da decisão

- Sessão compartilhada entre as instâncias atrás do balanceador.
- Reaproveitar infraestrutura que já existia.

## Opções consideradas

1. **Sessão no Redis**, usando a conexão do ElastiCache que já existia por causa da fila (ADR-006, ADR-010).
2. **Needs Input:** as fontes não registram outras opções avaliadas, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Escolhida a opção 1: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). No mesmo commit, o cache também passou para o Redis (`CACHE_DRIVER=redis`, `4e96d46`). A trava anti-duplicidade de lembretes (`Cache::add` em `EnfileirarLembretes`) passou então a ficar no Redis compartilhado.

## Consequências

### Positivas

- As instâncias da aplicação ficaram sem estado de sessão local, e o login sobrevive à troca de instância (#arquitetura, 2021-08-18).
- Nenhuma infraestrutura nova.

### Negativas

- O Redis passa a concentrar fila, cache e sessão: se ele cair, cai também o login do painel, não só os lembretes (`docs/postmortems/2022-04-12-deploy-travado.md` lista "Redis gerenciado (ElastiCache) para fila e sessões").
- **Needs Input:** as fontes não dizem se a passagem do cache para o Redis foi discutida ou se veio só de carona no commit de sessão.

## Evidências

- **Commits:** `4e96d46` (sessões no redis; `SESSION_DRIVER` e `CACHE_DRIVER` passam a `redis`).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18); `docs/ARQUITETURA.md` ("Autenticação", sessão em arquivo); `docs/postmortems/2022-04-12-deploy-travado.md`.
