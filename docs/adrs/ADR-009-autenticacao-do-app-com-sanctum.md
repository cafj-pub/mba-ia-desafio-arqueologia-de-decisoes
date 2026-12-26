# ADR-009: Autenticação do app do paciente com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)
  - relates to [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (mudou a forma de identificar a clínica do token)

## Contexto e problema

A API do app (ADR-008) precisava autenticar pacientes. Requisito levantado pela Juliana: se o paciente perde o celular ou a clínica bloqueia o paciente, é preciso conseguir derrubar o acesso.

## Direcionadores da decisão

- Revogação simples de acesso por dispositivo.
- Evitar "reinventar sessão em cima de jwt".
- Preferir componente oficial do Laravel a dependência de terceiro.

## Opções consideradas

1. **JWT stateless com `tymon/jwt-auth`**, que a Beatriz usava no emprego anterior, com revogação por blacklist no cache ou token curto com refresh.
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Escolhida a opção 2: **Sanctum, com um token por dispositivo.** "Revogar é apagar a linha" (Rafael). "É oficial do laravel, menos uma dependência de terceiro" (Beatriz).

A opção 1 foi descartada porque JWT stateless "é chato de revogar", e as saídas (blacklist ou refresh) equivaliam a reconstruir sessão.

Detalhe da época (2021-02-18): como havia um schema por clínica (ADR-003), a tabela `personal_access_tokens` ficou no schema da clínica, e o app mandava o slug da clínica no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (`e75f608`). Com a unificação (ADR-014), a clínica passou a ser identificada pelo dono do token (`9356b12`, 2022-07-12). O login (`POST /api/v1/auth/token`) continua recebendo o slug `clinica`.

## Consequências

### Positivas

- Revogação por dispositivo apagando o registro do token.
- Sem dependência de terceiros para autenticação.
- O paciente passou a ter senha própria do app, definida na ficha do paciente pela recepção (`7e10085`).

### Negativas

- Cada requisição autenticada consulta a tabela de tokens no banco.
- No HEAD, `config/sanctum.php` está com `'expiration' => null`, ou seja, os tokens não expiram por padrão (ver riscos no `docs/HLD.md`). **Needs Input:** as fontes não dizem se a ausência de expiração foi intencional.

## Evidências

- **Commits:** `4381c6b` (instala sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido em `9356b12`).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
