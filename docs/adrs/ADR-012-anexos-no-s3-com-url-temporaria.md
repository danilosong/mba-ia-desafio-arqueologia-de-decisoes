# ADR-012: Anexos no S3, com download por URL pré-assinada temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-anexos-em-disco-local.md)
  - depends on [ADR-011](ADR-011-migracao-da-vps-para-aws.md)

## Contexto e problema

Em 2021-08-09, Thiago subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame enviado de manhã dava 404, de forma intermitente. Juliana identificou a causa: os anexos iam para `storage/app/anexos`, disco local; "upload caiu numa instância e o download na outra" (`contexto/slack/arquitetura.md`, 2021-08-10; [ADR-005](ADR-005-anexos-em-disco-local.md)). A segunda instância foi retirada até a correção.

## Opções consideradas

- **Armazenamento de objetos S3**, com download por URL pré-assinada (escolhida).
- **Voltar a uma instância só**, que foi a medida provisória do dia ("tira a segunda instância por enquanto").
- **Needs Input:** as fontes não registram outras alternativas avaliadas para compartilhar arquivos entre instâncias (por exemplo, um sistema de arquivos compartilhado). A conversa vai do diagnóstico direto à decisão.

## Decisão

Rafael, 2021-08-10: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Thiago criou o bucket "com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele".

Implementação:

- `72295a3` (2021-08-10): disco `s3` e um serviço S3 local no compose de desenvolvimento;
- `1eec607` (2021-08-11): `app/Anexos/ArmazenamentoAnexos.php` grava no S3 e gera `temporaryUrl` (no HEAD, validade de 10 minutos, `VALIDADE_MINUTOS = 10`);
- `220dd2e` (2021-08-12): comando `anexos:migrar-para-s3`, que copiou cerca de 41 mil arquivos (2021-08-18); os arquivos locais foram apagados em 2021-08-19 após conferência das contagens. O comando foi removido depois de executado (`d7a7363`).

## Consequências

### Positivas

- A aplicação deixa de guardar anexos no disco da instância; as duas instâncias voltaram ao balanceador em 2021-08-18 e o upload/download foi testado "alternando instância" (Marcos).
- O arquivo nunca fica público: o acesso é por URL assinada de curta duração, gerada depois da autenticação e do escopo da clínica (`app/Http/Controllers/AnexoController.php`).
- No HEAD, o caminho do objeto inclui a clínica: `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`.

### Negativas

- A URL expira "em poucos minutos" por decisão (Rafael); enquanto vale (10 minutos no HEAD), o download não passa mais pelo login do Laravel, ao contrário do que o `docs/ARQUITETURA.md` descrevia para o disco local.
- Dependência de um serviço externo e de credenciais/role de acesso; o desenvolvimento local precisa de um emulador de S3 (MinIO em 2021, `adobe/s3mock` desde `23ac85a`, 2025-07-08).
- Ajustes posteriores foram necessários, como o `Content-Type` dos objetos (`6ac7756`).

## Evidências

- Commits: `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `d7a7363`, `23ac85a`.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php`, `docker-compose.yml`, `tests/Feature/Painel/AnexoTest.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
