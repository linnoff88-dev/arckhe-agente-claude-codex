# Plano â€” Claude Code â†’ Codex, ou ficar agnÃ³stico

Data: 2026-09-13. Modo: **audit** (nada em `~/.claude` ou `~/.codex` foi alterado).
Fontes: `docs/migrar-claude-para-codex-model-agnostic.md`, `docs/prompt-vs-texto-model-agnostic.md`, `docs/mega-prompts.pdf` (Prompt A, Prompt B, readback/handoff), auditoria real em `relatorios/auditoria-2026-09-13.md`.

## 1. O que os documentos dizem, em uma linha cada

- **Texto 1 (filosofia):** nÃ£o migre o cÃ©rebro do Claude pro Codex; separe o cÃ©rebro do modelo. SÃ³ `CLAUDE.md`/`AGENTS.md` sÃ£o presos ao provedor, o resto Ã© Markdown portÃ¡til. Fluxo diÃ¡rio: sessÃ£o â†’ `/handoff` â†’ Markdown â†’ `/prime` â†’ sessÃ£o nova.
- **Texto 2 (do conceito ao procedimento):** a ideia vira uma Ã¡rvore concreta (`AGENTS.md`, `context/`, `tasks/current.md`, `handoffs/latest.md`, `.agents/skills/`, `scripts/`), com dono por tipo de informaÃ§Ã£o, skill canÃ´nica + adaptadores, e teste de continuidade obrigatÃ³rio.
- **PDF (prompts executÃ¡veis):** Prompt A migra um setup Claude existente; Prompt B constrÃ³i o workspace portÃ¡til. Ambos comeÃ§am em `MODE: audit` (analisar â†’ planejar â†’ simular) e sÃ³ depois `implement`. O prÃ³prio PDF admite: nenhuma migraÃ§Ã£o real foi testada pelos autores.

## 2. O que a auditoria desta mÃ¡quina mostrou

| Item | SituaÃ§Ã£o |
|---|---|
| Claude Code | 2.1.270, 116 skills, 0 slash commands, 7 subagentes, 4 runbooks, 2 hooks SessionStart, MCP global: magnific, metricool |
| Codex CLI | 0.154.0, 27 skills em `~/.codex/skills` (â‰ˆ `~/.agents/skills`, 29), 0 MCP, hooks PostToolUse+Stop (impeccable) |
| polyskill | 0.1.0 instalado (import/build/install cross-runtime) |
| Import nativo | **NÃ£o existe no Codex CLI** (`codex --help` nÃ£o tem `import`). O "NÃ­vel 1 um clique" do texto Ã© o app desktop. O `npx migrate to codex` do texto Ã© hipotÃ©tico. |
| Gap de skills | 89 sÃ³ no Claude: 71 reutilizÃ¡veis (Markdown puro), 15 precisam adaptador (MCP/plugin do Claude), 2 nativas (hook), 1 sem SKILL.md â€” heurÃ­stica por grep, revisar |
| Subagentes | Sem equivalente 1:1 no Codex: classificar como nativo, virar skill de "papel" |
| CLAUDE.md global | 71 linhas portÃ¡teis, 7 especÃ­ficas do Claude (dry-run de `scripts/adapt-instructions.sh`) |

## 3. Os trÃªs nÃ­veis, traduzidos pra esta mÃ¡quina

| NÃ­vel | Texto propÃµe | Aqui |
|---|---|---|
| 1 â€” um clique | Importar no app Codex | SÃ³ no app desktop, nÃ£o no CLI. NÃ£o depende deste repo. |
| 2 â€” um comando | `npx migrate to codex` | **Este repo Ã© esse comando.** `scripts/audit.sh` â†’ `scripts/adapt-instructions.sh` â†’ `scripts/sync-skills.sh` â†’ `scripts/readback-test.sh`. |
| 3 â€” pessoal (camada durÃ¡vel) | `context/`, playbooks, handoffs | `template/` = nÃºcleo portÃ¡til copiÃ¡vel pra qualquer projeto. Runbooks de `~/.claude/runbooks` viram `context/` do projeto que os usa. |

## 4. Piloto recomendado

**Skill piloto: `session-handoff` + um `prime` (leitura de `handoffs/latest.md`).** Ã‰ o mecanismo em que todo o texto se apoia e hoje sÃ³ existe no Claude. Tarefa representativa: abrir sessÃ£o nova no Codex, rodar prime, responder as 5 perguntas do readback citando arquivos.

**Projeto piloto:** este prÃ³prio repo (jÃ¡ tem o nÃºcleo) ou um projeto real que vocÃª escolher. SugestÃ£o: um projeto ARCKHÉ pequeno com `CLAUDE.md` prÃ³prio.

## 5. Passos (ordem, cada um reversÃ­vel)

1. **Auditar** â€” `scripts/audit.sh` (feito, relatÃ³rio em `relatorios/`).
2. **InstruÃ§Ãµes** â€” `scripts/adapt-instructions.sh <projeto>` gera `AGENTS.proposto.md` + `CLAUDE.proposto.md`; revisar, renomear. Claude passa a ler `@AGENTS.md`.
3. **NÃºcleo portÃ¡til** â€” `scripts/init-core.sh <projeto>` (nÃ£o sobrescreve), preencher `context/overview.md`, `tasks/current.md`.
4. **Skills** â€” `scripts/sync-skills.sh import session-handoff` â†’ `build` â†’ `install session-handoff --both` â†’ `drift`.
5. **Hooks** â€” `fable-mindset` (SessionStart) nÃ£o tem equivalente no Codex; o playbook vai pro `AGENTS.md` do projeto como texto. `impeccable` jÃ¡ roda nos dois.
6. **MCP** â€” magnific e metricool: registrar no Codex com `codex mcp add` sÃ³ se um projeto precisar, referenciando as keys de `~/projetos/openpcbotv2/.env` (nunca copiar valor).
7. **Provar** â€” `scripts/readback-test.sh <projeto> both`; marcar passou / falhou / nÃ£o rodado com o texto salvo.
8. **Handoff** â€” atualizar `handoffs/latest.md` e `tasks/current.md`.

## 6. CritÃ©rios de aceite

- SessÃ£o nova no Codex e no Claude respondem as 5 perguntas do readback citando `AGENTS.md`, `tasks/current.md`, `handoffs/latest.md`.
- `scripts/sync-skills.sh drift` sem DRIFT pra skill piloto.
- Projeto copiado sozinho pra pasta limpa passa `scripts/check.sh`.
- Setup Claude continua funcionando (nada em `~/.claude` removido).

## 7. Riscos e limites

- ClassificaÃ§Ã£o de skills Ã© heurÃ­stica. 15 skills dependem de MCP/plugins (heygen, magnific, printing-press): no Codex sÃ³ funcionam apÃ³s registrar o MCP correspondente.
- Subagentes (`~/.claude/agents`) e plugins (superpowers, context-mode, claude-mem) nÃ£o migram. Ficam como resÃ­duo Claude.
- `docs/` tem material de terceiros (post traduzido + prompt library datada de 07 SEP 2026). EstÃ¡ no `.gitignore` atÃ© decisÃ£o: repo privado, ou manter sÃ³ as reescritas prÃ³prias.
- EvidÃªncia dos readbacks rodados estÃ¡ em `handoffs/latest.md` e `relatorios/`; tudo que nÃ£o estiver lÃ¡ conta como nÃ£o rodado.

## 8. EvidÃªncia de execuÃ§Ã£o

Ver `handoffs/latest.md` (atualizado a cada rodada). Estado em 2026-09-16:

| Fase (diagnÃ³stico no wifi) | Estado |
|---|---|
| 0 Base global do Codex | **feita**: `~/.codex/AGENTS.md`, MCP magnific/metricool registrados (login OAuth Ã© do usuÃ¡rio) |
| 1 Piloto de skill | **feita**: session-handoff + prime, drift zero em claude/codex/dsh/v3 |
| 2 Os 13 projetos trusted | ferramenta pronta (`migrar-projeto.sh`, `faxina.sh`); audit rodado no wifi; nenhum aplicado |
| 3 Auditoria dos 39 com os dois arquivos | nÃ£o iniciada (`drift-instructions.sh` cobre sÃ³ o global) |
| 4 Skills em lote | ferramenta pronta; sÃ³ 2 canÃ´nicas + 3 espelhadas |
| 5 MemÃ³ria curada | ferramenta pronta (`promover-memoria.sh`), testada; nenhum projeto real promovido |
| 6 dsh como executor | skills prime/session-handoff instaladas no dsh; readback no dsh **nÃ£o rodado** (sÃ³ painel web) |
