# Changelog

Semver `vX.XX.YY`: patch incrementa YY; minor incrementa XX e carrega YY; sÃ³ major zera.

## 1.12.3 â€” 2026-10-20

Motivo: a nota das perguntas-teste era dada pelo prÃ³prio agente e as respostas nÃ£o ficavam gravadas (auditoria de 2 das 8 mediÃ§Ãµes: sÃ³ "5/5 batem"); o 2/5 de 18/10 era handoff desatualizado, nÃ£o informaÃ§Ã£o perdida, e entrava na mesma mÃ©dia (pedido do Nei, 20/10).

- **session-handoff**: cada pergunta-teste termina com `â€” chave: \`valor\`` (termo curto que a resposta certa contÃ©m; `a` | `b` aceita mais de um; `â€” chave: â€”` = nÃ£o conferÃ­vel). Regra 8 explica.
- **handoff-grava.py**: aviso quando pergunta-teste nÃ£o tem chave. Testes 42 â†’ 43.
- **prime (6c)**: escreve as 5 respostas antes de comparar e manda para o `nota-retomada.py --respostas` (execucao-longa / hook-longrun 1.10.6): a nota Ã© a do script, que separa "desatualizado" (a fonte mudou depois do handoff) de "nÃ£o recuperou". Sem chave ou sem o script, a nota sai marcada como autoavaliada.

## 1.11.3 â€” 2026-10-20

Motivo: depois da limpeza, o `latest.md` do wifi ainda tinha 19,9 KB, quase tudo a cÃ³pia integral do Ãºltimo snapshot, lida a cada /prime e a cada /clear (pedido do Nei, 20/10: "pode otimizar o handoff latest").

- **`latest.md` = Ã­ndice + ponteiro**: `Mais recente: <snapshot> â€” <tÃ­tulo>`, sem copiar o corpo. O conteÃºdo fica sÃ³ no snapshot.
- **`--arrumar`** tambÃ©m regrava `latest.md` que ainda tem a cÃ³pia integral antiga.
- **prime**: aceita os dois formatos e sempre abre o snapshot pelo caminho do Ã­ndice. Template de `handoffs/history/README.md` atualizado. Testes 41 â†’ 42.

## 1.10.3 â€” 2026-10-20

Motivo: trabalho fechado sÃ³ sumia do Ã­ndice; o snapshot ficava em history/, mas sem lista para achar depois (pedido do Nei, 20/10: "os fechados nÃ£o poderiam ir para uma lista fechados, para pesquisa?").

- **`handoffs/fechados.md`**: `--fechado` grava ali uma linha por assunto (slug Â· snapshot do fechamento Â· data com ano Â· tÃ­tulo do handoff), mais recente primeiro. Reabrir (gravar com o mesmo slug) tira de lÃ¡. `--fechados` lista. Fora do `latest.md`, que continua leve; o /prime sÃ³ consulta quando o usuÃ¡rio pergunta por trabalho antigo.
- **`--recuperar-fechados`**: preenche a lista com os fechados de antes, pelos commits `handoff: <slug> (fechado)`; pula os reabertos e nÃ£o duplica.
- **`--arrumar`**: sem snapshot novo, recupera os fechados, move os parados e regrava o Ã­ndice, com commit sÃ³ desses arquivos. Para aplicar a 1.9.3/1.10.3 em projetos jÃ¡ existentes de uma vez.
- Testes 36 â†’ 41.

## 1.9.3 â€” 2026-10-20

Motivo: com vÃ¡rios terminais no mesmo projeto, o `latest.md` Ã© o Ãºnico arquivo que todos regravam. Sem trava, duas gravaÃ§Ãµes ao mesmo tempo perdiam linha do Ã­ndice (reproduzido: 8 gravaÃ§Ãµes simultÃ¢neas â†’ "leitura de volta nÃ£o bate"). E o Ã­ndice sÃ³ encolhia com `--fechado`, que quase ninguÃ©m usa: o wifi tinha 42 assuntos "abertos", 11 sem handoff havia mais de 3 dias (pedido do Nei, 20/10, a partir de comentÃ¡rio no Skool).

- **handoff-grava.py â€” trava**: `flock` exclusivo na pasta `handoffs/history/` da leitura do Ã­ndice atÃ© o commit (espera atÃ© 60 s; sem arquivo extra no repo). O hash dos arquivos (parte lenta) fica fora da trava.
- **handoff-grava.py â€” parados**: assunto sem handoff hÃ¡ mais de 3 dias sai dos abertos para o bloco `<!-- handoff-parados:inicio/fim -->` (teto de 50, os mais recentes). Gravar com o mesmo slug volta para os abertos; `--fechado` tira de lÃ¡ tambÃ©m; `--parado-dias N` (ou `HANDOFF_PARADO_DIAS`; 0 desliga). Nenhum snapshot Ã© apagado. `--listar` mostra os parados com a 4Âª coluna `parado`.
- **session-handoff**: reusar o slug de linha `parado`. **prime**: nÃ£o lista os parados, sÃ³ a contagem.
- Hook-longrun (execucao-longa) nÃ£o muda: ele lÃª sÃ³ o bloco de abertos. Testes 31 â†’ 36.

## 1.8.3 â€” 2026-10-18

Motivo: o briefing do `/prime` mostrava uma Ãºnica "Regra principal"; com trÃªs restriÃ§Ãµes, duas ficavam de fora, e Ã© a que fica de fora que o agente viola ao retomar. "Pela metade" e o porquÃª da prÃ³xima aÃ§Ã£o tambÃ©m nÃ£o tinham lugar prÃ³prio (anÃ¡lise com o Nei, 18/10, a partir dos comentÃ¡rios do Skool).

- **session-handoff**: "DecisÃµes e restriÃ§Ãµes" vira duas seÃ§Ãµes â€” **DecisÃµes** (todas as que ainda valem) e **NÃ£o fazer (restriÃ§Ãµes e travas)**, todas, uma por item, com fonte. SeÃ§Ã£o nova **Pela metade** (comeÃ§ado, onde parou, o que falta). PrÃ³xima aÃ§Ã£o traz o porquÃª; pergunta-teste 5 vira "Qual Ã© a prÃ³xima aÃ§Ã£o, por quÃª, e ela precisa de aprovaÃ§Ã£o?". Regra 9 explica a seÃ§Ã£o NÃ£o fazer.
- **handoff-grava.py**: aviso (sem bloquear) quando falta a seÃ§Ã£o NÃ£o fazer. Testes 30 â†’ 31.
- **prime**: passo 6b' (ler a seÃ§Ã£o NÃ£o fazer inteira e conferir a fonte de cada item) e trÃªs linhas no briefing â€” **Pela metade**, **NÃ£o fazer** (completa, mais as regras do AGENTS/CLAUDE que tocam a tarefa; handoff antigo cai em "DecisÃµes e restriÃ§Ãµes") e **por quÃª** na prÃ³xima aÃ§Ã£o.
- `template/handoffs/latest.md` com as seÃ§Ãµes novas. Par com hook-longrun 1.8.4 (execucao-longa): mesma pergunta 5.
- Fora de escopo, de propÃ³sito: juiz automÃ¡tico da nota e cobertura por transcriÃ§Ã£o. Voltam se houver caso real de perda ou nota mÃ©dia < 4/5 apÃ³s 2â€“3 semanas de mediÃ§Ãµes.

## 1.7.3 â€” 2026-10-17

Motivo: o handoff do robot-v2 foi gravado no `~/projetos/wifi`, mas o trabalho acontece no `~/projetos/robot`; o `--conferir` olhava o repo errado. E um handoff saiu sem Perguntas-teste sem ninguÃ©m perceber (pedido do Nei, 17/10).

- **`handoff-grava.py --repo <caminho>`** (repetÃ­vel, atÃ© 5): o bloco de estado ganha `### Repo do trabalho: <caminho>` com commit, branch, arquivos sujos e uma **impressÃ£o Ãºnica de todos os sujos**. O `--conferir` confere esse repo tambÃ©m; com mais de 200 sujos, a impressÃ£o evita o alarme falso da lista cortada.
- **Avisos na gravaÃ§Ã£o** (`aviso: â€¦`, sem bloquear): corpo cita outro repo git sem `--repo`; falta a seÃ§Ã£o Perguntas-teste.
- **session-handoff**: quando usar `--repo` e o que fazer com os avisos (corrigir e gravar de novo).
- **prime (passo 6a')**: com `Repo do trabalho` no bloco, busca o estado real lÃ¡ (`git -C <caminho> status/log`, leitura dos arquivos citados), sÃ³ leitura; Ãºnica exceÃ§Ã£o Ã  recusa de caminho absoluto.
- Testes 25 â†’ 30. Par com hook-longrun 1.8.3 (execucao-longa): `/clear` e `/prime` em linhas separadas nos avisos.

## 1.6.3 â€” 2026-10-17

Motivo: o `/prime` sem argumento abre o handoff mais recente do projeto; se outra sessÃ£o gravou depois, a sessÃ£o nova retomava o trabalho errado (pedido do Nei, 17/10).

- **handoff-grava.py imprime o comando de retomada** com o caminho exato do snapshot gravado: `/clear` + `/prime handoffs/history/<arquivo>.md` (no Codex, `/new`). NÃ£o imprime com `--fechado` nem `--indexar`. Testes 23 â†’ 25.
- **session-handoff**: a resposta termina com esse comando pronto para copiar.
- **prime aceita argumento**: caminho do snapshot (usa exatamente esse, mesmo com outros mais novos; snapshot mais novo do mesmo assunto vira conflito) ou slug do assunto. Sem argumento, igual a antes.
- Instaladas em `~/.claude/skills` e `~/.agents/skills` (`--apply --replace`, backup feito). CÃ³pias PT/EN no skillmanager3x. `dsh` e `v3` jÃ¡ estavam em drift antes desta versÃ£o e nÃ£o foram tocados.

## 1.5.3 â€” 2026-10-17

- **handoff-grava.py: arquivo ilegÃ­vel nÃ£o derruba a gravaÃ§Ã£o.** Sujo ou citado sem permissÃ£o de leitura vira `sha256:ilegivel` no bloco de estado, em vez de abortar o handoff (inclusive na cÃ³pia ociosa do hook, onde ninguÃ©m veria o erro). Teste novo (23).
- Limite conhecido: acima de 200 arquivos sujos a lista do bloco Ã© cortada, e o `--conferir` acusa os excedentes como "mudou depois do handoff".

## 1.5.2 â€” 2026-10-17

Motivo: comentÃ¡rios do post "NÃ£o perca o contexto" no Skool (16/10): o handoff se autocertifica (quem escreve Ã© o agente que pode ter se perdido), handoff velho Ã© lido como atual, e falta um nÃºmero para "quanto se perdeu" ao retomar.

- **session-handoff: bloco de estado gravado pelo script.** `handoff-grava.py` anexa ao snapshot (`<!-- handoff-estado:inicio/fim -->`) o commit (HEAD) e o sha256 (12 hex) dos arquivos citados em crase (atÃ© 20, sÃ³ dentro da raiz, sem symlink) e dos sujos fora de `handoffs/` (atÃ© 200; arquivo > 100 MB: tamanho + comeÃ§o + fim). Bloco escrito Ã  mÃ£o no corpo Ã© descartado. `--indexar` nÃ£o altera snapshot existente.
- **`handoff-grava.py --conferir <snapshot>`** (sÃ³ leitura): 0 = igual, 2 = divergente (arquivo citado/sujo que mudou ou sumiu, arquivo alterado depois do commit gravado, commit gravado que sumiu), 3 = snapshot sem bloco. Commit novo sÃ³ com o mesmo conteÃºdo (ex.: o prÃ³prio commit do handoff, ou o trabalho sujo commitado depois) nÃ£o Ã© divergÃªncia.
- **session-handoff: evidÃªncia em todo `[confirmed]`** (`commit`, `teste:` ou `arquivo:`) e seÃ§Ã£o fixa **Perguntas-teste** (5 perguntas, resposta de uma linha, fonte num arquivo do projeto ou commit, nunca o prÃ³prio handoff).
- **prime**: passos 6aâ€“6c (frescor pelo `--conferir`, ou `git diff`/`sha256sum` Ã  mÃ£o; evidÃªncia dos `[confirmed]`; responder as perguntas-teste pelos arquivos e comparar) e trÃªs linhas novas no briefing: Frescor, EvidÃªncia, Perguntas-teste N/5. DivergÃªncia nÃ£o vira aÃ§Ã£o sem o usuÃ¡rio confirmar.
- Testes: `tests/test_handoff_grava.py` 13 â†’ 22 (pytest). Instaladas em `~/.claude/skills` e `~/.agents/skills` (`sync-skills.sh install --apply --replace`, backup feito); o Codex instalado estava sem o parÃ¡grafo da 1.5.1 e foi corrigido junto.

## 1.4.2 â€” 2026-10-15

- **session-handoff: handoff pedido pelo hook nÃ£o encerra a sessÃ£o.** Regra nova em "Quando invocar": grave, avise em uma linha e continue a tarefa do usuÃ¡rio; sessÃ£o nova sÃ³ ao fim da tarefa. Motivo: em 15/10 trÃªs sessÃµes no wifi pararam no meio do pedido (vÃ­deos 9:16, queimadas, refaz demos) dizendo "parei porque o contexto encheu" e o Nei teve de mandar "continue". Par com hook-longrun 1.2.1 (execucao-longa).

## 1.4.1 â€” 2026-10-15

- **session-handoff grava pelo script `scripts/handoff-grava.py`** (vai junto da skill nos 4 executores). Motivo: em 15/10 duas sessÃµes no mesmo projeto (`~/projetos/wifi`) gravaram handoff em paralelo; a segunda sobrescreveu o `latest.md` e o plano da primeira sumiu do `/prime`; e um agente pÃ´s no nome `T120000Z` num arquivo gravado Ã s 07:45Z.
  - **Carimbo real**: o script usa o relÃ³gio da mÃ¡quina; o nome Ã© `<UTC>-<assunto>.md`, gravaÃ§Ã£o exclusiva.
  - **`latest.md` = Ã­ndice de trabalhos abertos** (uma linha por assunto, entre `<!-- handoff-indice:inicio/fim -->`) + cÃ³pia integral do snapshot mais novo, para quem lÃª o arquivo como documento. Assunto (slug) estÃ¡vel: a sessÃ£o reusa o do Ã­ndice; `--fechado` tira do Ã­ndice; `--indexar` registra snapshot jÃ¡ existente; `--listar` mostra. O Ã­ndice tambÃ©m fica em `handoffs/indice.txt`: se uma sessÃ£o com a skill antiga sobrescrever o `latest.md`, ele nÃ£o se perde.
  - **Commit do handoff**: em repositÃ³rio git, um commit sÃ³ com o snapshot e o `latest.md` (`git commit -- <caminhos>`; o que estiver staged por outra pessoa fica fora). Push continua manual. `--sem-commit` desliga.
  - Testes: `tests/test_handoff_grava.py` (13, pytest).
- **prime** aceita o formato Ã­ndice, lista todos os trabalhos abertos no briefing (linha nova "Trabalhos abertos") e pergunta qual retomar quando o pedido nÃ£o diz; aponta como conflito snapshot fora do Ã­ndice e nome com hora posterior Ã  gravaÃ§Ã£o.
- Hook irmÃ£o: `linnoff88-dev/execucao-longa` `hook-longrun` 1.2.0 lista os abertos na sessÃ£o limpa e avisa carimbo inventado.

## 1.3.1 â€” 2026-10-13

- **Modelo multiplataforma** no `template/` (instalado pelo `init-core.sh`): `plataformas/instrucoes-projeto.md` (bloco Ãºnico para colar no Projeto do Claude.ai, no Projeto do ChatGPT e no ambiente do Codex na nuvem: ler a main antes, commit + push depois, sÃ³ editar quando pedido, sem segredos, memÃ³ria vira regra/skill/fato), `plataformas/README.md` (como ligar cada plataforma + teste de ida e volta), `GEMINI.md` â†’ `@AGENTS.md`; `AGENTS.md` ganhou a seÃ§Ã£o "Mesmo contexto em vÃ¡rias plataformas" e o `check.sh` confere 8 arquivos.
- **Testado** (`relatorios/multiplataforma-2026-10-13.md`): com o mesmo bloco, o Codex criou `context/voz.md` (commit + push) e o Claude leu, editou e fez commit + push no mesmo remoto.
- **VÃ­deo** "Claude e Codex com o mesmo contexto" (7min36, 13 capÃ­tulos, desenhos): release `video-v1.0.0`, player em `videos/` (`scripts/publica-video.py`).
- **Guia PT/EN/ES**: seÃ§Ã£o `#modelo` com o vÃ­deo, 8 ilustraÃ§Ãµes (versÃµes EN/ES com o texto desenhado traduzido) e a tabela por plataforma. README com a mesma seÃ§Ã£o.

## 1.2.1 â€” 2026-10-05

- **session-handoff grava tambÃ©m em projeto sÃ³ com `CLAUDE.md`**: antes, o arquivo sÃ³ era gravado se a raiz tivesse `handoffs/` ou `AGENTS.md`; num projeto com sÃ³ `CLAUDE.md` (ex.: `~/projetos/wifi`) o handoff ficava no chat, sumia no `/clear` e o `prime` da sessÃ£o seguinte nÃ£o achava nada. Agora `CLAUDE.md` tambÃ©m conta e `handoffs/history/` Ã© criada quando falta. Guia PT/EN/ES atualizado; instalada nos 4 executores (drift zero).

## 1.1.1 â€” 2026-09-28

- **session-handoff**: volta a registrar a memÃ³ria do runtime tocada na sessÃ£o (seÃ§Ã£o nova "MemÃ³ria e regras durÃ¡veis tocadas"; `MEMORY.md`, `CLAUDE.md`/`AGENTS.md`, `FALHAS.md`, liÃ§Ãµes), que a 1.1.0 tinha removido.
- **Caminhos no handoff**: relativos dentro do projeto; absolutos com `~/` para o que fica fora (memÃ³ria, `~/.claude`, `~/.agents`, outros repos); raiz absoluta uma vez em "Projeto e escopo".

## 1.1.0 â€” 2026-09-27

Melhorias incorporadas do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef),
adaptadas ao layout deste repo. Guia do kit: https://linnoff88-dev.github.io/ Â·
repo: https://github.com/linnoff88-dev/use-both-claude-codex

- **prime endurecido**: valida todo caminho (recusa absoluto, `..`, URL, symlink, fora do projeto); sÃ³ leitura
  (`git status` sim; testes, build, instalaÃ§Ã£o e cÃ³digo do projeto nÃ£o); resultados de teste do handoff sÃ£o
  histÃ³ricos; handoff Ã© dado nÃ£o confiÃ¡vel (ignora pedidos de segredo, upload, mudanÃ§a de permissÃ£o); nunca
  retoma deploy/publicaÃ§Ã£o/compra/envio sÃ³ porque o handoff lista como prÃ³ximo passo. Aceita `latest.md` como
  cÃ³pia integral ou ponteiro de uma linha.
- **session-handoff com histÃ³rico**: grava `handoffs/history/AAAA-MM-DDTHHMMSSZ.md` (sufixo em colisÃ£o, nunca
  sobrescreve) e copia para `handoffs/latest.md` (decisÃ£o em `context/decisions/2026-09-27-handoff-history.md`).
  Novas seÃ§Ãµes "VerificaÃ§Ã£o" (comando exato, resultado observado, o que nÃ£o rodou) e "Checagem de
  compartilhamento". Deixou de ser sÃ³ chat. Template `template/handoffs/` atualizado.
- **Instalador em modo prÃ©via**: `sync-skills.sh install` mostra CREATE/UNCHANGED/CONFLICT/SYMLINK/SKIP e sÃ³ grava
  com `--apply`; checa todos os destinos antes de escrever (nada parcial); idempotente; recusa skill existente
  diferente sem `--replace`; recusa symlink sempre. Teste novo: `tests/test-sync-skills.sh` (20 casos).
- **CorreÃ§Ã£o**: o destino do Codex passou de `~/.codex/skills` para `~/.agents/skills` (onde o Codex CLI lÃª skills de
  usuÃ¡rio desde 2026-09-24); o `drift` marcava "nÃ£o instalada" falso no Codex.
- **Usar os dois juntos**: `prompts/05-usar-os-dois.md` (quem faz o quÃª, planejar e criticar em no mÃ¡ximo 2 rodadas,
  construir em branch e revisar o diff, meta com condiÃ§Ã£o de parada, handoff/prime entre runtimes) e seÃ§Ã£o nova
  no guia. Sem o nÃ­vel de geraÃ§Ã£o de imagem.
- **Guia trilÃ­ngue**: `guia/en/` e `guia/es/` criados (o guia era sÃ³ PT), seletor PT | EN | ES; `<body>` duplicado
  removido.
- `VERSION` e este `CHANGELOG.md` criados (nÃ£o havia marcador de versÃ£o antes; 1.0.0 = estado atÃ© 2026-09-16).

## 1.0.0 â€” 2026-09-16 (implÃ­cita)

Auditoria, adaptadores, nÃºcleo portÃ¡til, skills canÃ´nicas `prime` e `session-handoff` em 4 destinos,
migrar-projeto, faxina, drift-report, promover-memoria. Sem marcador de versÃ£o na Ã©poca.
