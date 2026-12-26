# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - relates to [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) (o isolamento por schema usa recursos do PostgreSQL)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e usuários. A ata do kickoff lista o banco entre os "outros pontos de stack" com uma única linha: "Banco: Postgres (o Rafael já deixou configurado)". Não há discussão registrada.

## Opções consideradas

1. **PostgreSQL** (a única registrada).
2. **Needs Input:** as fontes não registram nenhuma alternativa avaliada (por exemplo, MySQL, que era o padrão mais comum do Laravel 5.8). Falta saber se outras opções foram consideradas e por que foram descartadas.

## Decisão

Usar **PostgreSQL** como banco da aplicação. Desde o primeiro commit a conexão padrão em `config/database.php` é `pgsql`, e o banco continua sendo PostgreSQL no HEAD (versão 16 no compose desde `c83bd4a`; RDS gerenciado em produção desde a migração para a AWS, ADR-010).

**Needs Input — motivo:** a ata diz só que o Rafael "já deixou configurado". Não diz por que Postgres. Falta confirmar se pesou a familiaridade do Rafael, o suporte a schemas (usado logo depois na ADR-003) ou outro fator. Não se deve presumir que o banco foi escolhido para viabilizar a ADR-003: as duas aparecem na mesma reunião, mas nenhuma fonte liga uma à outra.

## Consequências

### Positivas

- O suporte a schemas e a `search_path` viabilizou o isolamento por clínica da ADR-003 (`7a4da6a`).
- Banco gerenciado disponível na AWS (RDS), usado desde 2021 (ADR-010; `docs/postmortems/2022-04-12-deploy-travado.md`).
- A busca de pacientes por nome usa `ilike` do PostgreSQL (`app/Http/Controllers/PacienteController.php`).

### Negativas

- O código depende de recursos específicos do PostgreSQL (`ilike`; na época, `search_path` por schema). Trocar de banco exigiria ajustes.
- O fuso do `now()` do Postgres (UTC) divergia do horário gravado nos agendamentos e causou o bug dos lembretes adiantados em 2022 (`81c9949`; #geral 2022-11-08).

## Evidências

- **Commits:** `c5c258b` (projeto inicial com `config/database.php` e `docker-compose.yml`), `ea99585` (postgres 13 no compose), `3962b4f` (postgres 15), `c83bd4a` (postgres 16).
- **Arquivos:** `config/database.php`, `docker-compose.yml`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL").
