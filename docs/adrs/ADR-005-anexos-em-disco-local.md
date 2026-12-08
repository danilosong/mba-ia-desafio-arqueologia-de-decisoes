# ADR-005: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Needs Input (o commit é da Juliana Prado; não há registro de discussão)
- **Relações:**
  - superseded by [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

A recepção precisava anexar exames e documentos aos agendamentos. Em 2019 a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`, seção "Infraestrutura").

## Opções consideradas

- **Disco local do servidor** (escolhida).
- **Needs Input:** nenhuma fonte registra alternativas avaliadas (por exemplo, armazenamento de objetos) nem discussão sobre o tema em 2019.

## Decisão

Guardar os arquivos no disco local, em `storage/app/anexos` (disco `anexos` em `config/filesystems.php`), separados por agendamento. O download passa pelo Laravel (`GET /anexos/{id}`), que confere o login antes de entregar o arquivo (`docs/ARQUITETURA.md`, seção "Anexos"). Implementado em `33e9bfb` (2019-06-07, "upload de anexos no agendamento").

**Needs Input — motivo:** as fontes descrevem como funcionava, mas não dizem por que o disco local foi escolhido. O que falta saber: se foi uma escolha deliberada pela simplicidade do MVP numa VPS única ou apenas o padrão do framework, e se o crescimento para mais de um servidor foi considerado.

## Consequências

### Positivas

- O download passava pelo Laravel, "que confere o login antes de entregar o arquivo" (`docs/ARQUITETURA.md`). **Needs Input:** outras vantagens consideradas na época não estão registradas.

### Negativas

- O estado ficava preso a uma instância. Em 2021-08-10, com a segunda instância atrás do balanceador, o upload caía numa instância e o download na outra, e o anexo "sumia" (404) para a Clínica Movimento (`contexto/slack/arquitetura.md`, 2021-08-10). A segunda instância teve de ser retirada até a mudança.
- Ocupação do disco do servidor (em 2020-05-06 o disco da VPS chegou a 85%, embora a mensagem atribua o volume a dumps de backup, não aos anexos).

## Substituição

Substituída pela [ADR-012](ADR-012-anexos-no-s3-com-url-temporaria.md): anexos no S3 com URL temporária (`1eec607`), cópia dos ~41 mil arquivos existentes com `anexos:migrar-para-s3` (`220dd2e`) e remoção dos arquivos locais em 2021-08-19.

## Evidências

- Commits: `33e9bfb` (upload de anexos no agendamento), `1eec607` (substituição).
- Arquivos: `app/Http/Controllers/AnexoController.php`, `app/Models/Anexo.php`, `config/filesystems.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`.
- Rastros: `docs/ARQUITETURA.md` (seções "Anexos" e "Infraestrutura"); `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
