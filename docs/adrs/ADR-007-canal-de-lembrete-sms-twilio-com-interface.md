# ADR-007: Lembretes por SMS via Twilio, atrás da interface `CanalLembrete`

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), Marcos Teixeira, Juliana Prado
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)
  - relates to [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto e problema

Em março de 2020 seis clínicas relataram a mesma coisa à Helena: "paciente não lê e-mail". A Odonto Vila Mariana mediu as faltas subindo para 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp.

## Direcionadores da decisão

- Reduzir faltas: o paciente não abre o e-mail, "não é questão de horário" (Helena).
- Rapidez: WhatsApp oficial era "bem burocrático"; SMS "dá pra fazer rápido" (Juliana).
- Deixar o sistema preparado para WhatsApp no futuro (Helena).

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (ex.: 24h e 2h antes), proposta do Marcos.
2. **WhatsApp.**
3. **SMS por provedor externo.**

## Decisão

Escolhida a opção 3: **SMS por provedor externo (Twilio)**, com o envio **atrás de uma interface `CanalLembrete`** (`enviar($paciente, $mensagem)`). O e-mail vira só uma implementação dela e o SMS é outra. "Quando vier whatsapp é só mais uma" (Rafael).

- A opção 1 foi descartada porque "ficar só no e-mail não resolve as faltas".
- A opção 2 foi adiada pela burocracia do WhatsApp oficial na época.
- Escolha do canal: "um canal pra todo mundo, configurado no .env". O padrão de `LEMBRETES_CANAL` passou de `email` para `sms` em `ecca671`.
- SMS em produção primeiro nas 3 parceiras e depois no restante (#arquitetura, 2020-03-16).

**Needs Input — escolha do provedor:** a única justificativa registrada para o Twilio é "API simples e tem número brasileiro". Não há registro de comparação com outros provedores de SMS nem de análise de custo antes da escolha (o custo por SMS só aparece depois, numa planilha que não está nas fontes).

## Consequências

### Positivas

- O job deixou de conhecer o provedor. Em 2023 o WhatsApp entrou como mais uma implementação "e quase não mexemos no job" (Marcos); "a interface de 2020 se pagou" (Juliana) (#geral, 2023-09-12).
- Facilitou um canal de log para desenvolvimento (`8e6ba6a`) e testes por canal (`4c4d6a8`).

### Negativas

- Custo por mensagem, que mais tarde pesou contra o SMS: "é caro por mensagem" (Rafael, #geral, 2023-09-12).
- Dependência de um provedor externo com instabilidade: em 2024 timeouts do Twilio deixaram jobs presos e SMS repetidos (#arquitetura, 2024-03-12).
- Normalização de telefone passou a ser necessária (`13eb367`, `app/Lembretes/Telefone.php`).

## Emendas posteriores

A ADR-015 (2023-09-12) manteve a interface e o SMS, mas mudou a política de canal: WhatsApp principal e SMS como fallback, numa cadeia configurada em `config/lembretes.php`. O e-mail saiu da cadeia, e a classe `EmailCanal` foi apagada em `5b4aca3`.

## Evidências

- **Commits:** `850b301` (interface de canal para os lembretes), `8aad430` (canal de SMS Twilio), `ecca671` (config dos lembretes no env, padrão `sms`), `4c4d6a8` (testes dos canais), `8e6ba6a` (canal log em dev), `13eb367` (telefone sem DDD).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`), `config/lembretes.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16); `contexto/slack/geral.md` (2023-09-12).
