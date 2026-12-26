# HLD — Horalis (estado atual)

- **Escopo:** o sistema como está no HEAD da `main` (último commit de código: `989d7cc`, 2025-11-18), conferido no código.
- **Produção:** o repositório não traz infraestrutura de produção (não há IaC). O que se diz aqui sobre produção vem dos rastros: `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/slack/*`. Está marcado como **(rastro)**.
- **Não usar como fonte do estado atual:** `docs/ARQUITETURA.md` (julho de 2019). Ele descreve um sistema que não existe mais: schema por clínica, e-mail síncrono, disco local, sessão em arquivo e VPS. O mapa das diferenças está em [`docs/adrs/mapeamento-legado.md`](adrs/mapeamento-legado.md).
- Decisões que explicam o desenho: [`docs/adrs/README.md`](adrs/README.md). Diagramas: [`docs/c4/`](c4/).

---

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, precisa:

- oferecer à equipe da clínica (admin, recepção, profissional) um **painel web** para agenda, pacientes, profissionais, anexos e lista de espera;
- expor ao **app do paciente** uma API estável, que não quebre versões antigas instaladas, para consultar horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar **lembretes automáticos** de consulta, 24h antes, por WhatsApp com fallback para SMS;
- manter os dados de cada clínica **isolados** entre si e proteger dados sensíveis (CPF, notas clínicas) conforme a LGPD;
- permitir deploys com uma única migration, independente do número de clínicas (cerca de 900 clínicas ativas em 2025-02, segundo `contexto/slack/geral.md`).

## 2. Arquitetura geral

**Monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)), com três formas de execução da mesma base de código:

| Processo | Comando | Papel |
|----------|---------|-------|
| **app** (PHP-FPM atrás do nginx) | `php-fpm` | painel Blade (`routes/web.php`) e API `/api/v1` (`routes/api.php`) |
| **worker** | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | executa os jobs de lembrete ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)) |
| **scheduler** | `php artisan schedule:work` | dispara `lembretes:enfileirar` a cada 10 minutos ([ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md)) |

Infraestrutura de apoio:

| Componente | Desenvolvimento (`docker-compose.yml`) | Produção (rastro) | ADR |
|------------|----------------------------------------|-------------------|-----|
| Servidor web | `nginx:1.27.5-alpine` (porta 8080, gzip) | instâncias da aplicação atrás de um balanceador de carga | [ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md) |
| Banco relacional | `postgres:16.15-alpine` (bancos `horalis` e `horalis_test`) | Amazon RDS (PostgreSQL), uma instância | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-010](adrs/ADR-010-migracao-da-vps-para-a-aws.md) |
| Fila, cache e sessão | `redis:7.2.16-alpine` | Amazon ElastiCache (Redis) | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md) |
| Armazenamento de anexos | `adobe/s3mock:4.7.0` (bucket `horalis-anexos`) | Amazon S3 (bloqueio de acesso público, criptografia) | [ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |

Serviços externos: **Meta WhatsApp Cloud API** e **Twilio (SMS)** para lembretes ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md), [ADR-007](adrs/ADR-007-canal-de-lembrete-sms-twilio-com-interface.md)), e **Sentry** para erros. O sistema **não envia e-mail** a pacientes: o MailHog saiu do compose em `9ca4b39`, e `MAIL_MAILER=log` em `.env.example`.

Multi-tenancy: **schema único com `tenant_id` e escopo global** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).

```
Equipe da clínica ──HTTPS──> [balanceador] ──> nginx ──FastCGI──> app (Laravel) ──SQL──> PostgreSQL
App do paciente ───HTTPS/JSON /api/v1──────────┘                    │  ├─Redis (sessão, cache, fila)
                                                                     │  └─S3 (anexos; URL pré-assinada)
scheduler ──lembretes:enfileirar──> Redis (fila notificacoes) ──> worker ──HTTPS──> WhatsApp Cloud API
                                                                               └──fallback──> Twilio SMS
```

## 3. Componentes (dentro do container da aplicação)

| Componente | Onde | Responsabilidade |
|------------|------|------------------|
| Controllers do painel | `app/Http/Controllers/*Controller.php` + `resources/views/**` | agenda do dia, novo agendamento, mudança de status, pacientes (busca por nome e por CPF), profissionais, anexos, lista de espera, login/logout |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/*` + `app/Http/Resources/AgendamentoResource.php` | token do paciente, horários livres, agendamentos (listar, criar/reagendar, cancelar) ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md)) |
| Autenticação | guard `web` (sessão) para a equipe; Sanctum (`auth:sanctum`) para o paciente | [ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md) |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/{TenantContext,TenantScope,BelongsToTenant}.php` | identifica a clínica pelo usuário ou pelo dono do token e filtra os models por `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | horários livres (disponibilidades, bloqueios, agendamentos não cancelados) e detecção de conflito; usado pelo painel e pela API |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/**` | seleção dos agendamentos das próximas 24h no fuso de cada clínica, trava anti-duplicidade no cache, envio por cadeia de canais `whatsapp > sms` ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md), [ADR-007](adrs/ADR-007-canal-de-lembrete-sms-twilio-com-interface.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | upload para o S3 e geração de URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) |
| Criptografia | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; `app/Criptografia/HashCpf.php` | criptografia de campo e HMAC do CPF para busca ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)) |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/{RegistrarMudancaDeStatus,AvisarListaEspera}.php` | log de mudança de status e marcação da lista de espera quando um agendamento é cancelado (síncrono) |
| Comandos de operação | `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` | agendamento de lembretes, relatório de faltas por profissional, conversão de dados legados |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. Navegador → (balanceador) → nginx → PHP-FPM.
2. Grupo `web`: cookies criptografados, sessão no Redis, CSRF.
3. `auth` (sessão) → `tenant` (`IdentificarTenant`): carrega o `Tenant` do `user->tenant_id` e o guarda no `TenantContext`.
4. O controller usa os models com `BelongsToTenant`. O `TenantScope` acrescenta `where tenant_id = ?` a cada consulta Eloquent.
5. A view Blade é renderizada no servidor.
6. Anexo: `GET /anexos/{id}` confere login e tenant e **redireciona** para uma URL pré-assinada do S3, válida por 10 minutos.

### 4.2 API do app (paciente)

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`. O slug define o tenant, e o paciente é buscado dentro dele. A resposta traz um token Sanctum.
2. Demais rotas: `Authorization: Bearer <token>` → `auth:sanctum` → `tenant` (tenant do dono do token) → controller.
3. `POST /api/v1/agendamentos`: transação com `lockForUpdate` no profissional, checagem de conflito (409) e de horário dentro da agenda (422). Cria o agendamento e, se vier `reagendar_de`, cancela o anterior, o que dispara `AgendamentoStatusAlterado`.
4. Limite de 60 requisições por minuto por usuário ou IP (`RouteServiceProvider`).

### 4.3 Lembretes

1. `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. Para cada clínica: calcula "agora" no fuso da clínica (`Tenant::agora()`), seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24h e, para cada um, `Cache::add("lembretes:enfileirado:{id}")` (1h) antes de despachar `EnviarLembreteAgendamento` na fila `notificacoes`.
3. O `worker` executa o job (`timeout=30`, `tries=3`, `backoff=[30,120,300]`): recarrega o agendamento, confere se continua ativo e sem lembrete e chama o `CanalLembrete`.
4. `CanalComFallback`: tenta o WhatsApp (só se `aceita_whatsapp` e houver telefone). Se o paciente não aceitou ou o envio falhou, tenta o SMS (Twilio). Se todos falharem, lança `FalhaNoEnvioDoLembrete` e o job é retentado e, por fim, vai para `failed_jobs`.
5. Sucesso: grava `lembrete_enviado_em`.

## 5. Modelo de dados

PostgreSQL, **schema único** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). Todas as tabelas de domínio têm `tenant_id` (FK para `tenants`, indexada).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    profissionais ||--o{ disponibilidades : "faixas semanais"
    profissionais ||--o{ bloqueios : "folgas (null = clínica toda)"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : "duração define o fim"
    agendamentos ||--o{ anexos : "arquivo no S3"
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokens Sanctum (morph)"
```

| Tabela | Campos relevantes |
|--------|-------------------|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`). A coluna `schema` foi removida em `827b1b7` |
| `users` | `tenant_id`, `email` (único global), `password`, `papel` (`admin`, `recepcao`, `profissional`) |
| `profissionais`, `servicos` | `ativo`; `duracao_minutos` |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` |
| `bloqueios` | `profissional_id` (nulo = clínica inteira), `data`, `data_fim` |
| `pacientes` | `cpf` (**criptografado**), `cpf_hash` (HMAC-SHA256, indexado), `telefone`, `email` (único por `tenant_id`), `senha` (hash, app), `aceita_whatsapp` |
| `agendamentos` | `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `lembrete_enviado_em`, `link_teleconsulta`, `convenio`, `notas_clinicas` (**criptografado**); índice `(profissional_id, inicio)` |
| `anexos` | `caminho` (chave no S3: `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}`), `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | `paciente_id`, `profissional_id`/`servico_id` opcionais, `data_desejada`, `avisado_em` |
| infraestrutura | `personal_access_tokens` (com `expires_at`), `failed_jobs`, `password_resets` |

## 6. Interfaces públicas

### 6.1 API REST v1 (app do paciente) — [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md)

| Método e rota | Auth | Descrição |
|---------------|------|-----------|
| `POST /api/v1/auth/token` | — | `{email, senha, clinica, dispositivo?}` → `{token, tipo: "Bearer", paciente}` (201) ou 422 |
| `GET /api/v1/horarios?profissional_id&servico_id&data` | Bearer | horários livres (`H:i`) do dia; rejeita data no passado |
| `GET /api/v1/agendamentos` | Bearer | agendamentos do paciente, paginados (20), com profissional e serviço |
| `POST /api/v1/agendamentos` | Bearer | `{profissional_id, servico_id, inicio: "AAAA-MM-DD HH:MM", convenio?, reagendar_de?}` → 201, 409 (horário ocupado) ou 422 |
| `DELETE /api/v1/agendamentos/{id}` | Bearer | cancela (204); 404 se não for do paciente |

Regra de evolução: mudanças compatíveis na v1; mudança incompatível vira `/api/v2`, com a v1 mantida enquanto houver app antigo.

### 6.2 Painel web (Blade, sessão)

`/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca` (por CPF), `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera`.

### 6.3 Operação

- `GET /health` → `{"status":"ok"}` (sem autenticação).
- Comandos Artisan: `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar`.

### 6.4 Integrações de saída

| Destino | Protocolo | Uso |
|---------|-----------|-----|
| Meta WhatsApp Cloud API | HTTPS (Graph API, `WHATSAPP_API_VERSION`, padrão `v18.0`), template `lembrete_consulta` | lembrete principal |
| Twilio | HTTPS REST (`/2010-04-01/Accounts/{sid}/Messages.json`) | lembrete fallback |
| Amazon S3 | HTTPS (API S3, URL pré-assinada) | anexos |
| Sentry | HTTPS (SDK `sentry-laravel` 4) | erros |

## 7. Escalabilidade

- **Aplicação sem estado local:** sessão e cache no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)), anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Isso permite várias instâncias atrás do balanceador; havia duas em 2022 (rastro).
- **Trabalho assíncrono:** lembretes saem da requisição e do scheduler e vão para a fila `notificacoes`, consumida por worker escalável à parte ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)).
- **Banco:** uma única instância RDS (rastro). O schema único fez a migration rodar uma vez por deploy, sem depender do número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Limites conhecidos:** `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 minutos; a busca por nome usa `ilike '%termo%'` (o POC de busca dedicada foi revertido em 2023 porque o volume ainda não justificava); o scheduler precisa rodar em uma única instância.

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id` em todos os models de domínio e testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados pela aplicação (cast `encrypted`, chave da aplicação) e busca por CPF via `cpf_hash` (HMAC com `CPF_HASH_KEY`, separada do banco) ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)). Disco do RDS criptografado (rastro).
- **Autenticação:** equipe por e-mail e senha com sessão (cookie criptografado, CSRF); pacientes por token Sanctum opaco por dispositivo, revogável apagando o registro ([ADR-009](adrs/ADR-009-autenticacao-do-app-com-sanctum.md)). Senhas com hash (`hashed`).
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, emitida depois do login ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). Upload limitado a 10 MB e a `pdf,jpg,jpeg,png,txt`.
- **API:** rate limit de 60 req/min; um paciente só vê e cancela os próprios agendamentos (404 para os de outros, `c982411`).
- **Segredos:** credenciais de Twilio, Meta, AWS e chaves de criptografia vêm do ambiente (`.env`), não do código.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4), `SENTRY_TRACES_SAMPLE_RATE=0` por padrão, ou seja, sem tracing de performance. O postmortem de 2022 registra um alerta para mais de 500 eventos iguais em 5 minutos (rastro).
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`, para contêineres, desde `69b2887`). Logs de domínio: mudança de status de agendamento (`RegistrarMudancaDeStatus`), aviso da lista de espera, falha de canal no fallback (`warning`) e, em dev, o envio simulado pelo `LogCanal`.
- **Filas:** jobs que esgotam as tentativas ficam em `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Saúde:** `GET /health` devolve `ok` estático, sem checar banco, Redis ou S3. No compose de dev, o healthcheck do `app` espera migrations e seed (`/tmp/horalis-pronto`).

## 10. Riscos

Riscos observados na leitura do código e das fontes. As ADRs só registram o que foi decidido; avaliação e problemas ficam aqui.

| # | Risco | Evidência | Impacto |
|---|-------|-----------|---------|
| R1 | **O escopo de tenant libera tudo quando não há contexto.** O `TenantScope` só filtra se há tenant no `TenantContext`. Em comandos, jobs e no login, as consultas Eloquent enxergam todas as clínicas, e cada ponto precisa filtrar `tenant_id` à mão. | `app/Tenancy/TenantScope.php`; `EnfileirarLembretes`, `AvisarListaEspera` filtram manualmente | Vazamento entre clínicas se um novo comando ou job esquecer o filtro |
| R2 | **Jobs sem `tenant_id` no payload**, diferente do plano da ata de 2022-05-20. | `app/Jobs/EnviarLembreteAgendamento.php`; `827b1b7` | Hoje é seguro porque busca por id, mas não estabelece contexto para código futuro do job |
| R3 | **SQL cru fora do escopo global** (`DB::table`) no comando de criptografia. | `app/Console/Commands/CriptografarDadosPacientes.php` | Exemplo do padrão que a ata de 2022-05-20 mandou revisar |
| R4 | **Papéis não aplicados.** `users.papel` existe, mas nenhuma rota ou controller verifica o papel; ele só aparece no layout. | `app/Models/User.php`; `resources/views/layouts/painel.blade.php` | Qualquer usuário da clínica acessa todas as telas e as notas clínicas |
| R5 | **Tokens Sanctum sem expiração** (`'expiration' => null`). A coluna `expires_at` existe, mas o login não a preenche. | `config/sanctum.php`; `AuthController` | Token roubado vale até ser revogado manualmente |
| R6 | **URL pré-assinada compartilhável** por 10 minutos, sem nova checagem. | `ArmazenamentoAnexos::VALIDADE_MINUTOS` | Exposição de exame se a URL vazar |
| R7 | **Redis como ponto único** de fila, cache (trava de lembretes) e sessão. | `.env.example`; [ADR-012](adrs/ADR-012-sessoes-no-redis.md) | Queda do Redis derruba o login do painel e os lembretes; perda do cache pode reenfileirar lembretes (o job ainda checa `lembrete_enviado_em`) |
| R8 | **Lembrete depende de dois provedores externos** e de template e versão da Graph API (`v18.0` como padrão). | `config/lembretes.php` | Mudança de versão ou template na Meta, ou instabilidade da Twilio, afeta todas as clínicas |
| R9 | **Lista de espera não avisa o paciente.** `AvisarListaEspera` só grava `avisado_em` e escreve no log, apesar do commit "avisa a lista de espera". | `app/Listeners/AvisarListaEspera.php`; `3f24942` | Funcionalidade que parece entregue mas não notifica ninguém |
| R10 | **Escala do `lembretes:enfileirar`**: laço sequencial por clínica a cada 10 minutos, o mesmo tipo de crescimento que derrubou o lembrete síncrono em 2020. | `EnfileirarLembretes`; [ADR-004](adrs/ADR-004-lembretes-sincronos-por-comando-agendado.md) | Execução longa com cerca de 900 clínicas; `withoutOverlapping` atrasaria lembretes |
| R11 | **Health check superficial**: não testa dependências. | `routes/web.php` | Balanceador mantém no ar instância sem banco ou Redis |
| R12 | **Documentação enganosa**: `docs/ARQUITETURA.md` descreve o sistema de 2019 como atual, e o contrato da API vive fora do repo (Postman). | `docs/ARQUITETURA.md`; Slack 2021-02-22, 2022-01-19 | Agentes de IA e pessoas novas tratam como vigente o que já mudou |
| R13 | **Chaves de criptografia**: perda ou rotação da chave da aplicação ou da `CPF_HASH_KEY` torna CPF e notas ilegíveis, ou a busca inútil. Não há procedimento de rotação nas fontes. | [ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md) | Perda de dados sensíveis |
| R14 | **Dados pessoais em log** no driver `log` dos canais (telefone e mensagem com o primeiro nome). | `app/Lembretes/Canais/LogCanal.php` | Aceitável em dev; não pode ser usado em produção |
