# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes, que até então não acessavam o sistema (o login era só da equipe da clínica, por sessão; `docs/ARQUITETURA.md`, seção "Autenticação"). Um requisito apareceu na discussão: poder derrubar o acesso quando "paciente perde o celular, clínica bloqueia o paciente" (Juliana, `contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. **JWT com `tymon/jwt-auth`**, proposta da Beatriz, que usava no emprego anterior; revogação por blacklist no cache ou token curto com refresh.
2. **Laravel Sanctum**: token opaco guardado no banco; revogar é apagar a linha.

## Decisão

Opção 2: "Sanctum com um token por dispositivo" (Rafael, 2021-02-17).

Motivos registrados:

- Juliana: "jwt stateless é chato de revogar";
- Rafael: com blacklist ou refresh, "a gente reinventa sessão em cima de jwt. o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha";
- Beatriz: "é oficial do laravel, menos uma dependência de terceiro".

Implementação: `4381c6b` (instala o Sanctum e a tabela `personal_access_tokens`), `e75f608` (login do paciente por token, `POST /api/v1/auth/token`, e coluna `senha` em `pacientes`); a senha do app na ficha do paciente veio em `7e10085`.

No modelo de 2021, a tabela de tokens ficava no schema da clínica e o app enviava o slug da clínica no login e no header `X-Clinica` (Rafael, 2021-02-18). Com a unificação dos schemas ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)), a clínica passou a ser identificada pelo dono do token (`9356b12`, 2022-07-12); o login continua recebendo o slug da clínica (`app/Http/Controllers/Api/V1/AuthController.php`).

## Consequências

### Positivas

- Revogação simples: apagar o registro do token.
- Cada token pode ser revogado individualmente sem invalidar os demais.
- Sem dependência de terceiro além do próprio ecossistema Laravel.

### Negativas

- Revogar exige que o token esteja guardado no banco ("token opaco guardado no banco", Rafael): a tabela `personal_access_tokens` passa a fazer parte do modelo de dados e, em 2021, criou a dúvida sobre em qual schema ela ficaria (Beatriz, 2021-02-18).
- No HEAD, `AuthController::store` usa o campo opcional `dispositivo` como nome do token e emite um novo a cada login bem-sucedido. O login não revoga tokens anteriores com o mesmo nome, e a tabela não exige unicidade por paciente e nome. Assim, um paciente pode ter vários tokens com o mesmo nome de dispositivo.
- No HEAD, `config/sanctum.php` tem `'expiration' => null`, ou seja, tokens não expiram por tempo; a revogação depende de ação explícita. **Needs Input:** as fontes não dizem se a ausência de expiração foi intencional.

## Evidências

- Commits: `4381c6b`, `e75f608`, `9356b12`.
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `tests/Feature/Api/AuthTokenTest.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
