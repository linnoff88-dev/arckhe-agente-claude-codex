ï»¿# 2026-09-27 ê¢â¬â HistêÂ³rico de handoff sem sobrescrever; latest.md continua cêÂ³pia integral

## DecisêÂ£o
- `session-handoff` grava cada handoff num arquivo novo `handoffs/history/AAAA-MM-DDTHHMMSSZ.md` (UTC, sufixo `-2`, `-3` em colisêÂ£o, criaêÂ§êÂ£o exclusiva). Snapshot antigo nunca êÂ© editado nem apagado.
- `handoffs/latest.md` **continua sendo a cêÂ³pia integral** do êÂºltimo snapshot, nêÂ£o um ponteiro de uma linha.
- `prime` aceita os dois formatos: cêÂ³pia integral (este kit) e ponteiro de uma linha para `handoffs/history/*.md` (kit "Use Both"), validando o caminho.

## Por quêÂª cêÂ³pia e nêÂ£o ponteiro
Todos os consumidores atuais leem `latest.md` como documento:
- `scripts/readback-test.sh` avalia se a sessêÂ£o nova cita o conteêÂºdo de `handoffs/latest.md`;
- `template/scripts/check.sh` sêÂ³ exige que `handoffs/latest.md` exista e nêÂ£o esteja vazio;
- `template/AGENTS.md`, `scripts/adapt-instructions.sh` e `scripts/migrar-projeto.sh` mandam o agente ler `latest.md` na ordem de leitura;
- agentes sem a skill `prime` (Gemini, OpenCode, modelo local) abrem `latest.md` direto e nêÂ£o seguiriam um ponteiro.

Um ponteiro quebraria esses leitores ou exigiria mudar todos. A cêÂ³pia custa um arquivo duplicado por sessêÂ£o e dêÂ¡ o mesmo ganho que importa: nenhum handoff se perde.

## Origem
Adaptado do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef), que usa `handoff/history/` + `handoff/LATEST.md` como ponteiro. Guia: https://linnoff88-dev.github.io/arckhe-agente-claude-codex/
