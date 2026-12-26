# ADR-014: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas.md)
  - relates to [ADR-009](ADR-009-autenticacao-do-app-com-sanctum.md)

## Contexto e problema

No deploy de 2022-04-12, o `tenants:migrate` levou 5h30 para passar pelos 380 schemas. Enquanto isso, as clínicas ainda não migradas ficaram com erro 500 no painel, no app e nos lembretes (`docs/postmortems/2022-04-12-deploy-travado.md`). A primeira ação do postmortem foi "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 registrou os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380 na época; previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Direcionadores da decisão

- Migration que roda uma vez só, independente do número de clínicas.
- Deploy sem estado misto.
- Isolamento entre clínicas mantido, mesmo sem separação física (orientação da DPO).

## Opções consideradas

1. **(a) Manter um schema por clínica, com migrations em paralelo** (protótipo da Juliana: de 5h30 para uns 50 minutos com 8 processos).
2. **(b) Um banco por clínica** (Thiago, por completude).
3. **(c) Schema único com Row Level Security do Postgres** (Beatriz).
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (Rafael e Marcos).

## Decisão

Escolhida a opção (d):

- todas as tabelas da clínica passam a ter `tenant_id`;
- trait `BelongsToTenant` nos models, com escopo global que filtra por `tenant_id` e preenche o campo na criação;
- middleware que identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant da requisição em `TenantContext`;
- o `tenants:migrate` deixa de existir; volta a ser o `php artisan migrate` normal.

Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto."

Descartes:

- (a) "Só reduz o tempo; não muda a natureza do problema". O estado misto continua, e índices em tabelas grandes em paralelo podem derrubar o desempenho para todos.
- (b) Piora a migração (380 bancos) e a gestão de conexões, e o limite de conexões do RDS já preocupava.
- (c) Conflita com o pool de conexões: a variável de sessão de uma requisição pode vazar para a seguinte. Além disso, "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Condição: a unificação só começaria depois da criptografia de campos em produção e dos dados convertidos (ADR-013).

Execução: trait e escopo (`396964c`), middleware `IdentificarTenant` (`e75b0d0`), migrations com `tenant_id` (`08fab1a`), comando de cópia dos schemas (`f60eb60`), testes de isolamento (`f61f605`), remoção do schema por clínica (`827b1b7`, 2022-06-28). A janela de sábado terminou com "contagens batendo em todas as tabelas" (#arquitetura, 2022-06-27). Ajuste posterior na API: tenant identificado pelo dono do token (`9356b12`, 2022-07-12). Limpeza dos comandos já executados em `d7a7363`.

## Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`): o motivo é o **deploy** (tempo de migration e estado misto). A economia de RDS aparece só como "efeito colateral bem-vindo" e "**Não foi motivo da escolha**". Rafael "pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **#geral, 2023-10-17** (`contexto/slack/geral.md`): Helena, montando slides para o conselho, afirma que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Motivos:

1. É contemporânea à decisão e foi escrita na própria reunião, com os cinco decisores presentes.
2. Ela antecipa e descarta explicitamente a leitura de economia.
3. A conversa de 2023 aconteceu 17 meses depois, fora do canal técnico. A resposta do Thiago confirma o **efeito** (a conta caiu), que a ata já previa, mas não fala do **motivo**.
4. O postmortem, que originou a avaliação, trata só de deploy e disponibilidade.

## Consequências

### Positivas

- Uma única migration por deploy e nenhum estado misto entre clínicas.
- Menos conexões e metadados no banco; a conta de infraestrutura caiu depois (efeito, não motivo).
- Testes automatizados de isolamento entre clínicas (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), como pediram a ata e a DPO.

### Negativas

- O isolamento passa a depender de disciplina de código: SQL cru, `DB::table` ou `withoutGlobalScopes` fogem do escopo global. A mitigação combinada foi revisão obrigatória e testes.
- O `TenantScope` só filtra quando há tenant no contexto. Fora de requisição (comandos e jobs), as consultas não são filtradas automaticamente, e cada comando filtra `tenant_id` à mão (ex.: `EnfileirarLembretes`, `AvisarListaEspera`).
- A reescrita do `lembretes:enfileirar` na unificação introduziu o bug de fuso (comparação com o `now()` do Postgres em UTC). Lembretes saíram 3h adiantados até o hotfix `81c9949` (#geral, 2022-11-08).
- Entre `827b1b7` (2022-06-28) e `9356b12` (2022-07-12), a API identificava a clínica pelo cabeçalho `X-Clinica` (`IdentificarTenantPorCabecalho`) antes de autenticar o token.

### Diferença entre o plano e o código

A ata previa que "os jobs carregam o `tenant_id` no payload". Em `827b1b7`, o `EnviarLembreteAgendamento` **perdeu** o `tenantId` e passou a carregar só o `agendamentoId`. No HEAD, o job busca o agendamento pelo id sem contexto de tenant. **Needs Input:** as fontes não explicam o desvio do plano.

## Evidências

- **Commits:** `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12`, `d7a7363`, `81c9949`.
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`), `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27); `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
