# Horalis — arqueologia de decisões

Reconstrução das decisões arquiteturais da Horalis (2019–2025) e do retrato da arquitetura atual, a partir do código, do histórico do git e dos rastros incompletos deixados pelo time. Desafio do módulo *Design Docs com IA*. O enunciado original está em [`README.md` no commit `683762f`](https://github.com/cafj-pub/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md).

Regra que guiou tudo: **o que não tem prova não entra**. Quando as fontes não respondem o porquê, a ADR diz **Needs Input** em vez de inventar.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](docs/adrs/README.md): índice das 15 ADRs, linha do tempo, grafo de relações e os 12 candidatos que **não** viraram ADR (regra dos 3 Es).
2. As ADRs em ordem, de [`ADR-001`](docs/adrs/ADR-001-monolito-laravel-com-telas-blade.md) a [`ADR-015`](docs/adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md). As mais ricas em evidência e divergência são a [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (unificação do banco) e a [ADR-013](docs/adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md) (criptografia).
3. [`docs/HLD.md`](docs/HLD.md): o sistema como está no HEAD (objetivo técnico, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos).
4. [`docs/c4/`](docs/c4/): `docs/c4/horalis-c1.puml` (contexto), `docs/c4/horalis-c2.puml` (containers) e `docs/c4/horalis-c3.puml` (componentes da aplicação Laravel).
5. [`docs/adrs/mapeamento-legado.md`](docs/adrs/mapeamento-legado.md): artefato intermediário, a tabela de triagem de candidatos e as lacunas encontradas.

| Parte | Caminho |
|-------|---------|
| ADRs (MADR) | `docs/adrs/ADR-NNN-*.md` |
| Índice, timeline, grafo e descartes | `docs/adrs/README.md` |
| Mapeamento intermediário | `docs/adrs/mapeamento-legado.md` |
| HLD do estado atual | `docs/HLD.md` |
| C4 níveis 1 a 3 (PlantUML + C4-PlantUML) | `docs/c4/horalis-c{1,2,3}.puml` |

Nada fora dessas pastas foi alterado: código, configuração, testes e rastros estão como no base (`683762f`).

## Ferramentas de IA e papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Agente principal. Leu os rastros, percorreu o `git log` e os diffs pelo terminal, conferiu o código do HEAD, propôs a triagem de candidatos e redigiu ADRs, índice, HLD, C4 e este README. |
| **git** (pelo terminal do agente) | Fonte do "o quê e quando": `git log --reverse`, `git show --stat`, `git show <hash> -- <arquivo>`, `git log -S`. Também verifica cada hash e caminho citados. |
| **PlantUML 1.2024.7** (jar oficial das releases) | `-checkonly` dos três níveis assim que cada um ficou pronto, e renderização (layout Smetana) para revisão visual. |

Os plugins de ADR e C4 do marketplace do curso não foram usados. O formato exigido (status em inglês, `Needs Input` literal, data `AAAA-MM-DD`, citação de commits) e a falta de FDD fizeram mais sentido escrever as instruções direto no prompt.

## Como o trabalho foi organizado

1. **Rastros primeiro, nesta ordem:** `contexto/LEIA-ME.md` (o que se perdeu e o aviso de que o material é fonte, não verdade), `docs/ARQUITETURA.md` (o desenho de 2019), as duas atas, o e-mail da DPO, o postmortem e os dois canais do Slack. Daqui saiu uma lista de "porquês" com data.
2. **Histórico completo:** `git log --reverse` dos 163 commits e leitura dos corpos das mensagens (só os três reverts têm corpo). Cada candidato a decisão foi cruzado com os rastros.
3. **Diffs dos commits ambíguos:** `git show --stat` e `git show <hash> -- <arquivo>` nos commits sem rastro (`5b4aca3`, `d93c79b`, `69b2887`, `cad4e26`, `9ca4b39`, `9356b12`, `827b1b7`, `4e96d46`, `72295a3`). Isso mudou conclusões (ver "Erros da IA").
4. **Código do HEAD:** rotas, kernels, middleware de tenant, `app/Tenancy`, `app/Lembretes`, job, comandos, models, migrations, `docker-compose.yml`, `Dockerfile`, nginx e `config/*`. É a base do HLD e do C4.
5. **Triagem pelos 3 Es** em [`docs/adrs/mapeamento-legado.md`](docs/adrs/mapeamento-legado.md): 15 decisões viraram ADR e 12 candidatos foram descartados com justificativa.
6. **Redação das ADRs em ordem cronológica**, com a **verificação mecânica** de cada hash e caminho logo depois (script na seção de prompts).
7. **Índice** (tabela, `timeline` e `flowchart` Mermaid, com uma seta para cada par de relação declarado nos metadados).
8. **HLD**, escrito contra o código e com link para as ADRs vigentes. Riscos observados ficaram só no HLD, nunca nas ADRs.
9. **C4**: C1, depois C2, depois C3, com `-checkonly` a cada nível.
10. **README** (este arquivo).

## Prompts

### 1. Prompt de abertura (usado)

O enunciado inteiro foi colado no Claude Code, aberto na raiz do fork. Os trechos que mais guiaram o agente foram as restrições e os critérios, mantidos sem alteração:

```text
O desafio cabe em uma frase: reconstruir, a partir do código, do histórico do git e de
rastros incompletos, as decisões arquiteturais da Horalis e o retrato da arquitetura de
hoje, sem inventar nada.
[...]
Motivos, alternativas e consequências vêm das fontes. O que as fontes não respondem fica
marcado como Needs Input, dizendo o que falta saber.
Quando as fontes divergem sobre o motivo de uma decisão, a ADR registra a divergência e diz
qual fonte adotou e por quê.
[...]
Toda vez que ela afirmar o porquê de uma decisão, pergunte de onde saiu. Se a resposta for
um palpite, você acabou de achar um Needs Input.
```

### 2. Instrução de triagem por candidato (aplicada a cada decisão)

Para cada candidato, antes de escrever a ADR, o agente teve de responder estas perguntas com citação de fonte:

```text
Para o candidato <X>:
1. Qual o primeiro registro dele nas fontes (discussão ou commit, o que vier antes)?
   E qual o último commit que o implementa? A data da ADR precisa cair nesse intervalo
   e coincidir com um commit ou rastro citado.
2. O porquê vem de qual arquivo de contexto/, docs/ARQUITETURA.md ou postmortem?
   Cite a linha. Se não houver, escreva "Needs Input" e diga exatamente o que falta saber.
3. Quais alternativas aparecem nas fontes? Não liste alternativas que ninguém mencionou.
4. Alguma fonte diz outra coisa sobre o motivo? Se sim, registre as duas e justifique
   qual adotar.
5. Passa nos 3 Es (estrutural, evidente, estável)? Se não, vai para a lista de descartes
   com a evidência.
6. Abra o diff (git show <hash> -- <arquivo>) antes de concluir o que o commit fez.
```

### 3. Verificação mecânica de evidências (rodada depois de cada lote de ADRs)

O mesmo critério do avaliador, aplicado a todo hash e caminho entre crases nas ADRs:

```bash
for f in docs/adrs/*.md; do
  for h in $(grep -oE '`[0-9a-f]{7,40}`' "$f" | tr -d '`' | sort -u); do
    git cat-file -e "$h^{commit}" 2>/dev/null || echo "HASH FAIL $f $h"
  done
  for p in $(grep -oE '`[A-Za-z0-9_./-]+\.(php|md|yml|json|conf|sql|sh|ini)`' "$f" | tr -d '`' | sort -u); do
    [ -e "$p" ] || [ -n "$(git log main --oneline -1 -- "$p")" ] || echo "PATH FAIL $f $p"
  done
done
java -jar plantuml.jar -checkonly "docs/c4/*.puml"; echo "exit=$?"
```

## Erros da IA que foram pegos

1. **Hash inventado numa ADR.** No primeiro rascunho da ADR-003, a lista da evolução do `tenants:migrate` trazia um hash de 7 caracteres começando por "827c" que **não existe** no repositório. O hash real do commit "tenants:migrate segue se um schema falhar" é `827eee1`. *Evidência:* `git cat-file -e` falhou e o `git log --oneline` não tinha esse prefixo. *Correção:* trocado pelo hash real antes de qualquer commit. A verificação mecânica passou a rodar depois de cada lote.

2. **"Remoção do canal de e-mail" tratada como decisão sem porquê.** Na leitura do `git log`, `5b4aca3 chore: remove canal de e-mail dos lembretes` (2023-12-05) parecia uma decisão de produto sem rastro, candidata a ADR com Needs Input. *Evidência:* `git show ecca671 -- config/lembretes.php` mostra que o padrão do canal já tinha virado `sms` em 2020-03-16, e `git show 16d93d2` mostra o `EmailCanal` saindo da cadeia de canais em 2023-09-12. O `5b4aca3` só apaga um arquivo sem uso. *Correção:* virou candidato descartado (código morto), registrado como consequência nas ADR-007 e ADR-015.

3. **Plano da ata tomado como implementado.** Na síntese inicial das fontes, o agente resumiu o desenho da tenancy a partir da ata de 2022-05-20, incluindo "os jobs carregam o `tenant_id` no payload", como se fosse o que estava no código. *Evidência:* `git show 827b1b7 -- app/Jobs/EnviarLembreteAgendamento.php` mostra o `tenantId` sendo **removido** do job, e o HEAD só carrega `agendamentoId`. *Correção:* a ADR-014 registra a diferença entre plano e código (com Needs Input sobre o motivo), e o HLD lista o risco (R2).

4. **Detalhe sem fonte no C4.** O primeiro C2 descrevia o app como "App mobile (iOS/Android)". *Evidência:* as fontes falam só em "lojas" e na revisão da Apple (#arquitetura, 2021-03-24); `docs/ARQUITETURA.md` cita React Native como plano de 2019, não como fato. *Correção:* trocado por "App mobile (distribuído pelas lojas de aplicativos)".

5. **MinIO × s3mock.** A ADR-011 dizia que o MinIO só aparecia "na conversa de 2021", como se nunca tivesse sido usado. *Evidência:* `git show 72295a3:docker-compose.yml` tem `minio/minio`, e a troca para `adobe/s3mock` veio em `23ac85a`. *Correção:* texto ajustado.

6. **AWS como sistema externo no C1.** O primeiro C1 tinha "AWS (RDS, ElastiCache, S3)" como sistema externo, o que contradiz o C2, onde banco, Redis e bucket são containers da própria Horalis. *Correção:* removido do C1. As peças gerenciadas aparecem como containers no C2, com a tecnologia de produção indicada.

7. **Componente omitido no C3.** O componente "Canais de lembrete" do C3 listava só `WhatsAppCloud` e `SmsTwilio`. *Evidência:* na leitura cruzada dos três níveis contra o HLD, `config/lembretes.php` mostra `'driver' => env(..., 'log')` nos dois canais, e `app/Lembretes/FabricaDeCanais.php` devolve `LogCanal` quando o driver é `log`. O HLD já citava o `LogCanal` (observabilidade e risco R14), mas o diagrama não. *Correção:* `LogCanal` incluído no componente, e `-checkonly` rodado de novo (código 0).

8. **Caminho que não está no git.** A ADR-005 citava `storage/app` seguido de `/anexos` como caminho. A pasta existe em runtime (raiz do disco `anexos` em `git show 33e9bfb:config/filesystems.php`), mas nunca foi versionada, então um checador de caminhos não a encontra. *Correção:* a ADR passou a citar o disco `anexos` no `config/filesystems.php`, que existe no histórico.

## Divergências e lacunas mais importantes

- **Motivo da unificação do banco (ADR-014):** a ata de 2022-05-20 diz "deploy" e afirma que economia "não foi motivo"; o #geral de 2023-10-17 diz "economizar no RDS". Foi adotada a ata, por ser contemporânea, escrita pelos decisores e por descartar explicitamente a outra leitura.
- **Needs Input** onde as fontes calam: por que PostgreSQL (ADR-002), por que disco local (ADR-005), por que e como se decidiu ir para a AWS (ADR-010), por que GraphQL saiu do plano (ADR-008), por que opt-in de WhatsApp e como rodou o piloto (ADR-015), entre outros.
- **`docs/ARQUITETURA.md` está desatualizado** e foi mantido como está (restrição do desafio). O HLD avisa para não usá-lo como estado atual.

## Rodando a aplicação (opcional)

```
cp .env.example .env
docker compose up -d --build
```

Painel em http://localhost:8080 (usuário de seed `recepcao@bem-estar.test`).
