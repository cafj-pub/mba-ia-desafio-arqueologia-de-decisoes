# ADR-005: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Needs Input (o commit é da Juliana Prado; a documentação é do Rafael Lima; não há registro de quem decidiu)
- **Relações:**
  - superseded by [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A recepção precisava enviar exames e documentos ligados a um agendamento. Na época, a produção rodava numa única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`, kickoff).

## Opções consideradas

1. **Disco local do servidor** (disco `anexos` no `config/filesystems.php`, driver `local`, raiz dentro de `storage/app`).
2. **Needs Input:** as fontes não registram nenhuma alternativa (armazenamento de objetos, banco etc.).

## Decisão

Guardar os anexos no **disco local do servidor** (disco `anexos`, dentro de `storage/app`), separados por agendamento. O download passa pelo Laravel (`GET /anexos/{id}`), que confere o login antes de entregar o arquivo.

**Needs Input — motivo:** nenhuma fonte explica a escolha. O contexto de VPS única torna a opção natural, mas isso é inferência, não registro. Falta saber se houve uma decisão consciente ou se foi o caminho padrão do framework.

## Consequências

### Positivas

- Nenhuma dependência externa; o controle de acesso fica no próprio Laravel (`docs/ARQUITETURA.md`).

### Negativas

- Prende o arquivo à máquina onde foi enviado. Quando a segunda instância da aplicação subiu atrás do balanceador, em 2021-08-09, uploads feitos numa instância davam 404 na outra ("o anexo sumiu", #arquitetura, 2021-08-10).
- O backup dos arquivos dependia do servidor. O disco da VPS chegou a 85% em 2020 (#arquitetura, 2020-05-06), mas os dumps de banco ocupavam espaço no mesmo disco e o rastro não separa a causa.

## Por que foi substituída

Para rodar com mais de uma instância, os anexos foram para o S3 com URL pré-assinada (ADR-011, decidido em 2021-08-10). Os arquivos locais foram copiados pelo comando `anexos:migrar-para-s3` (`220dd2e`) e apagados em 2021-08-19.

## Evidências

- **Commits:** `33e9bfb` (upload de anexos no agendamento, disco `anexos` local), `1eec607` (troca para S3), `220dd2e` (cópia para o S3).
- **Arquivos:** `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `database/migrations/tenant/2019_06_07_110000_create_anexos_table.php`.
- **Rastros:** `docs/ARQUITETURA.md` ("Anexos"); `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-19).
