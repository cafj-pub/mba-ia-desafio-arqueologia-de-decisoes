# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) (a API do app passou a morar dentro deste mesmo monólito)

## Contexto e problema

Em abril de 2019 a Horalis precisava colocar um MVP em produção para três clínicas parceiras em **três meses**, com prazo inegociável porque a primeira mensalidade começava a contar em julho. O escopo era de formulários e listagens: agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. O time técnico tinha duas pessoas (Rafael e Juliana).

A pergunta era: com que stack e com que forma de aplicação construir o sistema?

## Direcionadores da decisão

- Prazo de três meses, sem espaço para curva de aprendizado.
- Domínio do time em PHP e Laravel.
- Telas do MVP sem necessidade de interface muito dinâmica.
- Evitar manter dois projetos (API + front) com duas pessoas.

## Opções consideradas

1. **Monólito PHP/Laravel com telas Blade renderizadas no servidor.**
2. **Back-end em Node com uma SPA em React.**

## Decisão

Escolhida a opção 1: **um monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.**

A opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação e o prazo não comportava a curva de aprendizado. A ata registra que Rafael comentou que poderia fazer sentido rever isso no futuro, se houvesse app ou front mais rico.

O primeiro dia do repositório confirma a decisão: o projeto nasce em Laravel 5.8 (`c5c258b`) e, no mesmo dia, o front-end do skeleton (Vue, Sass, webpack) é removido "vamos de blade puro" (`92b00f0`).

## Consequências

### Positivas

- MVP entregue no prazo: "MVP no ar pras três parceiras" em 2019-07-01 (#arquitetura).
- Um único projeto, um único deploy e nenhum build de JavaScript (`docs/ARQUITETURA.md`).
- O mesmo monólito absorveu depois a API do app do paciente (ADR-008) sem criar um segundo serviço.
- A previsão de 2019 de separar a agenda num microsserviço em 2020 (`docs/ARQUITETURA.md`, "Próximos passos") não se concretizou; o HEAD continua sendo um único aplicativo Laravel.

### Negativas

- Telas sem interatividade rica; qualquer front mais dinâmico exigiria rever a decisão (ressalva do próprio Rafael na ata).
- Painel, API, comandos agendados e worker compartilham o mesmo código e as mesmas dependências; upgrades de framework afetam tudo de uma vez (ex.: `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`).

## Evidências

- **Commits:** `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove frontend do skeleton, "vamos de blade puro"), `5a498bb` (layout base do painel), `40d1dc9` (upgrade para Laravel 10 / PHP 8.2, ainda monólito).
- **Arquivos:** `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `webpack.mix.js` (removido em `92b00f0`).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, decisão e alternativa descartada); `docs/ARQUITETURA.md` (visão geral); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
