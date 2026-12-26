# ADR-004: Envio síncrono de lembretes por comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima (CTO), Juliana Prado
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

O escopo do MVP incluía avisar o paciente da consulta por e-mail. No kickoff ficou registrado só "Lembretes: comando agendado no cron (detalhes com a Juliana)". Faltava definir como o envio aconteceria.

## Opções consideradas

1. **Comando Artisan agendado que seleciona e envia os e-mails na própria execução, de forma síncrona.**
2. **Needs Input:** as fontes não registram outras opções avaliadas em 2019 (por exemplo, fila desde o início). Falta saber se alguma alternativa foi discutida.

## Decisão

O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (com o cron do servidor chamando `schedule:run` a cada minuto), percorre todas as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, **envia o e-mail na hora pelo SMTP** e grava `lembrete_enviado_em`.

Motivo registrado: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, #arquitetura, 2019-06-03). O "por enquanto" mostra que a decisão já foi tomada como provisória, dimensionada para o MVP.

## Consequências

### Positivas

- Simples: nenhum componente além da aplicação, do cron e do SMTP da VPS (`docs/ARQUITETURA.md`).
- Rodava em cerca de 20 segundos com três clínicas (#arquitetura, 2020-02-11).

### Negativas

- O tempo de execução crescia com o número de clínicas e dependia da lentidão do SMTP (uma conexão SMTP por e-mail).
- Em fevereiro de 2020 uma execução levou 14 minutos. Como o cron dispara a cada 10, duas execuções se sobrepunham e enviavam o mesmo lembrete duas ou três vezes (#arquitetura, 2020-02-11).

## Por que foi substituída

O problema de lembretes duplicados levou à decisão de 2020-02-12 de tirar o envio de dentro do comando e usar fila Redis com worker dedicado (ADR-006). O comando passou a se chamar `lembretes:enfileirar` (`d79772d`).

## Evidências

- **Commits:** `2187466` (lembrete de consulta por e-mail, comando agendado), `4115d91` (não manda lembrete para agendamento cancelado), `136dc02` (testes do comando de lembrete), `d79772d` (substituição por `lembretes:enfileirar`).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` (ambos removidos depois), `app/Console/Kernel.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `docs/ARQUITETURA.md` ("Lembretes").
