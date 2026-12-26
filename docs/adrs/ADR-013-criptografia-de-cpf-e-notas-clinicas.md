# ADR-013: Criptografia em nível de campo para CPF e notas clínicas, com hash com chave para a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), Helena Duarte (CEO), por orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:**
  - relates to [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (a ADR-014 depende desta e só começaria depois dela em produção)

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe passou a avaliar unificar os dados das clínicas numa base só, deixando o schema por clínica (ADR-003). Consultada, a DPO respondeu por escrito em 2022-05-03: a unificação não é proibida pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação". Com todos os dados juntos, uma consulta mal escrita ou alguém com acesso ao banco veria dados sensíveis em texto claro.

A recepção busca paciente por CPF o tempo todo, e um CPF criptografado não pode ser pesquisado diretamente.

## Direcionadores da decisão

- Proteger dado de saúde (notas clínicas) e CPF contra leitura direta no banco e consultas que vazem entre clínicas.
- Manter a busca por CPF funcionando.
- Chaves fora do banco.
- Ordem: criptografar **antes** de unificar, nunca "criptografar depois".

## Opções consideradas

1. **Confiar só na criptografia em repouso do banco gerenciado** (já ativa no RDS).
2. **Criptografia de campo pela aplicação** para `cpf` e `notas_clinicas`, com um **hash com chave (HMAC)** do CPF para a busca.
3. **Unificar primeiro e criptografar depois** (ou as duas coisas juntas).

## Decisão

Escolhida a opção 2. Rafael respondeu à DPO em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

- `cpf` (em `Paciente`) e `notas_clinicas` (em `Agendamento`) com o cast `encrypted` do Laravel (`1be1d22`).
- Coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`, `config('app.cpf_hash_key')`), usada na busca e na checagem de duplicidade (`98ff77d`, `app/Criptografia/HashCpf.php`).
- Comando `pacientes:criptografar` para converter os dados existentes em todos os schemas (`1896d92`).

Descartes, nas palavras da DPO:

- Opção 1: "protege contra outro tipo de risco (alguém levar o disco ou um backup). Não protege contra acesso pela aplicação nem contra consultas".
- Opção 3: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado nos dois campos.
- Busca exata por CPF preservada via `cpf_hash`.
- Virou pré-condição formal da unificação (ata de 2022-05-20, "Condição para a migração"). Casts e `cpf_hash` em produção desde 2022-05-17.

### Negativas

- Não é possível buscar por parte do CPF nem ordenar por ele; só busca exata pelo hash.
- Duas chaves para guardar e rotacionar: a do cast `encrypted` (a chave da aplicação) e a do `cpf_hash`. Perder a chave significa perder os dados.
- O comando de conversão usa `DB::table` cru, fora do escopo global, o mesmo tipo de consulta que a ata de 2022-05-20 marcou como risco (`app/Console/Commands/CriptografarDadosPacientes.php`).
- Outros dados pessoais (nome, telefone, e-mail, data de nascimento) seguem em texto claro. A DPO pediu criptografia explicitamente só para CPF e notas clínicas.

## Evidências

- **Commits:** `1be1d22` (criptografia de cpf e notas clínicas), `98ff77d` (busca de paciente por cpf com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes de criptografia e busca por cpf).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação de 2022-05-03 e aceite de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração").
