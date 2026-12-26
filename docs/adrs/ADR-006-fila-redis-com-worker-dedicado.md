# ADR-006: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)
  - relates to [ADR-007](ADR-007-canal-de-lembrete-sms-twilio-com-interface.md) (o job da fila passou a enviar por meio de `CanalLembrete`)
  - relates to [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md) (na AWS, o Redis virou ElastiCache)

## Contexto e problema

Em fevereiro de 2020 o `lembretes:enviar` (ADR-004) levava até 14 minutos para rodar, mais que o intervalo de 10 minutos do cron. Execuções sobrepostas pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde.

## Direcionadores da decisão

- Eliminar a duplicação **e** o tempo de execução. `withoutOverlapping` sozinho resolve a duplicação, mas atrasa os lembretes (Juliana).
- Não sobrecarregar o PostgreSQL, que já ficava apertado na VPS à tarde.
- Não abrir conta em nuvem só para ter fila.

## Opções consideradas

1. **Só `withoutOverlapping` no schedule** (paliativo).
2. **Fila com driver `database`** (tabela `jobs`).
3. **Fila no Amazon SQS.**
4. **Fila no Redis, com worker em contêiner separado.**

## Decisão

Escolhida a opção 4: **Redis + worker dedicado**, com `withoutOverlapping` entrando junto.

- O comando vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job por lembrete.
- Job `EnviarLembreteAgendamento` na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá".
- Trava no cache por agendamento para não despachar o mesmo lembrete duas vezes.

Motivos de descarte registrados:

- Opção 1: "resolve a duplicação, não o tempo" (Juliana).
- Opção 2: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres. Também havia a dúvida de em qual schema a tabela ficaria (Rafael).
- Opção 3: "a gente nem tá na aws" e "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos, e as reclamações de duplicidade acabaram (#arquitetura, 2020-02-17 e 2020-02-18).
- Os jobs falhos ficam guardados e podem ser reprocessados. No incidente de 2022 os lembretes "ficaram no Redis e puderam ser reprocessados" (`docs/postmortems/2022-04-12-deploy-travado.md`).
- O Redis foi reaproveitado depois para sessão e cache (ADR-012).

### Negativas

- Um processo a mais para operar (worker com supervisor, depois contêiner `worker`).
- Exige ajustar timeouts entre job, worker e `retry_after`. Em 2024 um timeout do job maior que o do worker fez SMS saírem repetidos (`83763e2`; #arquitetura, 2024-03-12).
- Mesmo na AWS (ADR-010), a fila continuou no Redis (ElastiCache). **Needs Input:** não há registro de que a revisão prometida ("se um dia a gente for pra lá a gente revê") tenha acontecido.

## Evidências

- **Commits:** `e4cf1d5` (redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (ajuste de timeout, tries e backoff).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf` (removido em `cad4e26`).
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; 2024-03-12); `docs/postmortems/2022-04-12-deploy-travado.md`.
