<div align="center">

# 🏛️ Arqueologia de Decisões — Horalis

**Reconstrução, com IA, das decisões arquiteturais de um legado SaaS (2019–2025) e do retrato da sua arquitetura atual.**

![ADRs](https://img.shields.io/badge/ADRs-16-blue)
![Formato](https://img.shields.io/badge/formato-MADR-informational)
![C4](https://img.shields.io/badge/C4-níveis%201%20a%203-success)
![PlantUML](https://img.shields.io/badge/PlantUML-checkonly%20OK-brightgreen)
![Stack](https://img.shields.io/badge/Laravel%2010%20·%20PHP%208.2-FF2D20?logo=laravel&logoColor=white)
![Banco](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)

[ADRs](docs/adrs/README.md) · [HLD](docs/HLD.md) · [Diagramas C4](docs/c4/) · [Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes)

</div>

---

> [!IMPORTANT]
> **Regra que guiou o trabalho: o que não tem prova não entra.** Toda afirmação de motivo, alternativa ou consequência nas ADRs vem de uma fonte citada (commit, arquivo ou rastro). O que as fontes não respondem está marcado como **Needs Input**.

## 📑 Sumário

- [Visão geral](#-visão-geral)
- [Como navegar a entrega](#-como-navegar-a-entrega)
- [Ferramentas de IA e o papel de cada uma](#-ferramentas-de-ia-e-o-papel-de-cada-uma)
- [Como organizei o trabalho](#-como-organizei-o-trabalho)
- [Prompts que escrevi ou adaptei](#-prompts-que-escrevi-ou-adaptei)
- [Erros da IA que eu peguei](#-erros-da-ia-que-eu-peguei)
- [Decisões de método](#-decisões-de-método)
- [Como verificar](#-como-verificar)

## 🔭 Visão geral

A Horalis é um SaaS de agendamento para clínicas, no ar desde 2019: um monólito Laravel com painel em Blade, API `/api/v1` para o app do paciente e lembretes automáticos. As pessoas que tomaram as grandes decisões saíram da empresa e nada foi registrado como decisão. Este repositório reconstrói esse **porquê** a partir de três fontes, cruzadas entre si:

| Fonte | O que oferece | Limite |
|-------|---------------|--------|
| 💻 Código no HEAD | O que existe hoje | Não diz por quê |
| 🕰️ Histórico do git (163 commits) | O que mudou e quando | Não diz por quê |
| 📂 Rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`) | Motivos e alternativas | Incompletos, de memória, às vezes divergentes |

### Resultado em números

| | |
|---|---|
| **16** ADRs (2019-04-02 → 2023-09-12) | **3** Superseded · **1** emenda · **14** relações no grafo |
| **10** ADRs com Needs Input | **1** divergência entre fontes registrada e justificada |
| **13** candidatos descartados pela regra dos 3 Es | **3** diagramas C4 compilando com `-checkonly` |

## 🧭 Como navegar a entrega

| # | Artefato | O que contém |
|---|----------|--------------|
| 1 | 📚 [`docs/adrs/README.md`](docs/adrs/README.md) | Índice das ADRs, linha do tempo, grafo Mermaid, quadro de Needs Input, divergência entre fontes e candidatos descartados. |
| 2 | 📝 [`docs/adrs/ADR-001` … `ADR-016`](docs/adrs/) | Uma decisão por arquivo, em MADR, em ordem cronológica. |
| 3 | 🏗️ [`docs/HLD.md`](docs/HLD.md) | A Horalis como está no HEAD: as dez seções do HLD, com links para as ADRs vigentes e os riscos encontrados. |
| 4 | 🗺️ [`docs/c4/`](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação). |

> [!TIP]
> **Leitura rápida:** comece pelas duas trilhas que mais moldaram o sistema.
> - **Tenancy:** [ADR-003](docs/adrs/ADR-003-isolamento-de-clinicas-por-schema.md) → [ADR-014](docs/adrs/ADR-014-criptografia-de-campos-sensiveis.md) → [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id.md) (com a divergência registrada)
> - **Lembretes:** [ADR-004](docs/adrs/ADR-004-lembretes-sincronos-por-comando-agendado.md) → [ADR-006](docs/adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) → [ADR-007](docs/adrs/ADR-007-interface-canal-lembrete.md) → [ADR-008](docs/adrs/ADR-008-lembretes-por-sms-com-twilio.md) → [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)

```
.
├── README.md                 ← este arquivo
└── docs/
    ├── adrs/
    │   ├── README.md         ← índice, linha do tempo, grafo, descartes
    │   └── ADR-001 … ADR-016
    ├── HLD.md                ← arquitetura atual (HEAD)
    └── c4/
        ├── horalis-c1.puml   ← contexto
        ├── horalis-c2.puml   ← containers
        └── horalis-c3.puml   ← componentes
```

> [!NOTE]
> Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e deste `README.md` foi alterado, e o histórico do repositório base está intacto: os commits deste trabalho entram por cima de `683762f`.

## 🤖 Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (CLI, modelo Claude Opus 5.5) | Agente principal. Leu os rastros e o código, rodou `git log`/`git show` para ligar cada decisão a commits, montou o mapeamento de candidatos, redigiu ADRs, índice, HLD e C4 e executou os scripts de verificação. |
| **Subagente revisor do Claude Code** (agente `general-purpose`, contexto limpo) | Auditoria independente: recebeu só o repositório e o enunciado e procurou, ADR por ADR, afirmações sem fonte, citações que não batem, hashes atribuídos à mudança errada e Needs Input faltando. |
| **Scripts de shell** (escritos pelo agente, executados localmente) | Verificação mecânica dos critérios: todo hash citado passa em `git cat-file -e`, todo caminho citado existe no HEAD ou no `git log main -- <caminho>`, status e data no formato pedido, relações dos metadados iguais às setas do Mermaid. |
| **PlantUML** (`plantuml.jar` com a stdlib C4) | Compilação dos diagramas com `-checkonly`, o mesmo comando do avaliador. |

Os agentes Codex via Maestri estavam disponíveis, mas não foram necessários: o volume de fontes coube numa única sessão, e manter tudo num só agente evitou retrabalho de contexto entre ferramentas.

## 🗂️ Como organizei o trabalho

1. **Enunciado e critérios primeiro.** Li o enunciado inteiro e transformei cada critério de aceite em algo verificável por comando (hash existe, caminho existe, numeração em ordem de data, relações batem com o diagrama, C4 compila).
2. **Rastros, começando pelo `contexto/LEIA-ME.md`**, como o enunciado pede: o aviso de que o material é incompleto, de memória e "não é verdade absoluta" definiu a postura. Depois, em ordem cronológica: ata do kickoff (2019), `docs/ARQUITETURA.md` (2019), Slack #arquitetura e #geral, postmortem (2022-04), e-mail da DPO (2022-05) e ata de tenancy (2022-05).
3. **Histórico completo do git** (`git log --reverse`, 163 commits), cruzado com os rastros. Para cada decisão candidata, abri os commits com `git show --stat` e, quando a mensagem não bastava, o diff. Foi aqui que várias hipóteses tiradas dos rastros caíram (ver "Erros da IA" abaixo).
4. **Mapeamento de candidatos.** Listei tudo o que parecia decisão (cerca de 30 itens) e passei cada um pela regra dos 3 Es. Ficaram 16 ADRs; 13 descartes estão justificados no índice. Para cada ADR anotei: data da decisão (o rastro ou commit mais próximo da decisão, dentro da janela entre o primeiro registro e o último commit que a implementa), commits, arquivos, fontes do porquê e lacunas.
5. **ADRs em ordem cronológica**, cada uma com contexto, opções consideradas, decisão, consequências positivas e negativas, relações e evidências. Onde a fonte não responde, Needs Input dizendo o que falta saber.
6. **Índice** com linha do tempo, Mermaid e descartes.
7. **HLD a partir do código do HEAD**, não do `docs/ARQUITETURA.md` (que é de 2019 e descreve um sistema que não existe mais). Conferi `docker-compose.yml`, `docker/`, `routes/`, `app/`, `config/` e as migrations.
8. **C4** escrito diretamente em PlantUML a partir do HLD e do `docker-compose.yml`. Os plugins de ADR e de C4 do curso ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)) não foram usados: o gerador de ADRs, segundo o enunciado, traduz status e Needs Input, usa outro formato de data e não cita commits, e o gerador de C4 parte de um FDD, que este repositório não tem. Preferi seguir o formato pedido desde o primeiro rascunho.
9. **Verificação**: script de evidências, revisão independente por subagente e `plantuml -checkonly`.

## 💬 Prompts que escrevi ou adaptei

Os prompts abaixo foram escritos por mim, na ordem em que conduzi a sessão no Claude Code. Estão transcritos literalmente, sem correção.

**1. Prompt inicial:** define a missão e autoriza o uso de agentes auxiliares.

```text
Preciso que leia o readme e entenda o que deve ser feito nessa atividade. Caso precise pode
utilizar agentes codex usando skill do maestri para cria-los. Preciso que cumpra todos
requesitos da tarefa pois é uma atividade de faculdade...
```

**2. Revisão de apresentação antes da entrega:** pedi que o README fosse reorganizado antes do commit e autorizei a publicação.

```text
pode fazer o commit e o push quero que antes de comitar melhore o layout do readme para algo
mais profissional por exemplo desse projeto.
```

**3. Verificação do critério de renderização:** o índice precisa ter um Mermaid que renderiza no GitHub, então pedi a conferência no próprio GitHub, não só localmente.

```text
confere se o mermaid renderizou no github
```

**4. Conferência final contra o enunciado:** a resposta a este prompt apontou que esta seção atribuía a mim prompts que eu não tinha escrito, o que levou à reescrita desta seção.

```text
o que fizemos condiz com a atividade da faculdade ne? posso entregar?
```

### Prompt escrito pela IA principal, sob minha condução

Para a auditoria independente, o Claude Code escreveu o prompt do subagente revisor a partir da dica final do enunciado ("toda vez que ela afirmar o porquê de uma decisão, pergunte de onde saiu"). Não fui eu que redigi este prompt; ele está aqui porque os achados dessa auditoria estão na seção de erros.

```text
Você é um auditor cético. Repositório: /var/www/mba-ia-desafio-arqueologia-de-decisoes (git,
branch main). NÃO edite nenhum arquivo; apenas leia e reporte.

Contexto: o enunciado do desafio está em `git show 683762f:README.md` (leia as seções
"Requisitos" e "Critérios de aceite"). Foram escritas 16 ADRs em docs/adrs/ADR-*.md, um índice
docs/adrs/README.md, docs/HLD.md e docs/c4/*.puml. As fontes válidas são: código no HEAD,
`git log`/`git show`, e os rastros `contexto/` (atas, e-mail, slack), `docs/ARQUITETURA.md` e
`docs/postmortems/`.

Tarefa: para cada ADR, confira afirmação por afirmação contra as fontes e procure:
1. Qualquer motivo, alternativa, consequência, data, nome de pessoa ou número que NÃO esteja nas
   fontes (alucinação/inferência apresentada como fato). Cite a frase exata e diga o que a fonte
   realmente diz.
2. Citações entre aspas que não batem literalmente com o rastro.
3. Hash de commit atribuído à mudança errada (confira com `git show --stat <hash>`).
4. Lugares onde as fontes NÃO respondem o porquê/alternativas e a ADR deveria ter "Needs Input"
   mas não tem.
5. Data da ADR que não coincide com um commit ou rastro citado nela, ou numeração fora da ordem
   de data.
6. Inconsistências entre os metadados de relação das ADRs e o diagrama Mermaid do índice.
7. No HLD e nos C4: algo que deixou de existir apresentado como atual, ou container do
   docker-compose.yml que falte.

Seja concreto e breve: devolva uma lista numerada de achados, cada um com arquivo, trecho,
evidência e correção sugerida, do mais grave ao menos grave.
```

### Script de verificação

O Claude Code também escreveu, por iniciativa própria, um script que reproduz o passo 3 do fluxo do avaliador e foi rodado a cada rodada de edição:

```bash
for f in docs/adrs/ADR-*.md; do
  for h in $(grep -oE '`[0-9a-f]{7,40}`' "$f" | tr -d '`' | sort -u); do
    git cat-file -e "$h^{commit}" 2>/dev/null || echo "HASH FALTANDO: $f $h"
  done
  for p in $(grep -oE '`[A-Za-z0-9_./-]+\.(php|md|yml|json|conf|sh|xml|sql|css|ini)`' "$f" | tr -d '`' | sort -u); do
    [ -e "$p" ] || [ -n "$(git log main --oneline -- "$p" | head -1)" ] || echo "CAMINHO FALTANDO: $f $p"
  done
done
```

## 🐛 Erros da IA que eu peguei

Cada item abaixo é uma afirmação que a IA fez (num rascunho, num plano ou numa ADR) e que não sobreviveu à conferência com as fontes.

1. **Remoção do e-mail tratada como decisão de 2023.** No mapeamento, a IA propôs uma ADR "Remoção do canal de e-mail dos lembretes" a partir do commit `5b4aca3` (2023-12-05), com Needs Input para o motivo. **Evidência que derrubou:** o diff de `16d93d2` (2023-09-12) mostra que o e-mail já tinha saído da cadeia de canais (`config/lembretes.php` passa a `['whatsapp', 'sms']`), e `ecca671` (2020) mostra que o padrão já era `sms` desde 2020. O `5b4aca3` só apaga uma classe sem uso. **Correção:** virou o candidato 6 da lista de descartes (limpeza de código, não decisão) e uma consequência na [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md).
2. **Alternativa inventada na ADR do PostgreSQL.** O rascunho da [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) dizia que as fontes não registravam alternativas "por exemplo, o MySQL que era o padrão do skeleton do Laravel à época". **Evidência:** nenhuma fonte menciona MySQL; a ata só diz "o Rafael já deixou configurado" e o commit inicial `c5c258b` já vem com `DB_CONNECTION=pgsql`. Era conhecimento geral da IA vestido de fato do projeto. **Correção:** removido; ficou só o Needs Input.
3. **Escopo ampliado na ADR-007.** O rascunho afirmava que "desenvolvimento e testes" usam o `LogCanal`. **Evidência:** o commit `8e6ba6a` se chama "canal log pros lembretes em dev"; nada fala de testes. **Correção:** a frase passou a citar só o ambiente de desenvolvimento, com a mensagem do commit.
4. **Data inferida na ADR-015.** O rascunho dizia que a janela de migração foi "no sábado 2022-06-25". **Evidência:** a única fonte é a mensagem de segunda, 2022-06-27: "janela de sábado concluída". A data exata do sábado foi calculada pela IA, não registrada. **Correção:** "foi num sábado e foi dada como concluída em 2022-06-27".
5. **Plataforma do app no C2.** A IA rotulou a relação paciente → app como "App mobile iOS/Android". **Evidência:** as fontes só falam em "app enviado pras lojas, esperando revisão da apple" (2021-03-24); Android não aparece em lugar nenhum. **Correção:** "Aplicativo mobile (lojas)".
6. **Armadilha evitada: S3 local de desenvolvimento.** O Slack de 2021-08-10 diz "minio no compose de dev", e a primeira descrição do ambiente seguia isso. **Evidência:** o `docker-compose.yml` do HEAD usa `adobe/s3mock:4.7.0`; a troca está em `23ac85a` (2025-07-08). **Correção:** HLD, C2 e ADR-012 descrevem o s3mock como atual e o MinIO como histórico.
7. **Armadilha evitada: o que a ata promete versus o que o código faz.** A ata de 2022-05-20 diz que "os jobs carregam o `tenant_id` no payload". Um HLD escrito a partir dos rastros repetiria isso. **Evidência:** `app/Jobs/EnviarLembreteAgendamento.php` só recebe `agendamentoId`, e o `TenantScope` não filtra quando não há tenant no contexto. **Correção:** a ADR-015 cita a ata como ela é, e a divergência entre plano e código entrou como risco 1 no [HLD](docs/HLD.md#10-riscos).

### Erros encontrados pela auditoria independente

O subagente revisor (prompt acima) achou erros que tinham passado pela primeira rodada. Cada achado foi conferido no git e nos rastros antes de ser aceito:

8. **Hash atribuído à mudança errada.** As ADRs 007 e 008 diziam que a escolha do canal por `.env` veio em `ecca671`. **Evidência:** `git show 8aad430:config/lembretes.php` já tem `'canal' => env('LEMBRETES_CANAL', 'email')`; o `ecca671` só troca o padrão de `email` para `sms`. **Correção:** as duas ADRs agora atribuem cada parte ao commit certo.
9. **Plano narrado como fato.** A ADR-008 dizia que o SMS entrou "nas demais [clínicas] na semana seguinte". **Evidência:** o Slack de 2020-03-16 só diz "o resto na semana que vem se não aparecer problema". **Correção:** registrado como previsão, sem data de conclusão.
10. **Análise da IA vestida de consequência registrada.** Várias seções "Negativas" (ADRs 010, 012, 013, 014 e 015) traziam riscos que a IA deduziu do código, sem fonte, como "o Redis concentra fila, sessões e cache". O enunciado manda riscos para o HLD, não para as ADRs. **Correção:** reescritas com o que as fontes dizem ou marcadas como Needs Input, com link para os riscos do HLD.
11. **Mérito creditado à decisão errada.** A ADR-006 dizia que a fila "separou o envio do canal" e que as falhas "ficam no Redis". **Evidência:** o Slack de 2023-09-12 credita a separação à interface ("a interface de 2020 se pagou"), e os jobs falhos vão para a tabela `failed_jobs` (`6252025`). **Correção:** frase removida e a outra reescrita de acordo com o postmortem.
12. **Ligação inferida apresentada como fato.** A ADR-011 tratava `69b2887` como "commit preparatório" da AWS, mas a mensagem do commit não cita a AWS. **Correção:** a ADR agora diz explicitamente que a ligação é inferência e que a data real é Needs Input. Também foi corrigido o commit da senha do app na ficha do paciente (`7e10085`, não `e75f608`).

## ⚖️ Decisões de método

- **Divergência registrada, não resolvida no grito.** O motivo da unificação dos schemas aparece de dois jeitos: deploy (ata de 2022-05-20) e economia de RDS (#geral, 2023-10-17). A [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id.md) mostra as duas e adota a ata, explicando por quê.
- **POC não é ADR.** O teste do Meilisearch foi explicitamente temporário e revertido; registrá-lo como ADR (mesmo Rejected) violaria o "estável" dos 3 Es.
- **Data da decisão, não da implementação.** Quando a decisão aparece num rastro (ata, Slack, e-mail), a ADR usa essa data; quando só existe o commit, usa o commit (ADR-005); quando nem a decisão foi registrada, usa o primeiro commit que a prepara e marca a data real como Needs Input (ADR-011).
- **Produção versus repositório.** A infraestrutura AWS não está versionada; o HLD e o C2 a descrevem a partir do postmortem e do Slack e dizem isso explicitamente.

## ✅ Como verificar

Os mesmos comandos do fluxo do avaliador, executados antes da entrega:

```bash
# histórico do base preservado e nada alterado fora das pastas permitidas
git merge-base --is-ancestor 683762f main && echo "ancestral OK"
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# diagramas C4 compilam (PlantUML 1.2026.10 → código de saída 0)
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

---

<div align="center">
<sub>Desafio "Arqueologia de Decisões" · MBA Full Cycle</sub>
</div>
