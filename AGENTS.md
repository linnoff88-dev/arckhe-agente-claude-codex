# AGENTS.md â€” agente-claude-codex

> Ordem de leitura: 1) este arquivo, 2) `PLANO.md`, 3) `context/overview.md`, 4) `tasks/current.md`, 5) `handoffs/latest.md`. Nada disso Ã© carregado automaticamente: leia.

## Regras
- Este repo opera em **modo audit por padrÃ£o**: scripts leem `~/.claude` e `~/.codex`, nunca apagam nem copiam em massa. Instalar skill (`sync-skills.sh install`) Ã© prÃ©via por padrÃ£o; sÃ³ grava com `--apply` e sÃ³ troca skill existente diferente com `--replace` (backup antes). NÃ£o instalar nos runtimes globais sem o dono pedir.
- Segredos nunca entram no repo. Keys vivem em `~/projetos/openpcbotv2/.env` ou `~/projetos/wifi/.env`; referencie, nÃ£o copie.
- Publicar = commit + push no git. Autor `linnoff88-dev <linnoff88-dev@gmail.com>`. `docs/` fica fora do git (material de terceiros) atÃ© decisÃ£o do dono.
- Versionamento semver `vX.XX.YY`: patch incrementa YY; minor incrementa XX e carrega YY; sÃ³ major zera.
- RelatÃ³rios de evidÃªncia vÃ£o em `relatorios/`; todo check Ã© marcado passou / falhou / nÃ£o rodado.
- VersÃ£o em `VERSION`, mudanÃ§as em `CHANGELOG.md`. Testes: `tests/test-sync-skills.sh`.

## Skills e scripts
- Skills canÃ´nicas importadas ficam em `skills/<nome>/` (formato polyskill); cÃ³pias por runtime em `skills/<nome>/dist/`.
- Comandos em `scripts/` (ver README).

## Donos da informaÃ§Ã£o
| Tipo | Arquivo | Atualiza |
|---|---|---|
| Plano e critÃ©rios | PLANO.md | humano aceita, agente propÃµe |
| VisÃ£o geral | context/overview.md | agente, ao promover fato verificado |
| DecisÃµes | context/decisions/ | humano |
| Tarefa atual | tasks/current.md | humano define, agente marca |
| Handoff | handoffs/history/<UTC>.md (novo a cada sessÃ£o, nunca sobrescrito) + cÃ³pia em handoffs/latest.md | agente, fim de sessÃ£o |
