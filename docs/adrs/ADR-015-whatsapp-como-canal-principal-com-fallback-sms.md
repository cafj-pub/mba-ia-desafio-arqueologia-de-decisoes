# ADR-015: WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:**
  - amends [ADR-007](ADR-007-canal-de-lembrete-sms-twilio-com-interface.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS (ADR-007), e as clínicas pediam WhatsApp desde então ("eu peço isso desde 2020", Helena). O SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael). Num piloto com 40 clínicas em julho e agosto de 2023, as faltas caíram de 18% para 11%.

## Direcionadores da decisão

- Reduzir faltas.
- Custo por mensagem.
- Não colocar mais um intermediário guardando dado de paciente.
- Aproveitar a interface `CanalLembrete` de 2020.

## Opções consideradas

1. **Continuar só no SMS** (pergunta do Thiago: "por que não ficamos só no SMS, já que funcionava?").
2. **WhatsApp por um BSP** (Business Solution Provider). Dois BSPs foram avaliados.
3. **WhatsApp direto pela Cloud API da Meta**, com SMS de fallback.

## Decisão

Escolhida a opção 3. "A partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback" (Rafael, 2023-09-12).

- O WhatsApp só vai para paciente com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai SMS como antes.
- Implementado como mais uma implementação de `CanalLembrete` (`WhatsAppCloud`), mais uma cadeia `CanalComFallback` montada por `FabricaDeCanais` a partir de `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`).
- Mensagem por template aprovado no gerenciador da Meta, com uma chamada HTTP por lembrete.

Descartes:

- Opção 1: o SMS é o "18% do piloto", caro por mensagem e pouco lido.
- Opção 2: os BSPs "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).

**Needs Input — opt-in:** as fontes registram a regra do `aceita_whatsapp`, mas não o motivo (exigência da política da Meta, LGPD ou decisão de produto). Falta confirmar.

**Needs Input — piloto:** o piloto de julho e agosto de 2023 é citado, mas o canal de WhatsApp só entra na `main` em 2023-09-05 (`174d1ba`). Falta saber como o piloto rodou (branch, ambiente separado ou envio manual).

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto (#geral, 2023-09-12).
- A troca quase não mexeu no job, graças à interface da ADR-007.
- Sem intermediário adicional com acesso a dados de paciente.

### Negativas

- Dois provedores externos (Meta e Twilio) no caminho do lembrete, cada um com credenciais, falhas e custos próprios.
- Dependência de template aprovado pela Meta e da versão da Graph API (`WHATSAPP_API_VERSION`, padrão `v18.0`).
- Um canal pode falhar e o fallback enviar pelo outro, o que exige timeouts coerentes entre job e worker (ajustados em `83763e2`).
- O e-mail saiu de vez da cadeia de canais (`16d93d2`), e a classe `EmailCanal`, sem uso, foi apagada em `5b4aca3`. O sistema não envia mais e-mail aos pacientes.

## Evidências

- **Commits:** `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback), `5b4aca3` (remove canal de e-mail).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- **Rastros:** `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10, pedido original de WhatsApp).
