# HLD: Horalis, estado atual

> Retrato da Horalis no HEAD da `main` (último commit de código: `989d7cc`, 2025-11-18). Tudo o que está aqui foi conferido no código, na configuração e no `docker-compose.yml`. A infraestrutura de **produção** não está versionada no repositório; o que se sabe dela vem do postmortem de 2022 e do Slack, e está sinalizado como tal.
>
> O `docs/ARQUITETURA.md` é de 2019 e está **desatualizado** (schema por clínica, lembrete por e-mail síncrono, anexos em disco, sessão em arquivo, VPS). Não use aquele documento como retrato do sistema de hoje; o histórico das mudanças está nas [ADRs](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. O sistema precisa:

- oferecer à equipe da clínica (admin, recepção, profissional) um painel web para agenda, pacientes, agendamentos, anexos, profissionais e lista de espera;
- oferecer ao app do paciente uma API estável para ver horários livres, marcar, reagendar, listar e cancelar agendamentos, sem quebrar versões antigas do app instaladas nos celulares;
- enviar lembretes de consulta automaticamente, com até 24 horas de antecedência, pelo canal que o paciente lê (WhatsApp, com SMS de fallback);
- manter os dados de cada clínica isolados das demais num banco compartilhado e proteger dados sensíveis de saúde (LGPD);
- permitir deploys com migration única, independentemente do número de clínicas (em 2025-02 eram 900 clínicas ativas, `contexto/slack/geral.md`).

## 2. Arquitetura geral

Um **monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) que atende, no mesmo código, o painel em Blade e a API REST `/api/v1` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). O mesmo código roda em três papéis de processo: web (PHP-FPM atrás do nginx), **worker** de fila e **scheduler**.

```
Equipe da clínica (navegador) ──HTTPS──┐
App do paciente (mobile)   ──HTTPS/JSON┤
                                        ▼
                         [balanceador]* → nginx → PHP-FPM (Laravel: painel + /api/v1)
                                                     │        │          │
                                         PostgreSQL ◄┘  Redis ◄┘   S3 ◄──┘ (anexos)
                                                         ▲ fila "notificacoes", sessões, cache
              scheduler (schedule:work) ── lembretes:enfileirar ─┘
              worker (queue:work redis) ── EnviarLembreteAgendamento ──► WhatsApp Cloud API (Meta)
                                                                     └─► Twilio (SMS, fallback)
              Todos os processos ──► Sentry (erros)
```

\* Em produção, segundo o postmortem de 2022 e o Slack de 2021: AWS, com instâncias da aplicação atrás de um balanceador, RDS PostgreSQL, ElastiCache Redis e S3 ([ADR-011](adrs/ADR-011-migracao-da-vps-para-aws.md)). O número atual de instâncias não está registrado nas fontes (o último registro, de 2022, é de duas).

Escolhas vigentes e suas ADRs:

| Escolha | ADR |
|---------|-----|
| Monólito Laravel, painel em Blade | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md) |
| PostgreSQL | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md) |
| Fila Redis com worker dedicado | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) |
| Interface `CanalLembrete` | [ADR-007](adrs/ADR-007-interface-canal-lembrete.md) |
| SMS via Twilio (hoje como fallback) | [ADR-008](adrs/ADR-008-lembretes-por-sms-com-twilio.md), emendada pela [ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) |
| API REST `/api/v1` | [ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md) |
| Sanctum para a API | [ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md) |
| AWS com serviços gerenciados | [ADR-011](adrs/ADR-011-migracao-da-vps-para-aws.md) |
| Anexos no S3 com URL temporária | [ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md) |
| Sessões e cache no Redis | [ADR-013](adrs/ADR-013-sessoes-e-cache-no-redis.md) |
| Criptografia de CPF e notas clínicas, `cpf_hash` | [ADR-014](adrs/ADR-014-criptografia-de-campos-sensiveis.md) |
| Schema único com `tenant_id` | [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md) |
| WhatsApp principal com fallback SMS | [ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) |

## 3. Componentes

### 3.1 Containers (processos e serviços)

Conferidos no `docker-compose.yml` do HEAD (desenvolvimento) e, para produção, nos rastros:

| Container | Desenvolvimento (HEAD) | Produção (rastros) | Papel |
|-----------|------------------------|--------------------|-------|
| `nginx` | `nginx:1.27.5-alpine`, porta 8080, gzip | atrás de um balanceador | Serve `public/` e encaminha PHP via FastCGI para `app:9000`. |
| `app` | imagem `docker/Dockerfile` (`php:8.2.34-fpm`), roda migrations e seed na subida (`docker/entrypoint.sh`) | instâncias da aplicação | Painel Blade, API `/api/v1`, `/health`. |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | contêiner de worker | Processa `EnviarLembreteAgendamento`. |
| `scheduler` | `php artisan schedule:work` | contêiner próprio desde `d93c79b` | Dispara `lembretes:enfileirar` a cada 10 minutos. |
| `postgres` | `postgres:16.15-alpine`, bancos `horalis` e `horalis_test` | RDS PostgreSQL | Banco único, schema `public`. |
| `redis` | `redis:7.2.16-alpine` | ElastiCache | Fila, sessões, cache e travas. |
| `s3` | `adobe/s3mock:4.7.0`, bucket `horalis-anexos` | Amazon S3 | Arquivos anexos. |

Não existem mais: Mailhog/SMTP (`9ca4b39`, `MAIL_MAILER=log`), Meilisearch (revertido em `307e564`), cron e scripts da VPS (`cad4e26`).

### 3.2 Componentes do container da aplicação

| Componente | Onde | Responsabilidade |
|------------|------|------------------|
| Rotas web e controllers do painel | `routes/web.php`, `app/Http/Controllers/*Controller.php`, `resources/views/` | Login por sessão, agenda do dia, novo agendamento e mudança de status, pacientes (lista, ficha, busca por CPF), anexos, profissionais, lista de espera. |
| Rotas e controllers da API v1 | `routes/api.php`, `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Token do paciente, horários livres, agendamentos do paciente (listar, criar/reagendar, cancelar). |
| Autenticação | guarda de sessão do Laravel (painel); `laravel/sanctum` (API); `app/Http/Controllers/Auth/LoginController.php`, `Api/V1/AuthController.php` | Sessão no Redis para a equipe; token opaco para o paciente, com nome de dispositivo opcional. |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php` (alias `tenant`), `app/Tenancy/TenantContext.php`, `TenantScope.php`, `BelongsToTenant.php` | Identifica a clínica pelo `tenant_id` do usuário ou do paciente dono do token, guarda no `TenantContext` e filtra/preenche `tenant_id` em todos os models da clínica. |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres por faixa de disponibilidade, conflitos, bloqueios e feriados (`config/feriados.php`). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `AnexoController` | Grava no disco `s3` em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` e gera URL temporária de 10 minutos. |
| Criptografia | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; `app/Criptografia/HashCpf.php` | Cifra campos sensíveis; HMAC-SHA256 do CPF para busca. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` (`CanalLembrete`, `CanalComFallback`, `FabricaDeCanais`, `Canais/WhatsAppCloud`, `Canais/SmsTwilio`, `Canais/LogCanal`, `Telefone`) | Seleciona agendamentos das próximas 24 h no fuso de cada clínica, enfileira um job por lembrete e envia pela cadeia WhatsApp → SMS. |
| Eventos de domínio | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `AvisarListaEspera.php` | Toda mudança de status gera log estruturado; cancelamento marca como avisadas as entradas da lista de espera do mesmo dia. |
| Comandos de operação | `relatorios:faltas`, `pacientes:criptografar` | Relatório de faltas por clínica/mês (manual); conversão de dados legados para o formato cifrado. |
| Tratamento de erros | `app/Exceptions/Handler.php` (integração `sentry/sentry-laravel` 4) | Envia exceções ao Sentry. |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. O navegador chama `https://…/agenda`; o balanceador/nginx entrega ao PHP-FPM.
2. Middleware global (`TrustProxies` com `'*'`, CORS, tamanho do post), grupo `web` (cookies cifrados, sessão no Redis, CSRF).
3. `auth` confere a sessão; `tenant` (`IdentificarTenant`) carrega o `Tenant` do usuário e define o `TenantContext`.
4. O controller usa models com `BelongsToTenant`: toda consulta recebe `where tenant_id = ?`, e todo registro criado recebe o `tenant_id`.
5. A view Blade é renderizada no servidor. Mudança de status chama `Agendamento::alterarStatus()`, que dispara `AgendamentoStatusAlterado` (log e lista de espera).
6. Download de anexo: `GET /anexos/{id}` encontra o anexo dentro do escopo da clínica e redireciona para uma URL pré-assinada do S3 válida por 10 minutos.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e nome opcional do dispositivo: o controller define o tenant pelo slug, confere a senha do paciente e emite um novo token Sanctum (`Bearer`).
2. Demais rotas: `auth:sanctum` resolve o paciente pelo token; `tenant` define o `TenantContext` pelo `tenant_id` do paciente; limite de 60 requisições/minuto por usuário ou IP.
3. `POST /api/v1/agendamentos`: abre transação, trava o profissional (`lockForUpdate`), verifica conflito (409) e se o horário está entre os livres no fuso da clínica (422); cria o agendamento e, se vier `reagendar_de`, cancela o anterior.

### 4.3 Lembretes (assíncrono)

1. O `scheduler` executa `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. Para cada clínica, calcula "agora" no fuso da clínica (`Tenant::agora()`), busca agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24 h e, para cada um, tenta `Cache::add("lembretes:enfileirado:{id}")` (trava de 1 hora) antes de despachar o job na fila `notificacoes`.
3. O `worker` executa `EnviarLembreteAgendamento` (timeout 30 s, 3 tentativas, backoff 30/120/300 s): recarrega o agendamento, ignora se não estiver ativo ou já lembrado, monta a mensagem (com link de teleconsulta, se houver) e chama o `CanalLembrete`.
4. `CanalComFallback` tenta o WhatsApp (só se `aceita_whatsapp` e telefone) e, se não aceitar ou falhar, o SMS. Sucesso grava `lembrete_enviado_em`; falha em todos lança `FalhaNoEnvioDoLembrete` e o job é retentado.

## 5. Modelo de dados

Banco PostgreSQL único, schema `public` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)). Todas as tabelas da clínica têm `tenant_id` (FK para `tenants`, indexada).

| Tabela | Campos principais | Observações |
|--------|-------------------|-------------|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`) | A coluna `schema` foi removida em 2022. |
| `users` | `tenant_id`, `name`, `email` (único), `password`, `papel` (`admin`, `recepcao`, `profissional`) | Equipe da clínica (login do painel). |
| `profissionais` | `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `nome`, `duracao_minutos` | Define o fim do agendamento. |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais. |
| `bloqueios` | `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | |
| `pacientes` | `nome`, `cpf` (**cifrado**), `cpf_hash` (HMAC, indexado), `telefone`, `email`, `data_nascimento`, `senha` (app), `aceita_whatsapp` | Único por (`tenant_id`, `email`). |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (**cifrado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | Índice (`profissional_id`, `inicio`). |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `lista_espera` | `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (paciente), `name` (dispositivo), `token` (hash), `expires_at` | Sanctum. |
| `failed_jobs`, `password_resets` | padrão do Laravel | |

Fora do banco: objetos dos anexos no S3; fila, sessões, cache e travas no Redis.

## 6. Interfaces públicas

### 6.1 API REST `/api/v1` (app do paciente)

| Método e rota | Autenticação | Descrição |
|---------------|--------------|-----------|
| `POST /api/v1/auth/token` | — | Login do paciente (`email`, `senha` e `clinica` obrigatórios, `dispositivo` opcional). Emite um token Bearer. |
| `GET /api/v1/horarios` | Bearer (Sanctum) | Horários livres de um profissional/serviço numa data (rejeita data no passado). |
| `GET /api/v1/agendamentos` | Bearer | Agendamentos do paciente, paginados (20). |
| `POST /api/v1/agendamentos` | Bearer | Marca (ou reagenda, com `reagendar_de`); 409 se o horário foi ocupado, 422 se fora da agenda. |
| `DELETE /api/v1/agendamentos/{id}` | Bearer | Cancela um agendamento do próprio paciente (404 se for de outro). |

Contrato: compatibilidade retroativa dentro da v1; mudança incompatível vira `/api/v2` ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). A documentação do contrato fica num workspace do Postman, fora do repositório.

### 6.2 Painel web

Rotas em `routes/web.php`: `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `/agendamentos`, `/agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`, e `/health` (JSON `{"status":"ok"}`, sem autenticação).

### 6.3 Integrações de saída

| Sistema | Como | Configuração |
|---------|------|--------------|
| WhatsApp Cloud API (Meta) | HTTPS para `graph.facebook.com/{versão}/{phone_number_id}/messages`, mensagem por template | `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE`, `LEMBRETES_WHATSAPP_DRIVER` |
| Twilio (SMS) | HTTPS para `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`, basic auth | `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_FROM`, `LEMBRETES_SMS_DRIVER` |
| Amazon S3 | API S3 (Flysystem v3), URLs pré-assinadas | `AWS_*` |
| Sentry | SDK `sentry-laravel` | `SENTRY_LARAVEL_DSN` |

Com os drivers em `log` (padrão do `.env.example`), os canais registram a mensagem em log em vez de chamar o provedor.

## 7. Escalabilidade

- **Web stateless:** sessões e cache no Redis ([ADR-013](adrs/ADR-013-sessoes-e-cache-no-redis.md)) e anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md)) permitem várias instâncias atrás do balanceador; `TrustProxies` aceita os cabeçalhos do proxy.
- **Trabalho assíncrono:** o envio de lembretes roda no worker, fora da requisição; o `lembretes:enfileirar` só seleciona IDs e despacha jobs ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). Mais vazão exige mais processos de worker.
- **Deploy e migrations:** com o schema único, uma migration roda uma vez para todas as clínicas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)); o tempo não cresce com o número de clínicas, mas cresce com o tamanho das tabelas compartilhadas.
- **Banco:** instância única de PostgreSQL (RDS) compartilhada por todas as clínicas; `tenant_id` indexado em todas as tabelas da clínica.
- **Limites conhecidos:** a busca por nome usa `ilike '%termo%'` (adequada ao volume de 2023, segundo o teste do Meilisearch); o `lembretes:enfileirar` percorre as clínicas em sequência num único processo.

## 8. Segurança

- **Isolamento entre clínicas:** escopo global `TenantScope` por `tenant_id`, definido pelo middleware `tenant`; testes `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` e `IdentificarTenantTest.php` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados pela aplicação (cast `encrypted`, chave `APP_KEY`); busca por CPF via HMAC-SHA256 com `CPF_HASH_KEY`, separada do banco; `cpf`, `cpf_hash` e `senha` ocultos na serialização ([ADR-014](adrs/ADR-014-criptografia-de-campos-sensiveis.md)).
- **Autenticação:** a equipe usa sessão com cookie cifrado e proteção CSRF. Cada login do paciente emite um token Sanctum opaco, revogável apagando seu registro. O nome opcional do dispositivo pode se repetir em vários tokens ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). As senhas são armazenadas com hash (`'hashed'`).
- **Anexos:** bucket sem acesso público, com criptografia e role restrita a put/get (Slack, 2021-08-10); download só por URL assinada de 10 minutos; upload limitado a 10 MB e a `pdf,jpg,jpeg,png,txt` ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-temporaria.md)).
- **API:** limite de 60 requisições/minuto; o paciente só acessa os próprios agendamentos (`$request->user()->agendamentos()`).
- **Fornecedores com dados de paciente:** Meta (WhatsApp) e Twilio recebem nome, telefone e dados da consulta na mensagem; o WhatsApp só é usado com opt-in (`aceita_whatsapp`) ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` ^4.1) integrado ao `app/Exceptions/Handler.php`; `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example` (sem tracing de performance). No incidente de 2022 o Sentry detectou o problema em dois minutos; um alerta por volume de erro foi ação do postmortem.
- **Logs:** canal `stderr` (`LOG_CHANNEL=stderr`), coletado pelo ambiente de contêiner. Logs estruturados de negócio: mudança de status de agendamento (com usuário, de/para), aviso à lista de espera, falha de canal de lembrete (`Log::warning`) e mensagens dos canais em modo `log`.
- **Saúde:** a aplicação expõe `GET /health`. O Compose define healthchecks próprios para `app`, `postgres` e `redis`. **Needs Input:** a configuração do balanceador de produção não está versionada, e os rastros não informam qual verificação de saúde ele usa.
- **Filas:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reenviados com `queue:retry`.
- **Ausências:** não há métricas de aplicação nem dashboards versionados; o tempo da fila e a taxa de entrega por canal não são medidos no código.

## 10. Riscos

Riscos e problemas observados no HEAD (não são decisões; servem de pauta para o time):

1. **Escopo de tenant inativo fora de requisição.** O `TenantScope` só filtra quando há tenant no `TenantContext`. Em comandos e jobs não há contexto: o `lembretes:enfileirar` filtra `tenant_id` explicitamente, mas qualquer consulta nova em comando/job sem esse cuidado enxerga todas as clínicas. A ata de 2022-05-20 previa que "os jobs carregam o `tenant_id` no payload", mas o `EnviarLembreteAgendamento` carrega só o `agendamentoId`.
2. **Vazamentos por consultas fora do escopo.** `DB::table`, SQL cru e `withoutGlobalScopes` ignoram o escopo (hoje usados em `CriptografarDadosPacientes`); a mitigação é revisão de código e os testes de isolamento.
3. **Papéis sem autorização.** `users.papel` existe (admin, recepção, profissional), mas não há policy, gate ou middleware que o use; no código, ele só é exibido no layout. Qualquer usuário da clínica acessa todas as telas da clínica.
4. **Tokens do app sem expiração** (`'expiration' => null` em `config/sanctum.php`): um token vazado vale até ser revogado.
5. **Chaves críticas.** Perder ou trocar `APP_KEY` ou `CPF_HASH_KEY` sem reprocessar os dados torna CPF/notas ilegíveis ou a busca por CPF inútil. O `.env.example` traz valores fixos de desenvolvimento para as duas.
6. **Redis como ponto único** de fila, sessão, cache e travas de deduplicação; o banco também é instância única.
7. **Feriados móveis desatualizados.** `config/feriados.php` lista feriados móveis só até 2020; Carnaval, Sexta-feira Santa e Corpus Christi de 2021 em diante não bloqueiam a agenda automaticamente.
8. **Dependência de provedores de mensagem:** template e versão da Graph API (`v18.0`) fixados em configuração; instabilidade do Twilio já gerou SMS repetidos em 2024.
9. **Infraestrutura e contrato fora do repositório:** produção, pipeline de deploy e contrato da API (Postman) não estão versionados; o `docs/ARQUITETURA.md` desatualizado pode induzir pessoas e agentes de IA a erro.
10. **Ordem do deploy desconhecida.** A última pipeline registrada (postmortem de 2022) trocava o código antes de migrar; a pipeline atual não está versionada (Needs Input). Com o schema único, migrations pesadas em tabelas compartilhadas afetam todas as clínicas ao mesmo tempo.
11. **Relatório de faltas manual:** `relatorios:faltas` não está agendado no `Kernel`.
