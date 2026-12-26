# ADR-003: Isolamento dos dados de cada clínica por schema no PostgreSQL

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), com orientação do advogado da empresa
- **Relações:**
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

Como separar os dados das clínicas no banco?

## Direcionadores da decisão

- Orientação jurídica (LGPD, dados sensíveis de saúde).
- Um filtro esquecido numa consulta não pode mostrar dados de outra clínica.

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas em cada schema.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Escolhida a opção 1: **um schema por clínica**. O schema `public` guarda só `tenants` e `users`. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição.

A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

Implementação: middleware `DefinirSchemaTenant` e migrations da clínica separadas em `database/migrations/tenant` (`7a4da6a`, 2019-05-08), comando `tenants:migrate` (`797ec44`) e comando `tenants:criar` (`47031f4`).

## Consequências

### Positivas

- Isolamento físico: uma consulta sem filtro não enxerga outra clínica (`docs/ARQUITETURA.md`).
- Atendeu à orientação jurídica do kickoff.

### Negativas

- Toda migration de tabela da clínica precisava ir para `database/migrations/tenant` e rodar schema por schema. Se fosse para a pasta normal, "a tabela é criada só no `public` e a tela quebra" (`docs/ARQUITETURA.md`).
- O tempo de migração crescia com o número de clínicas: uns 10 minutos com cerca de 60 clínicas em 2020, e 5h30 com 380 schemas no incidente de 2022-04-12, com erro 500 para as clínicas ainda não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Exigiu ferramentas próprias que foram crescendo com o tempo: progresso (`6d40f5d`), seguir se um schema falhar (`827eee1`), log do tempo de cada schema (`d2bbdab`).
- Quando a API chegou, os tokens do Sanctum também ficaram no schema da clínica, e o app precisou mandar o slug da clínica no cabeçalho `X-Clinica` (#arquitetura, 2021-02-18).

## Por que foi substituída

O incidente de 2022-04-12 levou à avaliação do modelo de multi-tenancy. Em 2022-05-20 foi decidido migrar para um schema único com `tenant_id` (ADR-014). A remoção do schema por clínica entrou em `827b1b7` (2022-06-28).

## Evidências

- **Commits:** `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (`tenants:criar`), `6d40f5d`, `827eee1`, `d2bbdab` (evolução do `tenants:migrate`), `827b1b7` (remoção).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `database/migrations/tenant/2019_06_07_110000_create_anexos_table.php` (todos removidos depois; existem no histórico da `main`).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md` ("Banco de dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14, 2021-02-18); `docs/postmortems/2022-04-12-deploy-travado.md`.
