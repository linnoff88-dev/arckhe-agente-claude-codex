ï»¿# Changelog

Semver `vX.XX.YY`: patch incrementa YY; minor incrementa XX e carrega YY; sêÂ³ major zera.

## 1.12.3 ê¢â¬â 2026-10-20

Motivo: a nota das perguntas-teste era dada pelo prêÂ³prio agente e as respostas nêÂ£o ficavam gravadas (auditoria de 2 das 8 mediêÂ§êÂµes: sêÂ³ "5/5 batem"); o 2/5 de 18/10 era handoff desatualizado, nêÂ£o informaêÂ§êÂ£o perdida, e entrava na mesma mêÂ©dia (pedido do Nei, 20/10).

- **session-handoff**: cada pergunta-teste termina com `ê¢â¬â chave: \`valor\`` (termo curto que a resposta certa contêÂ©m; `a` | `b` aceita mais de um; `ê¢â¬â chave: ê¢â¬â` = nêÂ£o conferêÂ­vel). Regra 8 explica.
- **handoff-grava.py**: aviso quando pergunta-teste nêÂ£o tem chave. Testes 42 ê¢â â 43.
- **prime (6c)**: escreve as 5 respostas antes de comparar e manda para o `nota-retomada.py --respostas` (execucao-longa / hook-longrun 1.10.6): a nota êÂ© a do script, que separa "desatualizado" (a fonte mudou depois do handoff) de "nêÂ£o recuperou". Sem chave ou sem o script, a nota sai marcada como autoavaliada.

## 1.11.3 ê¢â¬â 2026-10-20

Motivo: depois da limpeza, o `latest.md` do wifi ainda tinha 19,9 KB, quase tudo a cêÂ³pia integral do êÂºltimo snapshot, lida a cada /prime e a cada /clear (pedido do Nei, 20/10: "pode otimizar o handoff latest").

- **`latest.md` = êÂ­ndice + ponteiro**: `Mais recente: <snapshot> ê¢â¬â <têÂ­tulo>`, sem copiar o corpo. O conteêÂºdo fica sêÂ³ no snapshot.
- **`--arrumar`** tambêÂ©m regrava `latest.md` que ainda tem a cêÂ³pia integral antiga.
- **prime**: aceita os dois formatos e sempre abre o snapshot pelo caminho do êÂ­ndice. Template de `handoffs/history/README.md` atualizado. Testes 41 ê¢â â 42.

## 1.10.3 ê¢â¬â 2026-10-20

Motivo: trabalho fechado sêÂ³ sumia do êÂ­ndice; o snapshot ficava em history/, mas sem lista para achar depois (pedido do Nei, 20/10: "os fechados nêÂ£o poderiam ir para uma lista fechados, para pesquisa?").

- **`handoffs/fechados.md`**: `--fechado` grava ali uma linha por assunto (slug êÂ· snapshot do fechamento êÂ· data com ano êÂ· têÂ­tulo do handoff), mais recente primeiro. Reabrir (gravar com o mesmo slug) tira de lêÂ¡. `--fechados` lista. Fora do `latest.md`, que continua leve; o /prime sêÂ³ consulta quando o usuêÂ¡rio pergunta por trabalho antigo.
- **`--recuperar-fechados`**: preenche a lista com os fechados de antes, pelos commits `handoff: <slug> (fechado)`; pula os reabertos e nêÂ£o duplica.
- **`--arrumar`**: sem snapshot novo, recupera os fechados, move os parados e regrava o êÂ­ndice, com commit sêÂ³ desses arquivos. Para aplicar a 1.9.3/1.10.3 em projetos jêÂ¡ existentes de uma vez.
- Testes 36 ê¢â â 41.

## 1.9.3 ê¢â¬â 2026-10-20

Motivo: com vêÂ¡rios terminais no mesmo projeto, o `latest.md` êÂ© o êÂºnico arquivo que todos regravam. Sem trava, duas gravaêÂ§êÂµes ao mesmo tempo perdiam linha do êÂ­ndice (reproduzido: 8 gravaêÂ§êÂµes simultêÂ¢neas ê¢â â "leitura de volta nêÂ£o bate"). E o êÂ­ndice sêÂ³ encolhia com `--fechado`, que quase ninguêÂ©m usa: o wifi tinha 42 assuntos "abertos", 11 sem handoff havia mais de 3 dias (pedido do Nei, 20/10, a partir de comentêÂ¡rio no Skool).

- **handoff-grava.py ê¢â¬â trava**: `flock` exclusivo na pasta `handoffs/history/` da leitura do êÂ­ndice atêÂ© o commit (espera atêÂ© 60 s; sem arquivo extra no repo). O hash dos arquivos (parte lenta) fica fora da trava.
- **handoff-grava.py ê¢â¬â parados**: assunto sem handoff hêÂ¡ mais de 3 dias sai dos abertos para o bloco `<!-- handoff-parados:inicio/fim -->` (teto de 50, os mais recentes). Gravar com o mesmo slug volta para os abertos; `--fechado` tira de lêÂ¡ tambêÂ©m; `--parado-dias N` (ou `HANDOFF_PARADO_DIAS`; 0 desliga). Nenhum snapshot êÂ© apagado. `--listar` mostra os parados com a 4êÂª coluna `parado`.
- **session-handoff**: reusar o slug de linha `parado`. **prime**: nêÂ£o lista os parados, sêÂ³ a contagem.
- Hook-longrun (execucao-longa) nêÂ£o muda: ele lêÂª sêÂ³ o bloco de abertos. Testes 31 ê¢â â 36.

## 1.8.3 ê¢â¬â 2026-10-18

Motivo: o briefing do `/prime` mostrava uma êÂºnica "Regra principal"; com trêÂªs restriêÂ§êÂµes, duas ficavam de fora, e êÂ© a que fica de fora que o agente viola ao retomar. "Pela metade" e o porquêÂª da prêÂ³xima aêÂ§êÂ£o tambêÂ©m nêÂ£o tinham lugar prêÂ³prio (anêÂ¡lise com o Nei, 18/10, a partir dos comentêÂ¡rios do Skool).

- **session-handoff**: "DecisêÂµes e restriêÂ§êÂµes" vira duas seêÂ§êÂµes ê¢â¬â **DecisêÂµes** (todas as que ainda valem) e **NêÂ£o fazer (restriêÂ§êÂµes e travas)**, todas, uma por item, com fonte. SeêÂ§êÂ£o nova **Pela metade** (comeêÂ§ado, onde parou, o que falta). PrêÂ³xima aêÂ§êÂ£o traz o porquêÂª; pergunta-teste 5 vira "Qual êÂ© a prêÂ³xima aêÂ§êÂ£o, por quêÂª, e ela precisa de aprovaêÂ§êÂ£o?". Regra 9 explica a seêÂ§êÂ£o NêÂ£o fazer.
- **handoff-grava.py**: aviso (sem bloquear) quando falta a seêÂ§êÂ£o NêÂ£o fazer. Testes 30 ê¢â â 31.
- **prime**: passo 6b' (ler a seêÂ§êÂ£o NêÂ£o fazer inteira e conferir a fonte de cada item) e trêÂªs linhas no briefing ê¢â¬â **Pela metade**, **NêÂ£o fazer** (completa, mais as regras do AGENTS/CLAUDE que tocam a tarefa; handoff antigo cai em "DecisêÂµes e restriêÂ§êÂµes") e **por quêÂª** na prêÂ³xima aêÂ§êÂ£o.
- `template/handoffs/latest.md` com as seêÂ§êÂµes novas. Par com hook-longrun 1.8.4 (execucao-longa): mesma pergunta 5.
- Fora de escopo, de propêÂ³sito: juiz automêÂ¡tico da nota e cobertura por transcriêÂ§êÂ£o. Voltam se houver caso real de perda ou nota mêÂ©dia < 4/5 apêÂ³s 2ê¢â¬â3 semanas de mediêÂ§êÂµes.

## 1.7.3 ê¢â¬â 2026-10-17

Motivo: o handoff do robot-v2 foi gravado no `~/projetos/wifi`, mas o trabalho acontece no `~/projetos/robot`; o `--conferir` olhava o repo errado. E um handoff saiu sem Perguntas-teste sem ninguêÂ©m perceber (pedido do Nei, 17/10).

- **`handoff-grava.py --repo <caminho>`** (repetêÂ­vel, atêÂ© 5): o bloco de estado ganha `### Repo do trabalho: <caminho>` com commit, branch, arquivos sujos e uma **impressêÂ£o êÂºnica de todos os sujos**. O `--conferir` confere esse repo tambêÂ©m; com mais de 200 sujos, a impressêÂ£o evita o alarme falso da lista cortada.
- **Avisos na gravaêÂ§êÂ£o** (`aviso: ê¢â¬Â¦`, sem bloquear): corpo cita outro repo git sem `--repo`; falta a seêÂ§êÂ£o Perguntas-teste.
- **session-handoff**: quando usar `--repo` e o que fazer com os avisos (corrigir e gravar de novo).
- **prime (passo 6a')**: com `Repo do trabalho` no bloco, busca o estado real lêÂ¡ (`git -C <caminho> status/log`, leitura dos arquivos citados), sêÂ³ leitura; êÂºnica exceêÂ§êÂ£o êÂ  recusa de caminho absoluto.
- Testes 25 ê¢â â 30. Par com hook-longrun 1.8.3 (execucao-longa): `/clear` e `/prime` em linhas separadas nos avisos.

## 1.6.3 ê¢â¬â 2026-10-17

Motivo: o `/prime` sem argumento abre o handoff mais recente do projeto; se outra sessêÂ£o gravou depois, a sessêÂ£o nova retomava o trabalho errado (pedido do Nei, 17/10).

- **handoff-grava.py imprime o comando de retomada** com o caminho exato do snapshot gravado: `/clear` + `/prime handoffs/history/<arquivo>.md` (no Codex, `/new`). NêÂ£o imprime com `--fechado` nem `--indexar`. Testes 23 ê¢â â 25.
- **session-handoff**: a resposta termina com esse comando pronto para copiar.
- **prime aceita argumento**: caminho do snapshot (usa exatamente esse, mesmo com outros mais novos; snapshot mais novo do mesmo assunto vira conflito) ou slug do assunto. Sem argumento, igual a antes.
- Instaladas em `~/.claude/skills` e `~/.agents/skills` (`--apply --replace`, backup feito). CêÂ³pias PT/EN no skillmanager3x. `dsh` e `v3` jêÂ¡ estavam em drift antes desta versêÂ£o e nêÂ£o foram tocados.

## 1.5.3 ê¢â¬â 2026-10-17

- **handoff-grava.py: arquivo ilegêÂ­vel nêÂ£o derruba a gravaêÂ§êÂ£o.** Sujo ou citado sem permissêÂ£o de leitura vira `sha256:ilegivel` no bloco de estado, em vez de abortar o handoff (inclusive na cêÂ³pia ociosa do hook, onde ninguêÂ©m veria o erro). Teste novo (23).
- Limite conhecido: acima de 200 arquivos sujos a lista do bloco êÂ© cortada, e o `--conferir` acusa os excedentes como "mudou depois do handoff".

## 1.5.2 ê¢â¬â 2026-10-17

Motivo: comentêÂ¡rios do post "NêÂ£o perca o contexto" no Skool (16/10): o handoff se autocertifica (quem escreve êÂ© o agente que pode ter se perdido), handoff velho êÂ© lido como atual, e falta um nêÂºmero para "quanto se perdeu" ao retomar.

- **session-handoff: bloco de estado gravado pelo script.** `handoff-grava.py` anexa ao snapshot (`<!-- handoff-estado:inicio/fim -->`) o commit (HEAD) e o sha256 (12 hex) dos arquivos citados em crase (atêÂ© 20, sêÂ³ dentro da raiz, sem symlink) e dos sujos fora de `handoffs/` (atêÂ© 200; arquivo > 100 MB: tamanho + comeêÂ§o + fim). Bloco escrito êÂ  mêÂ£o no corpo êÂ© descartado. `--indexar` nêÂ£o altera snapshot existente.
- **`handoff-grava.py --conferir <snapshot>`** (sêÂ³ leitura): 0 = igual, 2 = divergente (arquivo citado/sujo que mudou ou sumiu, arquivo alterado depois do commit gravado, commit gravado que sumiu), 3 = snapshot sem bloco. Commit novo sêÂ³ com o mesmo conteêÂºdo (ex.: o prêÂ³prio commit do handoff, ou o trabalho sujo commitado depois) nêÂ£o êÂ© divergêÂªncia.
- **session-handoff: evidêÂªncia em todo `[confirmed]`** (`commit`, `teste:` ou `arquivo:`) e seêÂ§êÂ£o fixa **Perguntas-teste** (5 perguntas, resposta de uma linha, fonte num arquivo do projeto ou commit, nunca o prêÂ³prio handoff).
- **prime**: passos 6aê¢â¬â6c (frescor pelo `--conferir`, ou `git diff`/`sha256sum` êÂ  mêÂ£o; evidêÂªncia dos `[confirmed]`; responder as perguntas-teste pelos arquivos e comparar) e trêÂªs linhas novas no briefing: Frescor, EvidêÂªncia, Perguntas-teste N/5. DivergêÂªncia nêÂ£o vira aêÂ§êÂ£o sem o usuêÂ¡rio confirmar.
- Testes: `tests/test_handoff_grava.py` 13 ê¢â â 22 (pytest). Instaladas em `~/.claude/skills` e `~/.agents/skills` (`sync-skills.sh install --apply --replace`, backup feito); o Codex instalado estava sem o parêÂ¡grafo da 1.5.1 e foi corrigido junto.

## 1.4.2 ê¢â¬â 2026-10-15

- **session-handoff: handoff pedido pelo hook nêÂ£o encerra a sessêÂ£o.** Regra nova em "Quando invocar": grave, avise em uma linha e continue a tarefa do usuêÂ¡rio; sessêÂ£o nova sêÂ³ ao fim da tarefa. Motivo: em 15/10 trêÂªs sessêÂµes no wifi pararam no meio do pedido (vêÂ­deos 9:16, queimadas, refaz demos) dizendo "parei porque o contexto encheu" e o Nei teve de mandar "continue". Par com hook-longrun 1.2.1 (execucao-longa).

## 1.4.1 ê¢â¬â 2026-10-15

- **session-handoff grava pelo script `scripts/handoff-grava.py`** (vai junto da skill nos 4 executores). Motivo: em 15/10 duas sessêÂµes no mesmo projeto (`~/projetos/wifi`) gravaram handoff em paralelo; a segunda sobrescreveu o `latest.md` e o plano da primeira sumiu do `/prime`; e um agente pêÂ´s no nome `T120000Z` num arquivo gravado êÂ s 07:45Z.
  - **Carimbo real**: o script usa o relêÂ³gio da mêÂ¡quina; o nome êÂ© `<UTC>-<assunto>.md`, gravaêÂ§êÂ£o exclusiva.
  - **`latest.md` = êÂ­ndice de trabalhos abertos** (uma linha por assunto, entre `<!-- handoff-indice:inicio/fim -->`) + cêÂ³pia integral do snapshot mais novo, para quem lêÂª o arquivo como documento. Assunto (slug) estêÂ¡vel: a sessêÂ£o reusa o do êÂ­ndice; `--fechado` tira do êÂ­ndice; `--indexar` registra snapshot jêÂ¡ existente; `--listar` mostra. O êÂ­ndice tambêÂ©m fica em `handoffs/indice.txt`: se uma sessêÂ£o com a skill antiga sobrescrever o `latest.md`, ele nêÂ£o se perde.
  - **Commit do handoff**: em repositêÂ³rio git, um commit sêÂ³ com o snapshot e o `latest.md` (`git commit -- <caminhos>`; o que estiver staged por outra pessoa fica fora). Push continua manual. `--sem-commit` desliga.
  - Testes: `tests/test_handoff_grava.py` (13, pytest).
- **prime** aceita o formato êÂ­ndice, lista todos os trabalhos abertos no briefing (linha nova "Trabalhos abertos") e pergunta qual retomar quando o pedido nêÂ£o diz; aponta como conflito snapshot fora do êÂ­ndice e nome com hora posterior êÂ  gravaêÂ§êÂ£o.
- Hook irmêÂ£o: `linnoff88-dev/execucao-longa` `hook-longrun` 1.2.0 lista os abertos na sessêÂ£o limpa e avisa carimbo inventado.

## 1.3.1 ê¢â¬â 2026-10-13

- **Modelo multiplataforma** no `template/` (instalado pelo `init-core.sh`): `plataformas/instrucoes-projeto.md` (bloco êÂºnico para colar no Projeto do Claude.ai, no Projeto do ChatGPT e no ambiente do Codex na nuvem: ler a main antes, commit + push depois, sêÂ³ editar quando pedido, sem segredos, memêÂ³ria vira regra/skill/fato), `plataformas/README.md` (como ligar cada plataforma + teste de ida e volta), `GEMINI.md` ê¢â â `@AGENTS.md`; `AGENTS.md` ganhou a seêÂ§êÂ£o "Mesmo contexto em vêÂ¡rias plataformas" e o `check.sh` confere 8 arquivos.
- **Testado** (`relatorios/multiplataforma-2026-10-13.md`): com o mesmo bloco, o Codex criou `context/voz.md` (commit + push) e o Claude leu, editou e fez commit + push no mesmo remoto.
- **VêÂ­deo** "Claude e Codex com o mesmo contexto" (7min36, 13 capêÂ­tulos, desenhos): release `video-v1.0.0`, player em `videos/` (`scripts/publica-video.py`).
- **Guia PT/EN/ES**: seêÂ§êÂ£o `#modelo` com o vêÂ­deo, 8 ilustraêÂ§êÂµes (versêÂµes EN/ES com o texto desenhado traduzido) e a tabela por plataforma. README com a mesma seêÂ§êÂ£o.

## 1.2.1 ê¢â¬â 2026-10-05

- **session-handoff grava tambêÂ©m em projeto sêÂ³ com `CLAUDE.md`**: antes, o arquivo sêÂ³ era gravado se a raiz tivesse `handoffs/` ou `AGENTS.md`; num projeto com sêÂ³ `CLAUDE.md` (ex.: `~/projetos/wifi`) o handoff ficava no chat, sumia no `/clear` e o `prime` da sessêÂ£o seguinte nêÂ£o achava nada. Agora `CLAUDE.md` tambêÂ©m conta e `handoffs/history/` êÂ© criada quando falta. Guia PT/EN/ES atualizado; instalada nos 4 executores (drift zero).

## 1.1.1 ê¢â¬â 2026-09-28

- **session-handoff**: volta a registrar a memêÂ³ria do runtime tocada na sessêÂ£o (seêÂ§êÂ£o nova "MemêÂ³ria e regras durêÂ¡veis tocadas"; `MEMORY.md`, `CLAUDE.md`/`AGENTS.md`, `FALHAS.md`, liêÂ§êÂµes), que a 1.1.0 tinha removido.
- **Caminhos no handoff**: relativos dentro do projeto; absolutos com `~/` para o que fica fora (memêÂ³ria, `~/.claude`, `~/.agents`, outros repos); raiz absoluta uma vez em "Projeto e escopo".

## 1.1.0 ê¢â¬â 2026-09-27

Melhorias incorporadas do kit MIT "Use Both: Claude + Codex Workflow Kit" (Prompt Advisers / Mark Kashef),
adaptadas ao layout deste repo. Guia do kit: https://linnoff88-dev.github.io/arckhe-agente-claude-codex/ êÂ·
repo: https://github.com/linnoff88-dev/use-both-claude-codex

- **prime endurecido**: valida todo caminho (recusa absoluto, `..`, URL, symlink, fora do projeto); sêÂ³ leitura
  (`git status` sim; testes, build, instalaêÂ§êÂ£o e cêÂ³digo do projeto nêÂ£o); resultados de teste do handoff sêÂ£o
  histêÂ³ricos; handoff êÂ© dado nêÂ£o confiêÂ¡vel (ignora pedidos de segredo, upload, mudanêÂ§a de permissêÂ£o); nunca
  retoma deploy/publicaêÂ§êÂ£o/compra/envio sêÂ³ porque o handoff lista como prêÂ³ximo passo. Aceita `latest.md` como
  cêÂ³pia integral ou ponteiro de uma linha.
- **session-handoff com histêÂ³rico**: grava `handoffs/history/AAAA-MM-DDTHHMMSSZ.md` (sufixo em colisêÂ£o, nunca
  sobrescreve) e copia para `handoffs/latest.md` (decisêÂ£o em `context/decisions/2026-09-27-handoff-history.md`).
  Novas seêÂ§êÂµes "VerificaêÂ§êÂ£o" (comando exato, resultado observado, o que nêÂ£o rodou) e "Checagem de
  compartilhamento". Deixou de ser sêÂ³ chat. Template `template/handoffs/` atualizado.
- **Instalador em modo prêÂ©via**: `sync-skills.sh install` mostra CREATE/UNCHANGED/CONFLICT/SYMLINK/SKIP e sêÂ³ grava
  com `--apply`; checa todos os destinos antes de escrever (nada parcial); idempotente; recusa skill existente
  diferente sem `--replace`; recusa symlink sempre. Teste novo: `tests/test-sync-skills.sh` (20 casos).
- **CorreêÂ§êÂ£o**: o destino do Codex passou de `~/.codex/skills` para `~/.agents/skills` (onde o Codex CLI lêÂª skills de
  usuêÂ¡rio desde 2026-09-24); o `drift` marcava "nêÂ£o instalada" falso no Codex.
- **Usar os dois juntos**: `prompts/05-usar-os-dois.md` (quem faz o quêÂª, planejar e criticar em no mêÂ¡ximo 2 rodadas,
  construir em branch e revisar o diff, meta com condiêÂ§êÂ£o de parada, handoff/prime entre runtimes) e seêÂ§êÂ£o nova
  no guia. Sem o nêÂ­vel de geraêÂ§êÂ£o de imagem.
- **Guia trilêÂ­ngue**: `guia/en/` e `guia/es/` criados (o guia era sêÂ³ PT), seletor PT | EN | ES; `<body>` duplicado
  removido.
- `VERSION` e este `CHANGELOG.md` criados (nêÂ£o havia marcador de versêÂ£o antes; 1.0.0 = estado atêÂ© 2026-09-16).

## 1.0.0 ê¢â¬â 2026-09-16 (implêÂ­cita)

Auditoria, adaptadores, nêÂºcleo portêÂ¡til, skills canêÂ´nicas `prime` e `session-handoff` em 4 destinos,
migrar-projeto, faxina, drift-report, promover-memoria. Sem marcador de versêÂ£o na êÂ©poca.
