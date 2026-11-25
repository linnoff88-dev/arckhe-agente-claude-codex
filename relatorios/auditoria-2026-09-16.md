# Auditoria Claude Code ê¢â â Codex ê¢â¬â 2026-09-16 11:39

Modo: audit (somente leitura). Host: Linux 6.14.0-1015-nvidia.

## 1. VersêÂµes e raêÂ­zes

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
| ~/projetos/dsh-skills (dsh-sandbox) | 3 skills (cêÂ³pias) |
| ~/projetos/openpcbotv3/skills | 16 skills prêÂ³prias |
| skills canêÂ´nicas no kit (skills/) | 2 |
| Codex import nativo (CLI) | nêÂ£o existe no CLI ê¢â¬â sêÂ³ no app |

## 2. Skills: gap Claude ê¢â â Codex

- JêÂ¡ nos dois: 29
- SêÂ³ no Claude: 89

### 2.1 ClassificaêÂ§êÂ£o automêÂ¡tica das que faltam no Codex

HeurêÂ­stica: skill que cita ferramenta MCP (`mcp__`), `AskUserQuestion`, `Agent(`, hooks ou plugins do Claude êÂ© marcada como *adaptador* ou *nativo*; o resto êÂ© *reutilizêÂ¡vel* (Markdown puro).

| Skill | ClassificaêÂ§êÂ£o | Motivo |
|---|---|---|
| 3d-animation-creator | reutilizêÂ¡vel | Markdown + scripts comuns |
| agent-browser | reutilizêÂ¡vel | Markdown + scripts comuns |
| agent-reach | reutilizêÂ¡vel | Markdown + scripts comuns |
| algorithmic-art | reutilizêÂ¡vel | Markdown + scripts comuns |
| animation-designer | reutilizêÂ¡vel | Markdown + scripts comuns |
| anuncio-edita | reutilizêÂ¡vel | Markdown + scripts comuns |
| audit-ablacao | reutilizêÂ¡vel | Markdown + scripts comuns |
| auditor-video-ia | reutilizêÂ¡vel | Markdown + scripts comuns |
| avaliar-erros-de-fluxos | reutilizêÂ¡vel | Markdown + scripts comuns |
| avatar-heygen-nei | adaptador | depende de MCP/conector do Claude |
| beautiful-mermaid | reutilizêÂ¡vel | Markdown + scripts comuns |
| brand-guidelines | reutilizêÂ¡vel | Markdown + scripts comuns |
| capa-ARCKHê | reutilizêÂ¡vel | Markdown + scripts comuns |
| clima | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy-build | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy-debug | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy-deploy | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy-director | reutilizêÂ¡vel | Markdown + scripts comuns |
| comfy-relay | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| course-completer | reutilizêÂ¡vel | Markdown + scripts comuns |
| design-dna | reutilizêÂ¡vel | Markdown + scripts comuns |
| diretor-animacao | reutilizêÂ¡vel | Markdown + scripts comuns |
| doc-coauthoring | reutilizêÂ¡vel | Markdown + scripts comuns |
| dublagem-compasso | reutilizêÂ¡vel | Markdown + scripts comuns |
| espiona-ads | adaptador | depende de MCP/conector do Claude |
| excalidraw-diagram-generator | reutilizêÂ¡vel | Markdown + scripts comuns |
| fable-mindset | nativo | depende de hook |
| filme | reutilizêÂ¡vel | Markdown + scripts comuns |
| forja-reel | reutilizêÂ¡vel | Markdown + scripts comuns |
| formato-curso-v4 | reutilizêÂ¡vel | Markdown + scripts comuns |
| formato-curso-v5 | reutilizêÂ¡vel | Markdown + scripts comuns |
| fs-seis-chapeus | reutilizêÂ¡vel | Markdown + scripts comuns |
| generate | reutilizêÂ¡vel | Markdown + scripts comuns |
| grill-me | reutilizêÂ¡vel | Markdown + scripts comuns |
| heygen-cli | adaptador | depende de MCP/conector do Claude |
| heygen-mcp | adaptador | depende de MCP/conector do Claude |
| heygen-video-nei | reutilizêÂ¡vel | Markdown + scripts comuns |
| imagens-agnes | reutilizêÂ¡vel | Markdown + scripts comuns |
| impeccable | reutilizêÂ¡vel | Markdown + scripts comuns |
| ARCKHêref-folder | reutilizêÂ¡vel | Markdown + scripts comuns |
| ARCKHêref-motioncomic | reutilizêÂ¡vel | Markdown + scripts comuns |
| ARCKHêref-quadrinho | reutilizêÂ¡vel | Markdown + scripts comuns |
| ARCKHêref-referencias | nêÂ£o resolvido | sem SKILL.md |
| ARCKHêref-serie | reutilizêÂ¡vel | Markdown + scripts comuns |
| kling-3-0 | reutilizêÂ¡vel | Markdown + scripts comuns |
| maestro-roteador | reutilizêÂ¡vel | Markdown + scripts comuns |
| making-of-simulacao | reutilizêÂ¡vel | Markdown + scripts comuns |
| making-of-tanque-ondas | reutilizêÂ¡vel | Markdown + scripts comuns |
| mcp-builder | reutilizêÂ¡vel | Markdown + scripts comuns |
| memory-audit | reutilizêÂ¡vel | Markdown + scripts comuns |
| mestre-direcao-dinamica | reutilizêÂ¡vel | Markdown + scripts comuns |
| os-coach | reutilizêÂ¡vel | Markdown + scripts comuns |
| pixflow-motion | reutilizêÂ¡vel | Markdown + scripts comuns |
| pixflow-trailer | reutilizêÂ¡vel | Markdown + scripts comuns |
| pp-skool | reutilizêÂ¡vel | Markdown + scripts comuns |
| printing-press | adaptador | depende de MCP/conector do Claude |
| printing-press-catalog | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-import | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-output-review | reutilizêÂ¡vel | Markdown + scripts comuns |
| printing-press-polish | adaptador | depende de MCP/conector do Claude |
| printing-press-publish | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-reprint | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-retro | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| printing-press-score | adaptador | usa ferramenta/plugin exclusivo do Claude Code |
| property-360 | reutilizêÂ¡vel | Markdown + scripts comuns |
| reel-edita-ARCKHê | reutilizêÂ¡vel | Markdown + scripts comuns |
| reel-edita-linnoff88-dev | reutilizêÂ¡vel | Markdown + scripts comuns |
| remotion | reutilizêÂ¡vel | Markdown + scripts comuns |
| remotion-best-practices | reutilizêÂ¡vel | Markdown + scripts comuns |
| roteirista-ARCKHê | reutilizêÂ¡vel | Markdown + scripts comuns |
| roteiro | reutilizêÂ¡vel | Markdown + scripts comuns |
| scroll-film-studio | reutilizêÂ¡vel | Markdown + scripts comuns |
| seedance-loop-prompt | reutilizêÂ¡vel | Markdown + scripts comuns |
| session-statusline | reutilizêÂ¡vel | Markdown + scripts comuns |
| silver-platter | nativo | depende de hook |
| skill-creator | reutilizêÂ¡vel | Markdown + scripts comuns |
| theme-factory | reutilizêÂ¡vel | Markdown + scripts comuns |
| ugc-seedance25 | adaptador | depende de MCP/conector do Claude |
| videoanima | reutilizêÂ¡vel | Markdown + scripts comuns |
| video-demonstrativo | reutilizêÂ¡vel | Markdown + scripts comuns |
| video-explicativo | reutilizêÂ¡vel | Markdown + scripts comuns |
| video-ia | reutilizêÂ¡vel | Markdown + scripts comuns |
| video-plan-editor | reutilizêÂ¡vel | Markdown + scripts comuns |
| videoprodutor | reutilizêÂ¡vel | Markdown + scripts comuns |
| videos-agnes | reutilizêÂ¡vel | Markdown + scripts comuns |
| videos-cursos-ARCKHê | reutilizêÂ¡vel | Markdown + scripts comuns |
| web-artifacts-builder | reutilizêÂ¡vel | Markdown + scripts comuns |
| website-intelligence | adaptador | depende de MCP/conector do Claude |

### 2.2 Terceiro e quarto executores

| Destino | Skills | SêÂ³ lêÂ¡ (nêÂ£o canêÂ´nicas) |
|---|---|---|
| dsh | 3 | capa-ARCKHê formato-curso-v2 formato-curso-v5  |
| v3 | 16 | agnes-video analisevideo daily file-intel gmail google-calendar ARCKHêvox kling mkivideos musica skool-classroom skool-transcribe slack tldr vault-setup  |

## 3. Comandos, subagentes, hooks, plugins

| Ativo Claude | Qtd | Destino Codex | ClassificaêÂ§êÂ£o |
|---|---|---|---|
| slash commands (~/.claude/commands) | 0 | skills | reutilizêÂ¡vel (vazio hoje) |
| subagentes (~/.claude/agents) | 7 | sem equivalente 1:1 | nativo ê¢â¬â virar skill de 'papel' ou prompt |
| hooks (settings.json) | 2 | ~/.codex/hooks.json | adaptador ê¢â¬â eventos diferem (Codex: PostToolUse, Stop) |
| plugins (enabledPlugins) | 7 | codex plugin | nativo |
| runbooks (~/.claude/runbooks) | 5 | context/ do projeto | reutilizêÂ¡vel |
| CLAUDE.md global | 1 | AGENTS.md (+ resêÂ­duo Claude) | adaptador ê¢â¬â ver scripts/adapt-instructions.sh |
| memêÂ³ria (~/.claude/projects/*/memory) | 227 projetos | context/ + handoffs/ | promoêÂ§êÂ£o manual, nunca cêÂ³pia em massa |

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

## 5. MCP (sêÂ³ nomes, sem valores)

- Claude (~/.claude.json global): magnific, metricool
- Codex (config.toml [mcp_servers]): magnific metricool 

## 6. NêÂ£o rodado / limitaêÂ§êÂµes

- Nenhum teste de comportamento foi executado por este script. Use `scripts/readback-test.sh` para evidêÂªncia real.
- ClassificaêÂ§êÂ£o de skills êÂ© heurêÂ­stica por grep; revisar antes de migrar.
