# Handoff â€” 2026-09-27 â€” v1.1.0: melhorias do kit "Use Both" (prime, handoff com histÃ³rico, instalador, usar os dois)

## Projeto e escopo
agente-claude-codex (kit de migraÃ§Ã£o Claude â†’ Codex / workspace agnÃ³stico). Pedido: incorporar do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef) o endurecimento do prime, histÃ³rico de handoff, instalador em modo prÃ©via com teste e os prompts/seÃ§Ã£o "usar os dois juntos" em PT/EN/ES. RestriÃ§Ãµes: sem API de traduÃ§Ã£o/LLM, sem instalar skills nos runtimes globais, sem nÃ­vel de imagem, commit como linnoff88-dev e push em origin main.

## Objetivo atual
Sem mudanÃ§a: ver `tasks/current.md` (aplicar a migraÃ§Ã£o num projeto real, Fase 2, e promover memÃ³ria, Fase 5).

## Estado aceito
- [confirmed] prime endurecido (caminhos validados, sÃ³ leitura, sem rodar testes, handoff como dado nÃ£o confiÃ¡vel, sem retomar deploy/envio) â€” `skills/prime/definition.md`
- [confirmed] session-handoff grava `handoffs/history/<UTC>.md` + cÃ³pia em `handoffs/latest.md`, com seÃ§Ãµes VerificaÃ§Ã£o e Checagem de compartilhamento â€” `skills/session-handoff/definition.md`
- [confirmed] `sync-skills.sh install` em prÃ©via por padrÃ£o, `--apply`, `--replace`, recusa CONFLICT/SYMLINK sem escrita parcial; destino do Codex = `~/.agents/skills` â€” `scripts/sync-skills.sh`
- [confirmed] teste do instalador â€” `tests/test-sync-skills.sh`
- [confirmed] prompts "usar os dois juntos" â€” `prompts/05-usar-os-dois.md`; seÃ§Ã£o `#juntos` no guia PT e guias EN/ES novos â€” `guia/index.html`, `guia/en/index.html`, `guia/es/index.html`
- [confirmed] versÃ£o 1.1.0 â€” `VERSION`, `CHANGELOG.md`

## Proposto / tentado, nÃ£o confirmado
- [unverified] skills v1.1.0 nos runtimes: build feito (`skills/*/dist/`, fora do git), mas NÃƒO instaladas em claude/codex/dsh/v3 por regra da tarefa. `install --all` em prÃ©via mostra CONFLICT nos 4 destinos (versÃ£o de 2026-09-16 instalada).

## DecisÃµes e restriÃ§Ãµes
- `handoffs/latest.md` continua cÃ³pia integral, nÃ£o ponteiro â€” `context/decisions/2026-09-27-handoff-history.md`. prime aceita tambÃ©m o formato ponteiro do kit "Use Both".
- `--replace` preserva o fluxo antigo (backup + troca) sÃ³ quando pedido explicitamente.
- Guia era sÃ³ PT; EN e ES criados do zero, traduzidos Ã  mÃ£o.

## Arquivos alterados
- `skills/prime/definition.md`, `skills/session-handoff/definition.md`, `skills/*/.polyskill/state.json` (build)
- `scripts/sync-skills.sh`, `tests/test-sync-skills.sh` (novo)
- `prompts/05-usar-os-dois.md` (novo), `prompts/03-readback-handoff.md`
- `guia/index.html` (seÃ§Ã£o #juntos, passo 6, seletor PT/EN/ES, `<body>` duplicado removido, nav e grid mobile), `guia/en/index.html` e `guia/es/index.html` (novos)
- `template/handoffs/latest.md`, `template/handoffs/history/README.md` (novo), `template/AGENTS.md`, `template/README.md`
- `AGENTS.md`, `README.md`, `context/current-state.md`, `context/overview.md` (linha de MCP), `relatorios/readback-codex-2026-09-27.md`, `context/decisions/2026-09-27-handoff-history.md` (novo), `VERSION`, `CHANGELOG.md` (novos)
- `handoffs/history/2026-09-16T144424Z-anterior.md` (cÃ³pia do latest.md anterior), este arquivo, `handoffs/latest.md`

## VerificaÃ§Ã£o
- Rodado: `tests/test-sync-skills.sh` â†’ 20 passaram, 0 falharam (exit 0)
- Rodado: `bash -n` em `scripts/*.sh`, `tests/*.sh`, `template/scripts/check.sh` â†’ sem erro
- Rodado: `scripts/sync-skills.sh build` â†’ build de prime e session-handoff ok
- Rodado: `scripts/sync-skills.sh install prime --all` e `install session-handoff --all` (prÃ©via) â†’ CONFLICT nos 4 destinos, exit 1, nada alterado (esperado)
- Rodado: `scripts/sync-skills.sh drift` â†’ DRIFT em 8/8 (esperado: destinos com a versÃ£o antiga; antes o codex aparecia como "nÃ£o instalada" por apontar para `~/.codex/skills`)
- Rodado: `scripts/init-core.sh <tmp>` + `scripts/check.sh` na cÃ³pia â†’ 7/7 [ok], exit 0; `handoffs/history/` criado
- Rodado: loop do check.sh na raiz do repo â†’ 7/7 [ok]
- Rodado: parser HTML nas 3 pÃ¡ginas do guia â†’ sem tag aberta/fechada errada, 1 `<body>`, Ã¢ncora `juntos` presente; headless chromium em 360px â†’ sem rolagem horizontal (scrollWidth = largura)
- Rodado: `scripts/readback-test.sh . codex` (codex exec, sessÃ£o nova, pela assinatura) â†’ passou: as 5 respostas citam tasks/current.md, AGENTS.md, context/decisions/2026-09-27-handoff-history.md e handoffs/latest.md; conferiu que latest.md = snapshot; apontou `context/overview.md` desatualizado sobre MCP no Codex (corrigido depois do readback). Texto bruto: `relatorios/readback-codex-2026-09-27.md`
- NÃ£o rodado: `scripts/readback-test.sh ... claude` (sessÃ£o `claude -p` aninhada dentro do Claude Code, pouco confiÃ¡vel)
- NÃ£o rodado: `install --apply` nos runtimes reais (proibido nesta tarefa)
- NÃ£o rodado: prime/session-handoff novos em sessÃ£o real de Codex/Claude (dependem de instalar as skills)

## Estado em execuÃ§Ã£o
- Processos em segundo plano: nenhum
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum (main)

## Perguntas abertas e adiados
- Aberta: instalar a v1.1.0 das skills nos 4 destinos? Comando: `scripts/sync-skills.sh install prime --all --apply --replace` (idem session-handoff). DecisÃ£o do dono.
- Adiado: `mirror` ainda sobrescreve com backup sem modo prÃ©via (fora do escopo desta tarefa).

## PrÃ³xima aÃ§Ã£o exata
Com aprovaÃ§Ã£o do dono: instalar as skills v1.1.0 com `--apply --replace` e rodar `scripts/sync-skills.sh drift` (esperado 8/8 ok). Depois seguir `tasks/current.md`.

## Mapa de retomada
- `CHANGELOG.md` â€” o que mudou na 1.1.0
- `skills/prime/definition.md` e `skills/session-handoff/definition.md` â€” as duas skills
- `scripts/sync-skills.sh` e `tests/test-sync-skills.sh` â€” instalador e teste
- `context/decisions/2026-09-27-handoff-history.md` â€” por que latest.md Ã© cÃ³pia
- `tasks/current.md` â€” tarefa em curso

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim. Nenhuma credencial citada.
