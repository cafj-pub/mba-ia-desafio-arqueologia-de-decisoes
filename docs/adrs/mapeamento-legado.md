# Mapeamento do legado (artefato intermediário)

Rascunho de trabalho usado para chegar às ADRs. Não é uma ADR. Registra, para cada candidato, de onde veio o **o quê** (commit), de onde veio o **porquê** (rastro) e o resultado da triagem pelos 3 Es.

Legenda da coluna "porquê": ✅ rastro explica · ⚠️ explica em parte · ❌ nenhum rastro (Needs Input)

| Candidato | Primeiro registro | Commits que implementam | Porquê | Triagem |
|-----------|-------------------|-------------------------|--------|---------|
| Monólito Laravel + Blade | ata 2019-04-02 | `c5c258b`, `92b00f0` | ✅ ata kickoff | ADR-001 |
| PostgreSQL | ata 2019-04-02 | `c5c258b` | ❌ "já deixou configurado" | ADR-002 (Needs Input) |
| Schema por clínica | ata 2019-04-02 | `7a4da6a`, `797ec44`, `47031f4` | ✅ ata kickoff + `docs/ARQUITETURA.md` | ADR-003 (Superseded) |
| Lembrete síncrono no cron | ata 2019-04-02 | `2187466` | ⚠️ "por enquanto síncrono mesmo" | ADR-004 (Superseded) |
| Anexos em disco local | `33e9bfb` | `33e9bfb` | ❌ | ADR-005 (Superseded, Needs Input) |
| Sessão em arquivo | `c5c258b` (padrão do framework) | — | ❌ | Não é ADR: padrão do Laravel, sem escolha registrada; tratado no contexto da ADR-012 |
| Fila Redis + worker | Slack 2020-02-11 | `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75` | ✅ Slack | ADR-006 |
| SMS Twilio + `CanalLembrete` | Slack 2020-03-10 | `850b301`, `8aad430`, `ecca671` | ✅ Slack (provedor ⚠️) | ADR-007 |
| API REST `/api/v1` | `docs/ARQUITETURA.md` 2019 (previa GraphQL) / Slack 2021-02-17 | `4381c6b` … `4f09b9c` | ✅ Slack (GraphQL ❌) | ADR-008 |
| Sanctum | Slack 2021-02-17 | `4381c6b`, `e75f608` | ✅ Slack | ADR-009 |
| VPS → AWS | `69b2887` (2021-05-11) | `69b2887`, `cad4e26`, `d93c79b` | ❌ só anúncio | ADR-010 (Needs Input) |
| Scheduler em contêiner | `d93c79b` | `d93c79b` | ❌ | Incluído na ADR-010 (consequência da saída da VPS) |
| Anexos no S3 | Slack 2021-08-10 | `72295a3`, `1eec607`, `220dd2e` | ✅ Slack | ADR-011 |
| Sessão no Redis | Slack 2021-08-10 | `4e96d46` | ✅ Slack | ADR-012 |
| Criptografia de campos | e-mail 2022-05-03 | `1be1d22`, `98ff77d`, `1896d92` | ✅ e-mail DPO | ADR-013 |
| Schema único + `tenant_id` | postmortem 2022-04-14 / ata 2022-05-20 | `396964c` … `827b1b7`, `9356b12` | ✅ ata, ⚠️ divergência no #geral | ADR-014 |
| WhatsApp + fallback | Slack 2020-03-10 (pedido) / #geral 2023-09-12 | `174d1ba`, `e1dc55f`, `16d93d2` | ✅ #geral (opt-in ❌) | ADR-015 |
| Meilisearch (POC) | #geral 2023-05-09 | `a08461f` … revertido em `c99efbb` | ✅ | Descartado: não estável |
| Pint | #geral 2023-01-10 | `d179407`, `97ab0bf` | ✅ | Descartado: não estrutural |
| Timeout/tries/backoff | Slack 2024-03-12 | `83763e2` | ✅ | Descartado: ajuste dentro da ADR-006 |
| Upgrades de framework | — | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | — | Descartado: manutenção |
| Remoção do `EmailCanal` | — | `5b4aca3` | ❌ | Descartado: código morto após ADR-015 |
| Sentry | — | `2bc64ae` | ❌ | Descartado: não estrutural e sem escolha registrada |
| Evento de status + listeners | — | `8aad4ed`, `9c5c3ab` | ❌ | Descartado: padrão interno |
| Regras de deploy | Slack / postmortem | — | ✅ | Descartado: processo |
| Convenção de branch | Slack 2021-07-14 | — | ✅ | Descartado: convenção |
| Serviço `Disponibilidade` | — | `e3b2252`, `8cd4f7d` | ❌ | Descartado: refatoração local |
| Fuso por clínica | #geral 2022-11-08 | `a00525b`, `81c9949` | ✅ | Descartado: correção de bug |
| Ambiente de dev | Slack 2025-03-11 | `9ca4b39`, `eff7ee9`, `989d7cc` | ✅ | Descartado: só dev |

## Divergências e lacunas encontradas

- **Motivo da unificação (ADR-014):** a ata de 2022-05-20 diz "deploy"; o #geral de 2023-10-17 diz "economia de RDS". Adotada a ata (justificativa na ADR).
- **Plano × código (ADR-014):** a ata previa `tenant_id` no payload dos jobs; o código removeu.
- **`docs/ARQUITETURA.md` desatualizado:** descreve Laravel 5.8, schema por clínica, e-mail síncrono, disco local, sessão em arquivo, VPS, `scripts/deploy.sh` e, como próximos passos, GraphQL e microsserviço de agenda. Nada disso vale no HEAD. O documento foi mantido como está (restrição do desafio) e o retrato atual está no `docs/HLD.md`.
- **Piloto do WhatsApp (ADR-015):** citado para jul–ago/2023, mas o código só entra na `main` em 2023-09-05.
