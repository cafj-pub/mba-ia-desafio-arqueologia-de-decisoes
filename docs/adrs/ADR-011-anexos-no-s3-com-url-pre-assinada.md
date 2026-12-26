# ADR-011: Anexos no Amazon S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md)
  - depends on [ADR-010](ADR-010-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Em 2021-08-09 subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento reclamou que "o anexo sumiu": o exame enviado de manhã dava 404, uma vez sim e outra não. Os anexos ficavam no disco local (ADR-005), e "upload caiu numa instância e o download na outra" (Juliana). A segunda instância foi retirada até a solução.

## Direcionadores da decisão

- Rodar com mais de uma instância da aplicação.
- O arquivo de paciente nunca pode ficar público.

## Opções consideradas

1. **Voltar a uma única instância**, adotado só como medida temporária ("tira a segunda instância por enquanto").
2. **Amazon S3 com URL pré-assinada de curta duração.**
3. **Needs Input:** as fontes não registram outras alternativas, como disco compartilhado entre instâncias ou afinidade de sessão no balanceador.

## Decisão

Escolhida a opção 2: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael).

- Bucket com bloqueio de acesso público e criptografia; role da aplicação só com put/get no bucket (Thiago).
- Disco `s3` no Laravel e serviço S3 local no compose de dev (`72295a3`). Em 2021 o emulador era o MinIO; desde `23ac85a` o compose usa `adobe/s3mock`.
- Comando `anexos:migrar-para-s3` para copiar os arquivos existentes e atualizar o caminho no banco (`220dd2e`). Uns 41 mil arquivos copiados até 2021-08-18 e o disco local apagado em 2021-08-19.
- No HEAD, `ArmazenamentoAnexos` grava em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}`, e a URL vale 10 minutos (`VALIDADE_MINUTOS = 10`).

## Consequências

### Positivas

- A aplicação deixou de guardar arquivo localmente. As duas instâncias voltaram ao balanceador em 2021-08-18, e o teste alternando instância passou.
- O download sai direto do S3; o Laravel só confere o login e redireciona para a URL temporária.

### Negativas

- A URL pré-assinada, enquanto válida, dá acesso ao arquivo para quem a tiver, sem nova checagem de login.
- Dependência de serviço externo (S3) e de um emulador no desenvolvimento.
- Ajustes de `Content-Type` foram necessários depois (`6ac7756`).

## Evidências

- **Commits:** `72295a3` (disco s3 e serviço s3 local no compose), `1eec607` (anexos no s3 com url temporária), `220dd2e` (comando para migrar anexos locais), `6ac7756` (content-type), `d7a7363` (remove o comando já executado), `23ac85a` (bucket criado na subida do s3 local).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`), `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
