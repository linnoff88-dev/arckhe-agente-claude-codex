ï»¿# AGENTS.md ê¢â¬â agente-claude-codex

> Ordem de leitura: 1) este arquivo, 2) `PLANO.md`, 3) `context/overview.md`, 4) `tasks/current.md`, 5) `handoffs/latest.md`. Nada disso êÂ© carregado automaticamente: leia.

## Regras
- Este repo opera em **modo audit por padrêÂ£o**: scripts leem `~/.claude` e `~/.codex`, nunca apagam nem copiam em massa. Instalar skill (`sync-skills.sh install`) êÂ© prêÂ©via por padrêÂ£o; sêÂ³ grava com `--apply` e sêÂ³ troca skill existente diferente com `--replace` (backup antes). NêÂ£o instalar nos runtimes globais sem o dono pedir.
- Segredos nunca entram no repo. Keys vivem em `~/projetos/openpcbotv2/.env` ou `~/projetos/wifi/.env`; referencie, nêÂ£o copie.
- Publicar = commit + push no git. Autor `linnoff88-dev <linnoff88-dev@gmail.com>`. `docs/` fica fora do git (material de terceiros) atêÂ© decisêÂ£o do dono.
- Versionamento semver `vX.XX.YY`: patch incrementa YY; minor incrementa XX e carrega YY; sêÂ³ major zera.
- RelatêÂ³rios de evidêÂªncia vêÂ£o em `relatorios/`; todo check êÂ© marcado passou / falhou / nêÂ£o rodado.
- VersêÂ£o em `VERSION`, mudanêÂ§as em `CHANGELOG.md`. Testes: `tests/test-sync-skills.sh`.

## Skills e scripts
- Skills canêÂ´nicas importadas ficam em `skills/<nome>/` (formato polyskill); cêÂ³pias por runtime em `skills/<nome>/dist/`.
- Comandos em `scripts/` (ver README).

## Donos da informaêÂ§êÂ£o
| Tipo | Arquivo | Atualiza |
|---|---|---|
| Plano e critêÂ©rios | PLANO.md | humano aceita, agente propêÂµe |
| VisêÂ£o geral | context/overview.md | agente, ao promover fato verificado |
| DecisêÂµes | context/decisions/ | humano |
| Tarefa atual | tasks/current.md | humano define, agente marca |
| Handoff | handoffs/history/<UTC>.md (novo a cada sessêÂ£o, nunca sobrescrito) + cêÂ³pia em handoffs/latest.md | agente, fim de sessêÂ£o |
