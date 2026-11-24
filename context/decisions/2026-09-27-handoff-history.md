# 2026-09-27 â€” HistÃ³rico de handoff sem sobrescrever; latest.md continua cÃ³pia integral

## DecisÃ£o
- `session-handoff` grava cada handoff num arquivo novo `handoffs/history/AAAA-MM-DDTHHMMSSZ.md` (UTC, sufixo `-2`, `-3` em colisÃ£o, criaÃ§Ã£o exclusiva). Snapshot antigo nunca Ã© editado nem apagado.
- `handoffs/latest.md` **continua sendo a cÃ³pia integral** do Ãºltimo snapshot, nÃ£o um ponteiro de uma linha.
- `prime` aceita os dois formatos: cÃ³pia integral (este kit) e ponteiro de uma linha para `handoffs/history/*.md` (kit "Use Both"), validando o caminho.

## Por quÃª cÃ³pia e nÃ£o ponteiro
Todos os consumidores atuais leem `latest.md` como documento:
- `scripts/readback-test.sh` avalia se a sessÃ£o nova cita o conteÃºdo de `handoffs/latest.md`;
- `template/scripts/check.sh` sÃ³ exige que `handoffs/latest.md` exista e nÃ£o esteja vazio;
- `template/AGENTS.md`, `scripts/adapt-instructions.sh` e `scripts/migrar-projeto.sh` mandam o agente ler `latest.md` na ordem de leitura;
- agentes sem a skill `prime` (Gemini, OpenCode, modelo local) abrem `latest.md` direto e nÃ£o seguiriam um ponteiro.

Um ponteiro quebraria esses leitores ou exigiria mudar todos. A cÃ³pia custa um arquivo duplicado por sessÃ£o e dÃ¡ o mesmo ganho que importa: nenhum handoff se perde.

## Origem
Adaptado do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef), que usa `handoff/history/` + `handoff/LATEST.md` como ponteiro. Guia: https://linnoff88-dev.github.io/
