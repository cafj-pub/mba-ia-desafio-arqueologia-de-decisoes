# ADR-010: Migração da hospedagem da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é do Rafael Lima; não há registro de quem participou da decisão)
- **Relações:**
  - relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

De 2019 a 2021 a produção rodou numa única VPS: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, backup feito pelo provedor e deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`). Em fevereiro de 2020, ao descartar o SQS, o Rafael disse que não abriria conta na AWS "só pra ter fila. se um dia a gente for pra lá a gente revê" (#arquitetura, 2020-02-12).

Em 2021-06-07 o Rafael anunciou que "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". Não há discussão anterior nas fontes.

## Opções consideradas

1. **Migrar para a AWS com serviços gerenciados** (RDS, ElastiCache), a opção executada.
2. **Needs Input:** as fontes não registram alternativas avaliadas (continuar na VPS, uma VPS maior, outro provedor de nuvem).

## Decisão

Mover a produção para a **AWS**: PostgreSQL no **RDS**, Redis no **ElastiCache**, aplicação e worker em contêineres. Pelo postmortem de 2022, o ambiente tinha duas instâncias da aplicação atrás de um balanceador, um contêiner de worker e deploy por pipeline.

**Needs Input — motivo e alternativas:** nenhuma fonte diz por que migrar, por que a AWS, nem quem decidiu. O histórico só mostra a preparação e a limpeza:

- `69b2887` (2021-05-11): configuração para rodar atrás do load balancer (`TrustProxies` com `'*'` e `LOG_CHANNEL=stderr`);
- `cad4e26` (2021-06-08): remove `scripts/deploy.sh`, `scripts/crontab` e a config do supervisor da VPS;
- `d93c79b` (2021-06-15): scheduler em contêiner próprio (`schedule:work`), no lugar do cron do servidor.

Falta saber se o motivo foi escala (o número de clínicas crescia), disponibilidade, operação de backup ou outro fator. Não preencher com suposição.

## Consequências

### Positivas

- Banco e Redis gerenciados (RDS e ElastiCache), com criptografia de disco no banco (mencionada no e-mail da DPO de 2022-05-03).
- Viabilizou escalar a aplicação horizontalmente (segunda instância em 2021-08-09).
- Scheduler e worker como contêineres, sem depender do cron de um servidor específico.

### Negativas

- A segunda instância expôs o estado local da aplicação: anexos no disco e sessão em arquivo. Isso obrigou as ADR-011 e ADR-012 (#arquitetura, 2021-08-10).
- Limite de conexões do RDS passou a ser uma preocupação com o schema por clínica (ata de 2022-05-20, opção b).
- Mesmo na AWS, a fila continuou no Redis (ElastiCache). Não há registro de que o SQS tenha sido reavaliado.

## Evidências

- **Commits:** `69b2887` (configuração para o load balancer), `cad4e26` (remove script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido), `scripts/crontab` (removido), `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-12; 2021-06-07; 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura"); `contexto/emails/2022-05-03-dpo-criptografia.md` (criptografia de disco do banco na AWS).
