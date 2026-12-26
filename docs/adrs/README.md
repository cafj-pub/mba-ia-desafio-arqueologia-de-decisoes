# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). As ADRs seguem o formato MADR, com status do curso (Proposed, Accepted, Rejected, Deprecated, Superseded). Onde as fontes não respondem, aparece a marcação **Needs Input**.

- Retrato do sistema hoje: [`docs/HLD.md`](../HLD.md) e [`docs/c4/`](../c4/).
- Rascunho de trabalho do mapeamento (candidatos, fontes, triagem): [`docs/adrs/mapeamento-legado.md`](mapeamento-legado.md).

## Lista e linha do tempo

| # | Decisão | Status | Data | Relações |
|---|---------|--------|------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 | relates to 008 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 | relates to 003 |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento dos dados de cada clínica por schema | Superseded | 2019-04-02 | superseded by 014; depends on 002 |
| [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Envio síncrono de lembretes por comando agendado no cron | Superseded | 2019-06-04 | superseded by 006 |
| [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md) | Anexos guardados no disco local do servidor | Superseded | 2019-06-07 | superseded by 011 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | supersedes 004; relates to 007, 010 |
| [ADR-007](ADR-007-canal-de-lembrete-sms-twilio-com-interface.md) | Lembretes por SMS via Twilio, atrás da interface `CanalLembrete` | Accepted | 2020-03-10 | amended by 015; relates to 006 |
| [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) | API REST versionada na URL (`/api/v1`), dentro do monólito | Accepted | 2021-02-17 | relates to 001, 009 |
| [ADR-009](ADR-009-autenticacao-do-app-com-sanctum.md) | Autenticação do app com Sanctum (token opaco por dispositivo) | Accepted | 2021-02-17 | depends on 008; relates to 014 |
| [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md) | Migração da VPS para a AWS com serviços gerenciados | Accepted | 2021-06-07 | relates to 006 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 | supersedes 005; depends on 010; relates to 012 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões (e cache) no Redis | Accepted | 2021-08-10 | depends on 010; relates to 011 |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia de campo para CPF e notas clínicas, com `cpf_hash` | Accepted | 2022-05-04 | relates to 014 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | supersedes 003; depends on 013; relates to 009 |
| [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp (Cloud API) como canal principal, SMS de fallback | Accepted | 2023-09-12 | amends 007 |

### Linha do tempo

```mermaid
timeline
    title Decisões da Horalis
    2019 : ADR-001 Monólito Laravel + Blade
         : ADR-002 PostgreSQL
         : ADR-003 Schema por clínica
         : ADR-004 Lembretes síncronos no cron
         : ADR-005 Anexos no disco local
    2020 : ADR-006 Fila Redis + worker
         : ADR-007 SMS Twilio + CanalLembrete
    2021 : ADR-008 API REST /api/v1
         : ADR-009 Sanctum
         : ADR-010 VPS para AWS
         : ADR-011 Anexos no S3
         : ADR-012 Sessões no Redis
    2022 : ADR-013 Criptografia de campos
         : ADR-014 Schema único com tenant_id
    2023 : ADR-015 WhatsApp + fallback SMS
```

Nenhuma decisão arquitetural nova foi encontrada em 2024 e 2025. Os commits desses anos são features, correções, refatorações locais e manutenção de infraestrutura (ver candidatos descartados abaixo).

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par).

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica<br/>(Superseded)"]
    ADR004["ADR-004<br/>Lembretes síncronos<br/>(Superseded)"]
    ADR005["ADR-005<br/>Anexos em disco local<br/>(Superseded)"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>SMS Twilio + CanalLembrete"]
    ADR008["ADR-008<br/>API REST /api/v1"]
    ADR009["ADR-009<br/>Sanctum"]
    ADR010["ADR-010<br/>VPS para AWS"]
    ADR011["ADR-011<br/>Anexos no S3"]
    ADR012["ADR-012<br/>Sessões no Redis"]
    ADR013["ADR-013<br/>Criptografia de campos"]
    ADR014["ADR-014<br/>Schema único + tenant_id"]
    ADR015["ADR-015<br/>WhatsApp + fallback SMS"]

    ADR014 -->|supersedes| ADR003
    ADR006 -->|supersedes| ADR004
    ADR011 -->|supersedes| ADR005
    ADR015 -->|amends| ADR007
    ADR003 -->|depends on| ADR002
    ADR009 -->|depends on| ADR008
    ADR011 -->|depends on| ADR010
    ADR012 -->|depends on| ADR010
    ADR014 -->|depends on| ADR013
    ADR008 -.->|relates to| ADR001
    ADR007 -.->|relates to| ADR006
    ADR010 -.->|relates to| ADR006
    ADR014 -.->|relates to| ADR009
    ADR012 -.->|relates to| ADR011

    classDef superseded fill:#eee,stroke:#999,color:#666
    class ADR003,ADR004,ADR005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério aplicado: a **regra dos 3 Es**. Uma decisão só vira ADR se for **estrutural** (afeta a forma do sistema e é cara de reverter), **evidente** (há registro de que foi uma escolha entre alternativas, e não o padrão do framework ou um detalhe de implementação) e **estável** (foi feita para durar, não é teste nem ajuste pontual).

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch (POC) | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não é estável.** Foi um teste com prazo ("duas semanas e a gente decide"), revertido por completo três semanas depois. Experimento revertido não vira ADR em nenhum status, nem como Rejected. O resultado ("não compensou", mais um serviço para manter) fica no histórico do git e no Slack. |
| Troca do php-cs-fixer pelo Pint | `d747518`, `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural.** É ferramenta de formatação: não muda componentes, dados nem interfaces, e se reverte trocando um binário. É assunto de engineering guideline, fora do escopo. |
| Ajuste de `timeout`, `tries` e `backoff` do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural.** É ajuste de parâmetros dentro da decisão de fila (ADR-006), feito para corrigir um incidente. Fica registrado como consequência na ADR-006. |
| Upgrades de framework e PHP (Laravel 6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é evidente como escolha.** É manutenção de versão, sem alternativas avaliadas. A escolha estrutural (Laravel monolítico) está na ADR-001. Versionar o `composer.lock` (citado no mesmo dia) é prática de repositório. |
| Remoção da classe `EmailCanal` | `5b4aca3`; `ecca671`; `16d93d2` | **Não é evidente como decisão própria.** O e-mail deixou de ser o canal padrão em 2020 (ADR-007) e saiu da cadeia de canais em `16d93d2` (ADR-015). O commit só apaga código morto. |
| Sentry para rastreamento de erros | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | **Não é evidente nem estrutural.** Não há registro de escolha entre alternativas. É um pacote de relatório plugado no handler de exceções, que se troca sem mexer na arquitetura. Aparece no HLD e no C4 como sistema externo. |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não é estrutural.** É padrão interno do Laravel (event/listener síncrono) para log e lista de espera; não cria componente de infraestrutura nem contrato externo. Sem discussão registrada. |
| Regras de deploy (não fazer deploy na sexta, janela fora do horário comercial, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2021-08-13, 2022-12-15); `docs/postmortems/2022-04-12-deploy-travado.md` (ações); `contexto/slack/geral.md` (2024-12-13) | **Não é estrutural.** É processo operacional, não arquitetura do software. |
| Convenção de nomes de branch (`feat/`, `fix/`) | `contexto/slack/arquitetura.md` (2021-07-14); mensagens de commit a partir de `2069974` | **Não é estrutural nem estável** ("ninguém segue muito"). É convenção de trabalho. |
| Extração do serviço `Disponibilidade` | `e3b2252`, `a09664a`, `8cd4f7d` | **Não é estrutural.** É refatoração local para reaproveitar regra de agenda entre painel e API; não muda containers, dados nem contratos. |
| Fuso horário por clínica no cálculo de "agora" | `a00525b`, `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é evidente como escolha.** São correções de bug (horários livres e lembretes adiantados), sem alternativas avaliadas. Registrado como consequência na ADR-014. |
| Ambiente de desenvolvimento (remover MailHog, entrypoint que espera o Postgres e roda migrations, tags fixas) | `9ca4b39`, `eff7ee9`, `989d7cc`; `contexto/slack/arquitetura.md` (2025-03-11) | **Não é estrutural.** Mexe só no `docker-compose.yml` de dev, sem impacto na arquitetura de produção. |
