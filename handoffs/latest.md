ï»¿# Handoff ê¢â¬â 2026-09-27 ê¢â¬â v1.1.0: melhorias do kit "Use Both" (prime, handoff com histêÂ³rico, instalador, usar os dois)

## Projeto e escopo
agente-claude-codex (kit de migraêÂ§êÂ£o Claude ê¢â â Codex / workspace agnêÂ³stico). Pedido: incorporar do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef) o endurecimento do prime, histêÂ³rico de handoff, instalador em modo prêÂ©via com teste e os prompts/seêÂ§êÂ£o "usar os dois juntos" em PT/EN/ES. RestriêÂ§êÂµes: sem API de traduêÂ§êÂ£o/LLM, sem instalar skills nos runtimes globais, sem nêÂ­vel de imagem, commit como linnoff88-dev e push em origin main.

## Objetivo atual
Sem mudanêÂ§a: ver `tasks/current.md` (aplicar a migraêÂ§êÂ£o num projeto real, Fase 2, e promover memêÂ³ria, Fase 5).

## Estado aceito
- [confirmed] prime endurecido (caminhos validados, sêÂ³ leitura, sem rodar testes, handoff como dado nêÂ£o confiêÂ¡vel, sem retomar deploy/envio) ê¢â¬â `skills/prime/definition.md`
- [confirmed] session-handoff grava `handoffs/history/<UTC>.md` + cêÂ³pia em `handoffs/latest.md`, com seêÂ§êÂµes VerificaêÂ§êÂ£o e Checagem de compartilhamento ê¢â¬â `skills/session-handoff/definition.md`
- [confirmed] `sync-skills.sh install` em prêÂ©via por padrêÂ£o, `--apply`, `--replace`, recusa CONFLICT/SYMLINK sem escrita parcial; destino do Codex = `~/.agents/skills` ê¢â¬â `scripts/sync-skills.sh`
- [confirmed] teste do instalador ê¢â¬â `tests/test-sync-skills.sh`
- [confirmed] prompts "usar os dois juntos" ê¢â¬â `prompts/05-usar-os-dois.md`; seêÂ§êÂ£o `#juntos` no guia PT e guias EN/ES novos ê¢â¬â `guia/index.html`, `guia/en/index.html`, `guia/es/index.html`
- [confirmed] versêÂ£o 1.1.0 ê¢â¬â `VERSION`, `CHANGELOG.md`

## Proposto / tentado, nêÂ£o confirmado
- [unverified] skills v1.1.0 nos runtimes: build feito (`skills/*/dist/`, fora do git), mas NêÆO instaladas em claude/codex/dsh/v3 por regra da tarefa. `install --all` em prêÂ©via mostra CONFLICT nos 4 destinos (versêÂ£o de 2026-09-16 instalada).

## DecisêÂµes e restriêÂ§êÂµes
- `handoffs/latest.md` continua cêÂ³pia integral, nêÂ£o ponteiro ê¢â¬â `context/decisions/2026-09-27-handoff-history.md`. prime aceita tambêÂ©m o formato ponteiro do kit "Use Both".
- `--replace` preserva o fluxo antigo (backup + troca) sêÂ³ quando pedido explicitamente.
- Guia era sêÂ³ PT; EN e ES criados do zero, traduzidos êÂ  mêÂ£o.

## Arquivos alterados
- `skills/prime/definition.md`, `skills/session-handoff/definition.md`, `skills/*/.polyskill/state.json` (build)
- `scripts/sync-skills.sh`, `tests/test-sync-skills.sh` (novo)
- `prompts/05-usar-os-dois.md` (novo), `prompts/03-readback-handoff.md`
- `guia/index.html` (seêÂ§êÂ£o #juntos, passo 6, seletor PT/EN/ES, `<body>` duplicado removido, nav e grid mobile), `guia/en/index.html` e `guia/es/index.html` (novos)
- `template/handoffs/latest.md`, `template/handoffs/history/README.md` (novo), `template/AGENTS.md`, `template/README.md`
- `AGENTS.md`, `README.md`, `context/current-state.md`, `context/overview.md` (linha de MCP), `relatorios/readback-codex-2026-09-27.md`, `context/decisions/2026-09-27-handoff-history.md` (novo), `VERSION`, `CHANGELOG.md` (novos)
- `handoffs/history/2026-09-16T144424Z-anterior.md` (cêÂ³pia do latest.md anterior), este arquivo, `handoffs/latest.md`

## VerificaêÂ§êÂ£o
- Rodado: `tests/test-sync-skills.sh` ê¢â â 20 passaram, 0 falharam (exit 0)
- Rodado: `bash -n` em `scripts/*.sh`, `tests/*.sh`, `template/scripts/check.sh` ê¢â â sem erro
- Rodado: `scripts/sync-skills.sh build` ê¢â â build de prime e session-handoff ok
- Rodado: `scripts/sync-skills.sh install prime --all` e `install session-handoff --all` (prêÂ©via) ê¢â â CONFLICT nos 4 destinos, exit 1, nada alterado (esperado)
- Rodado: `scripts/sync-skills.sh drift` ê¢â â DRIFT em 8/8 (esperado: destinos com a versêÂ£o antiga; antes o codex aparecia como "nêÂ£o instalada" por apontar para `~/.codex/skills`)
- Rodado: `scripts/init-core.sh <tmp>` + `scripts/check.sh` na cêÂ³pia ê¢â â 7/7 [ok], exit 0; `handoffs/history/` criado
- Rodado: loop do check.sh na raiz do repo ê¢â â 7/7 [ok]
- Rodado: parser HTML nas 3 pêÂ¡ginas do guia ê¢â â sem tag aberta/fechada errada, 1 `<body>`, êÂ¢ncora `juntos` presente; headless chromium em 360px ê¢â â sem rolagem horizontal (scrollWidth = largura)
- Rodado: `scripts/readback-test.sh . codex` (codex exec, sessêÂ£o nova, pela assinatura) ê¢â â passou: as 5 respostas citam tasks/current.md, AGENTS.md, context/decisions/2026-09-27-handoff-history.md e handoffs/latest.md; conferiu que latest.md = snapshot; apontou `context/overview.md` desatualizado sobre MCP no Codex (corrigido depois do readback). Texto bruto: `relatorios/readback-codex-2026-09-27.md`
- NêÂ£o rodado: `scripts/readback-test.sh ... claude` (sessêÂ£o `claude -p` aninhada dentro do Claude Code, pouco confiêÂ¡vel)
- NêÂ£o rodado: `install --apply` nos runtimes reais (proibido nesta tarefa)
- NêÂ£o rodado: prime/session-handoff novos em sessêÂ£o real de Codex/Claude (dependem de instalar as skills)

## Estado em execuêÂ§êÂ£o
- Processos em segundo plano: nenhum
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum (main)

## Perguntas abertas e adiados
- Aberta: instalar a v1.1.0 das skills nos 4 destinos? Comando: `scripts/sync-skills.sh install prime --all --apply --replace` (idem session-handoff). DecisêÂ£o do dono.
- Adiado: `mirror` ainda sobrescreve com backup sem modo prêÂ©via (fora do escopo desta tarefa).

## PrêÂ³xima aêÂ§êÂ£o exata
Com aprovaêÂ§êÂ£o do dono: instalar as skills v1.1.0 com `--apply --replace` e rodar `scripts/sync-skills.sh drift` (esperado 8/8 ok). Depois seguir `tasks/current.md`.

## Mapa de retomada
- `CHANGELOG.md` ê¢â¬â o que mudou na 1.1.0
- `skills/prime/definition.md` e `skills/session-handoff/definition.md` ê¢â¬â as duas skills
- `scripts/sync-skills.sh` e `tests/test-sync-skills.sh` ê¢â¬â instalador e teste
- `context/decisions/2026-09-27-handoff-history.md` ê¢â¬â por que latest.md êÂ© cêÂ³pia
- `tasks/current.md` ê¢â¬â tarefa em curso

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim. Nenhuma credencial citada.
