# Auditoria Claude Code â†’ Codex â€” 2026-09-16 11:39

Modo: audit (somente leitura). Host: Linux 6.14.0-1015-nvidia.

## 1. VersÃµes e raÃ­zes

| Item | Valor |
|---|---|
| claude | 2.1.273 (Claude Code) |
| codex | codex-cli 0.154.0 |
| polyskill | 0.1.0 |
| ~/.claude/skills | 118 skills |
| ~/.claude/commands | 0 comandos |
| ~/.claude/agents | 7 subagentes |
| ~/.claude/runbooks | 5 runbooks |
| ~/.codex/skills | 29 skills |
| ~/.agents/skills | 31 skills |
| ~/projetos/dsh-skills (dsh-sandbox) | 3 skills (cÃ³pias) |
| ~/projetos/openpcbotv3/skills | 16 skills prÃ³prias |
| skills canÃ´nicas no kit (skills/) | 2 |
| Codex import nativo (CLI) | nÃ£o existe no CLI â€” sÃ³ no app |

## 2. Skills: gap Claude â†’ Codex

- JÃ¡ nos dois: 29
- SÃ³ no Claude: 89

### 2.1 ClassificaÃ§Ã£o automÃ¡tica das que faltam no Codex

HeurÃ­stica: skill que cita ferramenta MCP (`mcp__`), `AskUserQuestion`, `Agent(`, hooks ou plugins do Claude Ã© marcada como *adaptador* ou *nativo*; o resto Ã© *reutilizÃ¡vel* (Markdown puro).

| Skill | ClassificaÃ§Ã£o | Motivo |
|---|---|---|
| 3d-animation-creator | reutilizÃ¡vel | Markdown + scripts comuns |
| agent-browser | reutilizÃ¡vel | Markdown + scripts comuns |
| agent-reach | reutilizÃ¡vel | Markdown + scripts comuns |
| algorithmic-art | reutilizÃ¡vel | Markdown + scripts comuns |
| animation-designer | reutilizÃ¡vel | Markdown + scripts comuns |
| anuncio-edita | reutilizÃ¡vel | Markdown + scripts comuns |
| audit-ablacao | reutilizÃ¡vel | Markdown + scripts comuns |
| auditor-video-ia | reutilizÃ¡vel | Markdown + scripts comuns |
| avaliar-erros-de-fluxos | reutilizÃ¡vel | Markdown + scripts comuns |
| avatar-heygen-nei | adaptador | depende de MCP/conector do Claude |
| beautiful-mermaid | reutilizÃ¡vel | Markdown + scripts comuns |
| brand-guidelines | reutilizÃ¡vel | Markdown + scripts comuns |
| capa-ARCKHÉ | reutilizÃ¡vel | Markdown + scripts comuns |
| clima | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy-build | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy-debug | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy-deploy | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy-director | reutilizÃ¡vel | Markdown + scripts comuns |
| comfy-relay | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| course-completer | reutilizÃ¡vel | Markdown + scripts comuns |
| design-dna | reutilizÃ¡vel | Markdown + scripts comuns |
| diretor-animacao | reutilizÃ¡vel | Markdown + scripts comuns |
| doc-coauthoring | reutilizÃ¡vel | Markdown + scripts comuns |
| dublagem-compasso | reutilizÃ¡vel | Markdown + scripts comuns |
| espiona-ads | adaptador | depende de MCP/conector do Claude |
| excalidraw-diagram-generator | reutilizÃ¡vel | Markdown + scripts comuns |
| fable-mindset | nativo | depende de hook |
| filme | reutilizÃ¡vel | Markdown + scripts comuns |
| forja-reel | reutilizÃ¡vel | Markdown + scripts comuns |
| formato-curso-v4 | reutilizÃ¡vel | Markdown + scripts comuns |
| formato-curso-v5 | reutilizÃ¡vel | Markdown + scripts comuns |
| fs-seis-chapeus | reutilizÃ¡vel | Markdown + scripts comuns |
| generate | reutilizÃ¡vel | Markdown + scripts comuns |
| grill-me | reutilizÃ¡vel | Markdown + scripts comuns |
| heygen-cli | adaptador | depende de MCP/conector do Claude |
| heygen-mcp | adaptador | depende de MCP/conector do Claude |
| heygen-video-nei | reutilizÃ¡vel | Markdown + scripts comuns |
| imagens-agnes | reutilizÃ¡vel | Markdown + scripts comuns |
| impeccable | reutilizÃ¡vel | Markdown + scripts comuns |
| ARCKHÉref-folder | reutilizÃ¡vel | Markdown + scripts comuns |
| ARCKHÉref-motioncomic | reutilizÃ¡vel | Markdown + scripts comuns |
| ARCKHÉref-quadrinho | reutilizÃ¡vel | Markdown + scripts comuns |
| ARCKHÉref-referencias | nÃ£o resolvido | sem SKILL.md |
| ARCKHÉref-serie | reutilizÃ¡vel | Markdown + scripts comuns |
| kling-3-0 | reutilizÃ¡vel | Markdown + scripts comuns |
| maestro-roteador | reutilizÃ¡vel | Markdown + scripts comuns |
| making-of-simulacao | reutilizÃ¡vel | Markdown + scripts comuns |
| making-of-tanque-ondas | reutilizÃ¡vel | Markdown + scripts comuns |
| mcp-builder | reutilizÃ¡vel | Markdown + scripts comuns |
| memory-audit | reutilizÃ¡vel | Markdown + scripts comuns |
| mestre-direcao-dinamica | reutilizÃ¡vel | Markdown + scripts comuns |
| os-coach | reutilizÃ¡vel | Markdown + scripts comuns |
| pixflow-motion | reutilizÃ¡vel | Markdown + scripts comuns |
| pixflow-trailer | reutilizÃ¡vel | Markdown + scripts comuns |
| pp-skool | reutilizÃ¡vel | Markdown + scripts comuns |
| printing-press | adaptador | depende de MCP/conector do Claude |
| printing-press-catalog | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-import | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-output-review | reutilizÃ¡vel | Markdown + scripts comuns |
| printing-press-polish | adaptador | depende de MCP/conector do Claude |
| printing-press-publish | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-reprint | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-retro | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-score | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| property-360 | reutilizÃ¡vel | Markdown + scripts comuns |
| reel-edita-ARCKHÉ | reutilizÃ¡vel | Markdown + scripts comuns |
| reel-edita-linnoff88-dev | reutilizÃ¡vel | Markdown + scripts comuns |
| remotion | reutilizÃ¡vel | Markdown + scripts comuns |
| remotion-best-practices | reutilizÃ¡vel | Markdown + scripts comuns |
| roteirista-ARCKHÉ | reutilizÃ¡vel | Markdown + scripts comuns |
| roteiro | reutilizÃ¡vel | Markdown + scripts comuns |
| scroll-film-studio | reutilizÃ¡vel | Markdown + scripts comuns |
| seedance-loop-prompt | reutilizÃ¡vel | Markdown + scripts comuns |
| session-statusline | reutilizÃ¡vel | Markdown + scripts comuns |
| silver-platter | nativo | depende de hook |
| skill-creator | reutilizÃ¡vel | Markdown + scripts comuns |
| theme-factory | reutilizÃ¡vel | Markdown + scripts comuns |
| ugc-seedance25 | adaptador | depende de MCP/conector do Claude |
| videoanima | reutilizÃ¡vel | Markdown + scripts comuns |
| video-demonstrativo | reutilizÃ¡vel | Markdown + scripts comuns |
| video-explicativo | reutilizÃ¡vel | Markdown + scripts comuns |
| video-ia | reutilizÃ¡vel | Markdown + scripts comuns |
| video-plan-editor | reutilizÃ¡vel | Markdown + scripts comuns |
| videoprodutor | reutilizÃ¡vel | Markdown + scripts comuns |
| videos-agnes | reutilizÃ¡vel | Markdown + scripts comuns |
| videos-cursos-ARCKHÉ | reutilizÃ¡vel | Markdown + scripts comuns |
| web-artifacts-builder | reutilizÃ¡vel | Markdown + scripts comuns |
| website-intelligence | adaptador | depende de MCP/conector do Claude |

### 2.2 Terceiro e quarto executores

| Destino | Skills | SÃ³ lÃ¡ (nÃ£o canÃ´nicas) |
|---|---|---|
| dsh | 3 | capa-ARCKHÉ formato-curso-v2 formato-curso-v5  |
| v3 | 16 | agnes-video analisevideo daily file-intel gmail google-calendar ARCKHÉvox kling mkivideos musica skool-classroom skool-transcribe slack tldr vault-setup  |

## 3. Comandos, subagentes, hooks, plugins

| Ativo Claude | Qtd | Destino Codex | ClassificaÃ§Ã£o |
|---|---|---|---|
| slash commands (~/.claude/commands) | 0 | skills | reutilizÃ¡vel (vazio hoje) |
| subagentes (~/.claude/agents) | 7 | sem equivalente 1:1 | nativo â€” virar skill de 'papel' ou prompt |
| hooks (settings.json) | 2 | ~/.codex/hooks.json | adaptador â€” eventos diferem (Codex: PostToolUse, Stop) |
| plugins (enabledPlugins) | 7 | codex plugin | nativo |
| runbooks (~/.claude/runbooks) | 5 | context/ do projeto | reutilizÃ¡vel |
| CLAUDE.md global | 1 | AGENTS.md (+ resÃ­duo Claude) | adaptador â€” ver scripts/adapt-instructions.sh |
| memÃ³ria (~/.claude/projects/*/memory) | 227 projetos | context/ + handoffs/ | promoÃ§Ã£o manual, nunca cÃ³pia em massa |

## 4. Hooks do Codex hoje

```json
{
 "PostToolUse": [
  "Edit|Write|apply_patch"
 ],
 "Stop": [
  "*"
 ]
}
```

## 5. MCP (sÃ³ nomes, sem valores)

- Claude (~/.claude.json global): magnific, metricool
- Codex (config.toml [mcp_servers]): magnific metricool 

## 6. NÃ£o rodado / limitaÃ§Ãµes

- Nenhum teste de comportamento foi executado por este script. Use `scripts/readback-test.sh` para evidÃªncia real.
- ClassificaÃ§Ã£o de skills Ã© heurÃ­stica por grep; revisar antes de migrar.
