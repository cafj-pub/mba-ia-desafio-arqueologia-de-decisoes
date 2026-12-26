# ADR-008: API REST versionada na URL (`/api/v1`), dentro do monólito, para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO), Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)
  - relates to [ADR-009](ADR-009-autenticacao-do-app-com-sanctum.md)

## Contexto e problema

Em fevereiro de 2021 foi fechado o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade" (ADR-001) e não havia API. App de loja não pode ser obrigado a atualizar, e "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Direcionadores da decisão

- Não quebrar contrato com versões antigas do app instaladas.
- Versão visível no log e simples de rotear.
- Aproveitar o monólito existente.

## Opções consideradas

1. **REST com a versão na URL** (`/api/v1/...`), no mesmo monólito (`routes/api.php`).
2. **REST com a versão no cabeçalho** (Marcos: "não seria mais 'correto'?").
3. **API GraphQL**, prevista em 2019 nos "Próximos passos" de `docs/ARQUITETURA.md` ("App do paciente em React Native, consumindo uma API GraphQL").

## Decisão

Escolhida a opção 1: **REST, versão na URL, dentro do monólito.** "A api mora no mesmo monolito, em routes/api.php" (Rafael). Se o contrato mudar muito, "vira /api/v2 e a v1 continua viva até o pessoal atualizar" (Beatriz).

- Opção 2: descartada porque "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url".
- Opção 3: **Needs Input.** A discussão de 2021 não menciona GraphQL. Falta saber se a ideia de 2019 foi avaliada e descartada, e por quê, ou se foi esquecida com a troca de pessoas.

## Consequências

### Positivas

- `/api/v1` em produção em 2021-03-24. O app 3.0 (2023) "continua usando /api/v1, não precisou de v2" (#arquitetura, 2023-08-01).
- Reaproveita models, regras de agenda e o serviço de disponibilidade com o painel (`8cd4f7d`).

### Negativas

- Compromisso de manter a v1 compatível enquanto houver app antigo instalado. Mudanças de contrato precisam ser aditivas (ex.: `reagendar_de` opcional em `09c6423`).
- O contrato da API não está versionado no repositório: ficava num workspace do Postman, e o link chegou a quebrar (#arquitetura, 2021-02-22 e 2022-01-19).
- A API divide o processo, o deploy e as falhas com o painel. No incidente de 2022 ela também devolveu 500 (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Evidências

- **Commits:** `4381c6b` (instala sanctum e cria `routes/api.php` da v1), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `09c6423` (reagendamento pelo app).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 a 2021-03-24; 2023-07-05; 2023-08-01); `docs/ARQUITETURA.md` ("Próximos passos").
