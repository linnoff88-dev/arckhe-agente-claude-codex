# Plano ê¢â¬â Claude Code ê¢â â Codex, ou ficar agnêÂ³stico

Data: 2026-09-13. Modo: **audit** (nada em `~/.claude` ou `~/.codex` foi alterado).
Fontes: `docs/migrar-claude-para-codex-model-agnostic.md`, `docs/prompt-vs-texto-model-agnostic.md`, `docs/mega-prompts.pdf` (Prompt A, Prompt B, readback/handoff), auditoria real em `relatorios/auditoria-2026-09-13.md`.

## 1. O que os documentos dizem, em uma linha cada

- **Texto 1 (filosofia):** nêÂ£o migre o cêÂ©rebro do Claude pro Codex; separe o cêÂ©rebro do modelo. SêÂ³ `CLAUDE.md`/`AGENTS.md` sêÂ£o presos ao provedor, o resto êÂ© Markdown portêÂ¡til. Fluxo diêÂ¡rio: sessêÂ£o ê¢â â `/handoff` ê¢â â Markdown ê¢â â `/prime` ê¢â â sessêÂ£o nova.
- **Texto 2 (do conceito ao procedimento):** a ideia vira uma êÂ¡rvore concreta (`AGENTS.md`, `context/`, `tasks/current.md`, `handoffs/latest.md`, `.agents/skills/`, `scripts/`), com dono por tipo de informaêÂ§êÂ£o, skill canêÂ´nica + adaptadores, e teste de continuidade obrigatêÂ³rio.
- **PDF (prompts executêÂ¡veis):** Prompt A migra um setup Claude existente; Prompt B constrêÂ³i o workspace portêÂ¡til. Ambos comeêÂ§am em `MODE: audit` (analisar ê¢â â planejar ê¢â â simular) e sêÂ³ depois `implement`. O prêÂ³prio PDF admite: nenhuma migraêÂ§êÂ£o real foi testada pelos autores.

## 2. O que a auditoria desta mêÂ¡quina mostrou

| Item | SituaêÂ§êÂ£o |
|---|---|
| Claude Code | 2.1.270, 116 skills, 0 slash commands, 7 subagentes, 4 runbooks, 2 hooks SessionStart, MCP global: magnific, metricool |
| Codex CLI | 0.154.0, 27 skills em `~/.codex/skills` (ê¢â°Ë `~/.agents/skills`, 29), 0 MCP, hooks PostToolUse+Stop (impeccable) |
| polyskill | 0.1.0 instalado (import/build/install cross-runtime) |
| Import nativo | **NêÂ£o existe no Codex CLI** (`codex --help` nêÂ£o tem `import`). O "NêÂ­vel 1 um clique" do texto êÂ© o app desktop. O `npx migrate to codex` do texto êÂ© hipotêÂ©tico. |
| Gap de skills | 89 sêÂ³ no Claude: 71 reutilizêÂ¡veis (Markdown puro), 15 precisam adaptador (MCP/plugin do Claude), 2 nativas (hook), 1 sem SKILL.md ê¢â¬â heurêÂ­stica por grep, revisar |
| Subagentes | Sem equivalente 1:1 no Codex: classificar como nativo, virar skill de "papel" |
| CLAUDE.md global | 71 linhas portêÂ¡teis, 7 especêÂ­ficas do Claude (dry-run de `scripts/adapt-instructions.sh`) |

## 3. Os trêÂªs nêÂ­veis, traduzidos pra esta mêÂ¡quina

| NêÂ­vel | Texto propêÂµe | Aqui |
|---|---|---|
| 1 ê¢â¬â um clique | Importar no app Codex | SêÂ³ no app desktop, nêÂ£o no CLI. NêÂ£o depende deste repo. |
| 2 ê¢â¬â um comando | `npx migrate to codex` | **Este repo êÂ© esse comando.** `scripts/audit.sh` ê¢â â `scripts/adapt-instructions.sh` ê¢â â `scripts/sync-skills.sh` ê¢â â `scripts/readback-test.sh`. |
| 3 ê¢â¬â pessoal (camada durêÂ¡vel) | `context/`, playbooks, handoffs | `template/` = nêÂºcleo portêÂ¡til copiêÂ¡vel pra qualquer projeto. Runbooks de `~/.claude/runbooks` viram `context/` do projeto que os usa. |

## 4. Piloto recomendado

**Skill piloto: `session-handoff` + um `prime` (leitura de `handoffs/latest.md`).** êâ° o mecanismo em que todo o texto se apoia e hoje sêÂ³ existe no Claude. Tarefa representativa: abrir sessêÂ£o nova no Codex, rodar prime, responder as 5 perguntas do readback citando arquivos.

**Projeto piloto:** este prêÂ³prio repo (jêÂ¡ tem o nêÂºcleo) ou um projeto real que vocêÂª escolher. SugestêÂ£o: um projeto ARCKHê pequeno com `CLAUDE.md` prêÂ³prio.

## 5. Passos (ordem, cada um reversêÂ­vel)

1. **Auditar** ê¢â¬â `scripts/audit.sh` (feito, relatêÂ³rio em `relatorios/`).
2. **InstruêÂ§êÂµes** ê¢â¬â `scripts/adapt-instructions.sh <projeto>` gera `AGENTS.proposto.md` + `CLAUDE.proposto.md`; revisar, renomear. Claude passa a ler `@AGENTS.md`.
3. **NêÂºcleo portêÂ¡til** ê¢â¬â `scripts/init-core.sh <projeto>` (nêÂ£o sobrescreve), preencher `context/overview.md`, `tasks/current.md`.
4. **Skills** ê¢â¬â `scripts/sync-skills.sh import session-handoff` ê¢â â `build` ê¢â â `install session-handoff --both` ê¢â â `drift`.
5. **Hooks** ê¢â¬â `fable-mindset` (SessionStart) nêÂ£o tem equivalente no Codex; o playbook vai pro `AGENTS.md` do projeto como texto. `impeccable` jêÂ¡ roda nos dois.
6. **MCP** ê¢â¬â magnific e metricool: registrar no Codex com `codex mcp add` sêÂ³ se um projeto precisar, referenciando as keys de `~/projetos/openpcbotv2/.env` (nunca copiar valor).
7. **Provar** ê¢â¬â `scripts/readback-test.sh <projeto> both`; marcar passou / falhou / nêÂ£o rodado com o texto salvo.
8. **Handoff** ê¢â¬â atualizar `handoffs/latest.md` e `tasks/current.md`.

## 6. CritêÂ©rios de aceite

- SessêÂ£o nova no Codex e no Claude respondem as 5 perguntas do readback citando `AGENTS.md`, `tasks/current.md`, `handoffs/latest.md`.
- `scripts/sync-skills.sh drift` sem DRIFT pra skill piloto.
- Projeto copiado sozinho pra pasta limpa passa `scripts/check.sh`.
- Setup Claude continua funcionando (nada em `~/.claude` removido).

## 7. Riscos e limites

- ClassificaêÂ§êÂ£o de skills êÂ© heurêÂ­stica. 15 skills dependem de MCP/plugins (heygen, magnific, printing-press): no Codex sêÂ³ funcionam apêÂ³s registrar o MCP correspondente.
- Subagentes (`~/.claude/agents`) e plugins (superpowers, context-mode, claude-mem) nêÂ£o migram. Ficam como resêÂ­duo Claude.
- `docs/` tem material de terceiros (post traduzido + prompt library datada de 07 SEP 2026). EstêÂ¡ no `.gitignore` atêÂ© decisêÂ£o: repo privado, ou manter sêÂ³ as reescritas prêÂ³prias.
- EvidêÂªncia dos readbacks rodados estêÂ¡ em `handoffs/latest.md` e `relatorios/`; tudo que nêÂ£o estiver lêÂ¡ conta como nêÂ£o rodado.

## 8. EvidêÂªncia de execuêÂ§êÂ£o

Ver `handoffs/latest.md` (atualizado a cada rodada). Estado em 2026-09-16:

| Fase (diagnêÂ³stico no wifi) | Estado |
|---|---|
| 0 Base global do Codex | **feita**: `~/.codex/AGENTS.md`, MCP magnific/metricool registrados (login OAuth êÂ© do usuêÂ¡rio) |
| 1 Piloto de skill | **feita**: session-handoff + prime, drift zero em claude/codex/dsh/v3 |
| 2 Os 13 projetos trusted | ferramenta pronta (`migrar-projeto.sh`, `faxina.sh`); audit rodado no wifi; nenhum aplicado |
| 3 Auditoria dos 39 com os dois arquivos | nêÂ£o iniciada (`drift-instructions.sh` cobre sêÂ³ o global) |
| 4 Skills em lote | ferramenta pronta; sêÂ³ 2 canêÂ´nicas + 3 espelhadas |
| 5 MemêÂ³ria curada | ferramenta pronta (`promover-memoria.sh`), testada; nenhum projeto real promovido |
| 6 dsh como executor | skills prime/session-handoff instaladas no dsh; readback no dsh **nêÂ£o rodado** (sêÂ³ painel web) |
