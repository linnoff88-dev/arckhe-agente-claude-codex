ï»¿# agente-claude-codex

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Agente Claude ê¢â â Codex: migre ou fique agnêÂ³stico](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

Kit pra migrar um setup Claude Code pro Codex **ou** deixar o trabalho independente de modelo: separar o "cêÂ©rebro" (contexto, decisêÂµes, tarefas, handoffs, skills) do executor (Claude, Codex, Gemini, local).

Baseado na newsletter "Como migrar do Claude para o Codex ê¢â¬â ou ficar independente de modelo" e na prompt library "Model-agnostic workspaces" (07 SEP 2026). Leia `PLANO.md` pra entender a anêÂ¡lise e o piloto recomendado.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## NêÂ£o tem interface grêÂ¡fica

êâ° um kit de linha de comando (bash) mais arquivos Markdown. TrêÂªs formas de usar:

1. **Scripts** (`scripts/`): auditar, adaptar, instalar nêÂºcleo, portar skill, provar. êâ° o caminho principal, descrito abaixo.
2. **Prompts** (`prompts/`): os mega-prompts A e B em texto copiêÂ¡vel, pra colar num agente (Claude Code, Codex, outro) e fazer a migraêÂ§êÂ£o conversando. Comece sempre com `MODE: audit`.
3. **Template** (`template/`): o nêÂºcleo portêÂ¡til pra copiar em qualquer projeto, mesmo sem rodar os scripts.

## PrêÂ©-requisitos

| Ferramenta | Pra quêÂª | Como conferir |
|---|---|---|
| Claude Code | fonte da migraêÂ§êÂ£o (`~/.claude/skills`, `CLAUDE.md`) | `claude --version` |
| Codex CLI | destino (`~/.agents/skills`, `AGENTS.md`) | `codex --version` e `codex doctor` |
| polyskill | portar skill com fonte êÂºnica pros dois runtimes | `npm i -g polyskill` |
| bash, git, python3 | os scripts usam sêÂ³ isso | jêÂ¡ vem no Linux/macOS |

Sem Claude ou Codex instalado, o passo correspondente êÂ© marcado como **nêÂ£o rodado**, nêÂ£o falha.

## Passo a passo

### 0. Clonar e diagnosticar o ambiente

```bash
git clone https://github.com/linnoff88-dev/agente-claude-codex
cd agente-claude-codex
scripts/doctor.sh
```

Responde "meu ambiente estêÂ¡ pronto?" antes de qualquer coisa. Confere git, python3, node, Claude Code (skills, CLAUDE.md, hooks), Codex CLI (skills, config, sandbox, MCP), polyskill e os arquivos do prêÂ³prio kit. Cada item sai como `[ok]`, `[aviso]` (funciona, com limitaêÂ§êÂ£o) ou `[FALTA]` (essencial, com o comando pra resolver). Somente leitura; sai com cêÂ³digo 1 se faltar algo essencial.

### 1. Auditar o que existe (somente leitura)

```bash
scripts/audit.sh
```

Produz `relatorios/auditoria-<data>.md` com: versêÂµes, quantidade de skills / comandos / subagentes / hooks / MCP em cada runtime, e a matriz de cada skill que existe sêÂ³ no Claude classificada como **reutilizêÂ¡vel** (Markdown puro), **adaptador** (depende de MCP ou plugin do Claude), **nativo** (depende de hook) ou **nêÂ£o resolvido**. Nada em `~/.claude` ou `~/.codex` êÂ© alterado.

### 2. Separar as instruêÂ§êÂµes portêÂ¡teis do resêÂ­duo Claude

```bash
scripts/adapt-instructions.sh ~/projetos/meu-projeto
```

LêÂª o `CLAUDE.md` do projeto e grava dois arquivos ao lado, sem sobrescrever nada:

- `AGENTS.proposto.md`: regras portêÂ¡teis, com ordem de leitura no topo (Codex, Gemini e OpenCode leem `AGENTS.md`).
- `CLAUDE.proposto.md`: `@AGENTS.md` mais sêÂ³ o que êÂ© especêÂ­fico do Claude Code (plugins, hooks, AskUserQuestion).

Revise, renomeie pra `AGENTS.md` e `CLAUDE.md`. AtenêÂ§êÂ£o: menêÂ§êÂµes a `CLAUDE.md` de outros projetos tambêÂ©m sêÂ£o renomeadas; confira.

### 3. Instalar o nêÂºcleo portêÂ¡til no projeto

```bash
scripts/init-core.sh ~/projetos/meu-projeto
```

Copia `template/` sem sobrescrever o que jêÂ¡ existe e lista o que criou e o que manteve. Depois preencha:

| Arquivo | O que vai | Quem atualiza |
|---|---|---|
| `AGENTS.md` | regras estêÂ¡veis + ordem de leitura | humano |
| `context/overview.md` | o que êÂ©, fatos verificados (com fonte e data), preferêÂªncias, hipêÂ³teses | agente, ao promover fato |
| `context/current-state.md` | o que funciona e o que estêÂ¡ pendente | agente, fim de sessêÂ£o |
| `context/sources.md` | de onde vem cada informaêÂ§êÂ£o e regra de refresh | humano |
| `context/decisions/` | uma decisêÂ£o aceita por arquivo | humano |
| `tasks/current.md` | objetivo, dono, critêÂ©rio de pronto, prêÂ³xima aêÂ§êÂ£o | humano define, agente marca |
| `handoffs/latest.md` | continuaêÂ§êÂ£o pra prêÂ³xima sessêÂ£o (cêÂ³pia do êÂºltimo snapshot) | agente, fim de sessêÂ£o |
| `handoffs/history/` | um snapshot por handoff, `AAAA-MM-DDTHHMMSSZ.md`, nunca sobrescrito | agente, fim de sessêÂ£o |

Esses nomes sêÂ£o convenêÂ§êÂ£o: nenhum runtime os carrega sozinho. O `AGENTS.md` do template jêÂ¡ diz ao agente pra ler nessa ordem.

### 4. Portar uma skill com fonte êÂºnica (quatro destinos)

```bash
scripts/sync-skills.sh targets                        # claude, codex, dsh (dsh-sandbox), v3 (openpcbotv3): existem?
scripts/sync-skills.sh import session-handoff         # ~/.claude/skills/<skill> ê¢â â skills/<skill>/ (formato polyskill)
scripts/sync-skills.sh build                          # gera skills/*/dist/claude e dist/codex
scripts/sync-skills.sh install session-handoff --all  # PRêâ°VIA: CREATE / UNCHANGED / CONFLICT / SYMLINK / SKIP por destino
scripts/sync-skills.sh install session-handoff --all --apply            # grava (sêÂ³ se nenhum destino tiver conflito)
scripts/sync-skills.sh install session-handoff --all --apply --replace  # troca versêÂ£o antiga, com backup
scripts/sync-skills.sh drift                          # [ok] / [DRIFT] / [nêÂ£o instalada] por destino
scripts/sync-skills.sh mirror formato-curso-v5 --dsh  # skill cuja fonte mora em outro repo: espelha e vigia
scripts/sync-skills.sh mirror-drift                   # drift das espelhadas
```

O kit jêÂ¡ traz duas skills canêÂ´nicas em `skills/`: `session-handoff` (escreve o handoff no fim da sessêÂ£o) e `prime` (lêÂª AGENTS.md, context/, tasks/ e handoffs/ antes de agir e devolve um briefing com fontes). Juntas, sêÂ£o o ciclo diêÂ¡rio. O `install` êÂ© **prêÂ©via por padrêÂ£o**: mostra o destino e o estado de cada runtime e sêÂ³ grava com `--apply`. Ele checa todos os destinos antes de escrever qualquer um (nada parcial), êÂ© idempotente (skill igual = `UNCHANGED`, nada êÂ© regravado), recusa sobrescrever skill existente diferente (`CONFLICT`) a menos que vocêÂª passe `--replace`, e recusa sempre destino que seja ou contenha symlink. Backups do `--replace` vêÂ£o para `~/.claude/skills-backup/` e `~/.agents/skills-backup/`, nunca dentro da pasta de skills. O destino do Codex êÂ© `~/.agents/skills` (onde o Codex CLI lêÂª skills de usuêÂ¡rio).

Teste automatizado do instalador (HOME temporêÂ¡rio, nêÂ£o toca nos seus runtimes):

```bash
tests/test-sync-skills.sh   # 20 casos: prêÂ©via, apply, idempotêÂªncia, conflito sem instalaêÂ§êÂ£o parcial, --replace, symlinks
```

### 5. Provar com sessêÂ£o nova em cada runtime

```bash
scripts/readback-test.sh ~/projetos/meu-projeto both
```

Abre uma sessêÂ£o nova no Claude (`claude -p`) e no Codex (`codex exec`) dentro do projeto e faz as 5 perguntas de continuidade: objetivo e critêÂ©rio de pronto, uma regra com o arquivo de origem, êÂºltima decisêÂ£o aceita, prêÂ³xima aêÂ§êÂ£o, conflitos ou acesso faltando. Salva a resposta bruta em `relatorios/readback-<runtime>-<data>.md`.

AprovaêÂ§êÂ£o êÂ© sua, lendo o texto: as respostas citam `AGENTS.md`, `tasks/current.md` e `handoffs/latest.md`, e a prêÂ³xima aêÂ§êÂ£o bate com a tarefa. Arquivo existir nêÂ£o êÂ© prova; o agente ter lido e usado êÂ©.

### 6. Migrar um projeto inteiro de uma vez

```bash
scripts/migrar-projeto.sh ~/projetos/<seu-projeto> --faxina            # audit: propostas + relatêÂ³rio, nada muda
scripts/migrar-projeto.sh ~/projetos/<seu-projeto> --aplicar            # renomeia, instala nêÂºcleo, check, readback nos dois
```

### 7. Promover memêÂ³ria para o contexto (com aprovaêÂ§êÂ£o)

```bash
scripts/promover-memoria.sh ~/projetos/<seu-projeto> --so-listar        # o que o Claude guardou desse projeto
scripts/promover-memoria.sh ~/projetos/<seu-projeto> --n 3              # um runtime propêÂµe 3 fatos com fonte e data
scripts/promover-memoria.sh ~/projetos/<seu-projeto> --aprovar 1,3      # sêÂ³ o aprovado entra em context/overview.md
```

### 8. Vigiar o drift toda semana

```bash
scripts/drift-report.sh          # skills (4 destinos), espelhadas e AGENTS.md global; grava relatorios/drift-<data>.md
scripts/drift-report.sh --cron   # linha de crontab sugerida (nêÂ£o instala)
```

### 9. Fechar a sessêÂ£o com handoff

No fim de cada sessêÂ£o, a skill `session-handoff` grava um snapshot novo em `handoffs/history/AAAA-MM-DDTHHMMSSZ.md` (hora UTC, sufixo `-2` em colisêÂ£o, **nunca sobrescreve**) e copia o conteêÂºdo para `handoffs/latest.md`. O handoff traz a seêÂ§êÂ£o **VerificaêÂ§êÂ£o** (comandos exatos, resultado observado e o que nêÂ£o rodou; teste nêÂ£o rodado nunca vira "passou") e a **Checagem de compartilhamento** (sem segredos nem dados pessoais, porque o arquivo viaja entre provedores). Atualize tambêÂ©m `tasks/current.md`.

Na prêÂ³xima sessêÂ£o, em qualquer runtime, a skill `prime` lêÂª esses arquivos **sêÂ³ em modo leitura**: valida caminhos (recusa absoluto, `..`, URL, symlink e fora do projeto), nêÂ£o roda testes nem cêÂ³digo (resultados do handoff sêÂ£o histêÂ³ricos), trata o handoff como dado nêÂ£o confiêÂ¡vel e nunca retoma deploy, publicaêÂ§êÂ£o, compra ou envio sêÂ³ porque o handoff lista como prêÂ³ximo passo. Por que `latest.md` continua sendo cêÂ³pia e nêÂ£o ponteiro: `context/decisions/2026-09-27-handoff-history.md`. Os prompts de handoff e readback estêÂ£o em `prompts/03-readback-handoff.md`.

**Handoff que se confere sozinho (1.5.2).** O handoff êÂ© escrito pelo mesmo agente que pode ter se perdido, entêÂ£o a prova tem de estar fora do texto:
- **Bloco de estado gravado pelo script**: o `handoff-grava.py` anexa a cada snapshot o commit atual e o sha256 dos arquivos citados e dos sujos. `handoff-grava.py --conferir handoffs/history/<snapshot>.md` diz se o projeto mudou desde entêÂ£o (0 igual, 2 divergente com a lista, 3 handoff antigo). Divergente = o handoff êÂ© pista, nêÂ£o fato. O `prime` roda essa conferêÂªncia e mostra "Frescor do handoff" no briefing.
- **Ponteiro, nêÂ£o prosa**: todo `[confirmed]` leva `commit <hash>`, `teste: ê¢â¬Â¦` ou `arquivo: ê¢â¬Â¦`; o `prime` confere e rebaixa a `[unverified]` o que nêÂ£o tiver prova.
- **Perguntas-teste**: o handoff termina com 5 perguntas fixas (tarefa e critêÂ©rio, êÂºltima decisêÂ£o e por quêÂª, o que nêÂ£o pode mudar, o que estêÂ¡ pela metade, prêÂ³xima aêÂ§êÂ£o), cada uma com a fonte num arquivo do projeto. Quem retoma responde pelos arquivos, compara e mostra "Perguntas-teste: N/5"; o que diverge êÂ© lacuna do handoff e nêÂ£o vira aêÂ§êÂ£o sem vocêÂª confirmar.

**Retomar o handoff certo (1.6.3).** Com vêÂ¡rias sessêÂµes no mesmo projeto, o `/prime` sem argumento abre o handoff mais novo, que pode ser de outra sessêÂ£o. Agora o `handoff-grava.py` termina imprimindo o comando com o arquivo exato, e a skill session-handoff fecha a resposta com ele:
```
/clear                                              # no Codex: /new
/prime handoffs/history/2026-10-17T183328Z-robot.md
```
O `prime` aceita esse caminho (usa exatamente esse snapshot; se houver um mais novo do mesmo assunto, avisa como conflito) ou o assunto (`/prime robot`). Sem argumento, lista os trabalhos abertos como antes.

**Trabalho em outro repo (1.7.3).** Se a sessêÂ£o estêÂ¡ aberta num projeto mas edita outro (ex.: aberta no `wifi`, trabalhando no `robot`), grave com `--repo ~/projetos/robot`: o bloco de estado guarda tambêÂ©m o commit e os arquivos alterados desse repo, o `--conferir` confere os dois, e o `prime` busca o estado real lêÂ¡ quando precisar. O script avisa (`aviso: ê¢â¬Â¦`) quando o corpo cita outro repo sem `--repo` e quando falta a seêÂ§êÂ£o Perguntas-teste.

**Nota de retomada pelo script (1.12.3).** Cada pergunta-teste leva uma chave curta; o `nota-retomada.py` (execucao-longa) dêÂ¡ a nota, guarda as respostas e separa handoff desatualizado de informaêÂ§êÂ£o perdida. O agente nêÂ£o se corrige mais.

**`latest.md` leve (1.11.3).** O êÂ­ndice traz sêÂ³ um ponteiro para o snapshot mais novo, sem copiar o corpo (medido: wifi 19,9 ê¢â â 4,8 KB; reel7etapas 22,2 ê¢â â 0,7 KB; r7ex 14,3 ê¢â â 0,6 KB).

**Lista de fechados (1.10.3).** Trabalho fechado vai para `handoffs/fechados.md` (slug, snapshot, data e têÂ­tulo), para pesquisar depois; `--recuperar-fechados` traz os antigos pelo log do git e `--arrumar` aplica parados + fechados num projeto existente de uma vez.

**êÂndice com trava e parados (1.9.3).** VêÂ¡rios terminais gravando handoff ao mesmo tempo esperam a vez (`flock`) em vez de um apagar a linha do outro, e assunto sem handoff hêÂ¡ mais de 3 dias sai dos abertos para **Parados** (volta ao gravar de novo com o mesmo slug; nada êÂ© apagado).

**NêÂ£o fazer completo (1.8.3).** O handoff separa **DecisêÂµes** de **NêÂ£o fazer (restriêÂ§êÂµes e travas)**, esta com todas as restriêÂ§êÂµes, uma por item e com fonte, e ganha **Pela metade** e o porquêÂª da prêÂ³xima aêÂ§êÂ£o. O `prime` mostra a lista NêÂ£o fazer inteira no briefing (nêÂ£o uma regra sêÂ³); o script avisa quando a seêÂ§êÂ£o falta.

## Usar por prompt, sem scripts

| Arquivo | Quando usar |
|---|---|
| `prompts/01-migrate-claude.md` | Prompt A: vocêÂª jêÂ¡ tem um setup Claude e quer levar partes selecionadas pro Codex |
| `prompts/02-build-agnostic-workspace.md` | Prompt B: criar ou adaptar um projeto pra ser portêÂ¡til entre ferramentas (com add-ons pessoal / cliente) |
| `prompts/03-readback-handoff.md` | prompts curtos de verificaêÂ§êÂ£o e de handoff |
| `prompts/04-quickstart-exemplos.md` | versêÂµes curtas em modo audit e exemplos preenchidos |
| `prompts/05-usar-os-dois.md` | usar Claude e Codex juntos: quem faz o quêÂª, planejar e criticar (mêÂ¡x. 2 rodadas), construir em branch e revisar o diff, meta com condiêÂ§êÂ£o de parada, handoff/prime entre runtimes. Adaptado do kit MIT "Use Both" (Prompt Advisers / Mark Kashef): [guia](https://linnoff88-dev.github.io/ êÂ· [repo](https://github.com/linnoff88-dev/use-both-claude-codex) |

Preencha os campos entre colchetes, mantenha `MODE: audit` na primeira rodada, leia o plano que o agente devolve, e sêÂ³ entêÂ£o rode de novo com `MODE: implement`.

## Um contexto, vêÂ¡rias plataformas (vêÂ­deo + modelo pronto)

[![Claude e Codex com o mesmo contexto: vêÂ­deo de 7min36 com desenhos](videos/poster.jpg)](https://linnoff88-dev.github.io/

**VêÂ­deo:** [Claude e Codex com o mesmo contexto](https://linnoff88-dev.github.io/ (7min36, PT, legendas, 13 capêÂ­tulos). Em desenhos: do que o contexto êÂ© feito, nêÂ­vel 1 no computador, nêÂ­vel 2 na nuvem (GitHub privado), as instruêÂ§êÂµes do projeto e como trocar de IA sem refazer nada.

| | |
|---|---|
| ![A camada de contexto portêÂ¡til](guia/assets/il/02-camada.jpg) | ![Ida e volta: o Codex cria, o Claude edita](guia/assets/il/11b-ida-volta.jpg) |
| ![As instruêÂ§êÂµes do projeto](guia/assets/il/10a-instrucoes.jpg) | ![O que viaja e o que nêÂ£o viaja](guia/assets/il/13a-mala.jpg) |

**Modelo pronto** (`template/`, instalado pelo `scripts/init-core.sh`): o contexto mora num GitHub **privado** e cada IA sêÂ³ ganha acesso, as mesmas instruêÂ§êÂµes e um teste.

- `template/plataformas/instrucoes-projeto.md` ê¢â¬â o bloco êÂºnico para colar no Projeto do Claude.ai, no Projeto do ChatGPT e no ambiente do Codex na nuvem (ler a main antes, commit + push depois, sêÂ³ editar quando pedido, sem segredos, memêÂ³ria vira skill/regra/fato).
- `template/plataformas/README.md` ê¢â¬â como ligar cada plataforma (Claude Code, Codex, Gemini CLI, Claude.ai, ChatGPT, Codex na nuvem) e o teste de ida e volta.
- `template/CLAUDE.md` e `template/GEMINI.md` sêÂ³ apontam para `AGENTS.md`; `scripts/check.sh` confere 8 arquivos.

```bash
scripts/init-core.sh ~/projetos/minhaempresa-contexto
bash ~/projetos/minhaempresa-contexto/scripts/check.sh
```

Testado em 13/10/2026: com o mesmo bloco de instruêÂ§êÂµes, o Codex criou `context/voz.md` (commit + push) e o Claude leu, editou e fez commit + push no mesmo remoto. Os conectores do Claude.ai e do ChatGPT seguem o mesmo bloco, mas dependem da conta de cada um: faêÂ§a o teste de ida e volta ao ligar. IlustraêÂ§êÂµes em EN/ES no guia (`guia/en/`, `guia/es/`).

## O que jêÂ¡ foi testado nesta mêÂ¡quina (2026-09-13 e 2026-09-16)

| Passo | Resultado |
|---|---|
| doctor.sh | passou (2 avisos: sem MCP no Codex, Codex CLI sem import) |
| audit.sh | passou: 89 skills sêÂ³ no Claude (71 reutilizêÂ¡veis, 15 adaptador, 2 nativo, 1 sem SKILL.md) |
| adapt-instructions.sh | passou em dry-run no CLAUDE.md global (71 linhas portêÂ¡teis, 7 resêÂ­duo) |
| init-core.sh + check.sh em clone isolado | passou |
| readback-test.sh neste repo | passou no Codex e no Claude, com as respostas em `relatorios/` |
| sync-skills.sh (2026-09-16) | passou: session-handoff e prime instaladas em claude, codex, dsh e v3, drift zero; 3 skills espelhadas no dsh sem drift |
| Fase 0 (2026-09-16) | passou: `~/.codex/AGENTS.md` gerado; sessêÂ£o nova do Codex citou autor, keys e regra de ritmo com arquivo e linha; magnific e metricool registrados no Codex (login OAuth pendente: `codex mcp login <nome>`) |
| prime em sessêÂ£o nova do Codex (2026-09-16) | passou: briefing com fontes e apontou 3 contradiêÂ§êÂµes reais entre handoff e tarefa |
| migrar-projeto.sh em audit no wifi (2026-09-16) | passou (relatêÂ³rio em relatorios/) |
| promover-memoria.sh com 50 memêÂ³rias (2026-09-16) | passou: 3 fatos propostos, 1 aprovado entrou no overview de teste |
| drift-report.sh (2026-09-16) | passou: sem drift |
| tests/test-sync-skills.sh (2026-09-27) | passou: 20/20 (instalador em modo prêÂ©via) |
| readback-test.sh codex (2026-09-27, v1.1.0) | passou: citou tasks/current.md, AGENTS.md, a decisêÂ£o de 2026-09-27 e handoffs/latest.md; conferiu latest = snapshot em handoffs/history/ |

## Cache, handoff automêÂ¡tico e compactaêÂ§êÂ£o: como funciona

**Quanto custa voltar a uma sessêÂ£o parada.** A cada mensagem, o Claude Code reenvia a conversa inteira. Com o cache quente (atêÂ© ~1 h desde a êÂºltima resposta), essa releitura sai por ~10% do preêÂ§o normal de entrada. Depois de 1 h o cache vence: a prêÂ³xima mensagem reprocessa tudo e grava o cache de novo (~2êâ o preêÂ§o normal, cerca de 20êâ uma mensagem com cache quente). Numa sessêÂ£o em 48% do contexto, sêÂ£o ~480 mil tokens relidos de uma vez. Na assinatura isso nêÂ£o vira dinheiro, mas sai da cota de uso (limite de 5 h e semanal). Paga-se uma vez sêÂ³: as mensagens seguintes voltam a ser baratas.

**Por isso o handoff tem hora certa.** Gravado com o cache quente, o handoff custa uma mensagem barata. Pedido depois que o cache venceu, ele prêÂ³prio paga a releitura cheia. O `/compact` custa o mesmo, porque tambêÂ©m lêÂª tudo. Se o trabalho jêÂ¡ estêÂ¡ em arquivos (commits, pendêÂªncias, CLAUDE.md), dêÂ¡ para fazer `/clear` + `/prime` sem handoff, e sai barato, porque o prime lêÂª sêÂ³ o necessêÂ¡rio. SêÂ³ vale pagar a releitura quando hêÂ¡ decisêÂµes que ficaram apenas na conversa.

**Handoff automêÂ¡tico por ociosidade.** O agente sêÂ³ roda quando chega uma mensagem, e os hooks disparam por evento, nêÂ£o por relêÂ³gio: sem ajuda, nada grava o handoff enquanto vocêÂª estêÂ¡ em outra coisa. O hook `tools/hook-longrun.py` do projeto [execucao-longa](https://github.com/linnoff88-dev/execucao-longa) resolve isso no evento `Stop`, gravando com o `handoff-grava.py` da skill `session-handoff` deste kit:

1. Ao fim de cada resposta, com contexto ê¢â°Â¥ 200 mil tokens (~20% da janela de 1M) e a pasta `handoffs/` no projeto, agenda um timer (`systemd-run --user`, um por sessêÂ£o, refeito a cada resposta) para daqui a 45 min.
2. Quando o timer dispara, o hook confere trêÂªs coisas: a sessêÂ£o continua parada, nêÂ£o hêÂ¡ handoff desta sessêÂ£o gravado atêÂ© 5 min antes da êÂºltima resposta, e o cache ainda vale (< 55 min).
3. Se as trêÂªs baterem, grava o handoff numa **cêÂ³pia** da sessêÂ£o (`claude -p --resume --fork-session`, mesmo modelo, pela assinatura). A cêÂ³pia lêÂª com o cache quente e sêÂ³ pode rodar o `handoff-grava.py` e ler arquivos. A sessêÂ£o aberta nêÂ£o êÂ© tocada.
4. Cada conferêÂªncia fica registrada em `~/.local/state/execucao-longa/ocioso.log` (gravou, ou por que nêÂ£o gravou).

**Linha do tempo de uma sessêÂ£o parada:**

| Tempo parado | O que acontece |
|---|---|
| 0 | a resposta termina e o timer de 45 min êÂ© agendado |
| 3ê¢â¬â12 min | se vocêÂª trocou de foco, o Claude Code grava um "resumo de ausêÂªncia" (`away_summary`) na conversa; isso **nêÂ£o** conta como atividade |
| 45 min | handoff gravado na cêÂ³pia, com o cache quente |
| ~54 min | o Claude Code compacta sozinho por ociosidade (sêÂ³ acima de ~200 mil tokens), ainda com o cache quente |
| 60 min | o cache vence |
| ao voltar | se compactou: a conversa segue do resumo, barata, e o hook pede para reler o handoff junto. Se nêÂ£o compactou e passou de 60 min: o hook segura a primeira mensagem uma vez (funêÂ§êÂ£o `pausa` do hook) e mostra `/clear` + `/prime <handoff desta sessêÂ£o>` |

**Por que 45 min e nêÂ£o 50.** A compactaêÂ§êÂ£o por ociosidade vem entre 53 e 58 min, e a cêÂ³pia leva 30ê¢â¬â60 s mais a partida do Claude. Aos 50 min ela pode chegar depois do resumo ou passar do limite de 55 min do cache. O custo êÂ© o mesmo a qualquer hora antes de 1 h (uma leitura com o cache quente); 45 deixa folga.

**A compactaêÂ§êÂ£o automêÂ¡tica nêÂ£o substitui o handoff.** O resumo perde detalhe (decisêÂµes, arquivos, o que nêÂ£o fazer), e ela nem sempre acontece. Em 18/10/2026, uma sessêÂ£o parada com 480 mil tokens nêÂ£o foi compactada, e a volta pagou a releitura cheia. O handoff aos 45 min êÂ© a proteêÂ§êÂ£o; a compactaêÂ§êÂ£o êÂ© bêÂ´nus quando vem.

**O que jêÂ¡ fez o handoff automêÂ¡tico falhar** (corrigido na 1.8.5 e na 1.8.6):

- **Data do arquivo.** O Claude Code acrescenta linhas sem carimbo depois da resposta, e o hook lia isso como "a sessêÂ£o andou". Agora ele decide pela êÂºltima linha com carimbo.
- **Troca de foco e `/exit`.** O `away_summary` e os comandos locais têÂªm carimbo e tambêÂ©m pareciam atividade: 7 sessêÂµes de 16/10 ficaram sem handoff. Agora sêÂ³ contam mensagens do usuêÂ¡rio e respostas do agente.
- **Handoff velho contando como recente.** Um handoff das 07:38 cobria uma resposta das 08:06, e a meia hora final se perdia. Agora sêÂ³ vale o handoff gravado atêÂ© 5 min antes da êÂºltima resposta. Se o cache vencer com um handoff automêÂ¡tico anterior ao êÂºltimo trabalho, o aviso diz isso, em vez de "nenhum handoff".

| VariêÂ¡vel | PadrêÂ£o | Efeito |
|---|---|---|
| `LONGRUN_OCIOSO_MIN` | `45` | minutos parado antes de gravar (nêÂ£o passe de ~45) |
| `LONGRUN_OCIOSO_TOKENS` | `200000` | contexto mêÂ­nimo para gravar; `0` desliga |
| `LONGRUN_CACHE_MIN` | `55` | depois disso a cêÂ³pia nêÂ£o roda (o cache jêÂ¡ estaria frio) |

## O que tem aqui

| Pasta | ConteêÂºdo |
|---|---|
| `PLANO.md` | anêÂ¡lise dos docs + auditoria desta mêÂ¡quina + passos e critêÂ©rios de aceite |
| `prompts/` | Prompt A, Prompt B, readback/handoff, quick-starts, usar os dois juntos, em texto copiêÂ¡vel |
| `scripts/doctor.sh` | diagnêÂ³stico do ambiente: ok / aviso / falta, com o que instalar |
| `scripts/audit.sh` | inventêÂ¡rio somente leitura Claude x Codex ê¢â â matriz reutilizêÂ¡vel / adaptador / nativo |
| `scripts/adapt-instructions.sh` | CLAUDE.md ê¢â â AGENTS.md (portêÂ¡til) + CLAUDE.md (`@AGENTS.md` + resêÂ­duo) |
| `scripts/init-core.sh` | copia `template/` pra um projeto sem sobrescrever nada existente |
| `scripts/sync-skills.sh` | import / build / install (prêÂ©via por padrêÂ£o, `--apply` para gravar) / drift de skills via polyskill (uma fonte canêÂ´nica) |
| `tests/test-sync-skills.sh` | teste automatizado do instalador em HOME temporêÂ¡rio |
| `scripts/readback-test.sh` | teste de continuidade: sessêÂ£o nova em cada runtime responde as 5 perguntas |
| `scripts/migrar-projeto.sh` | encadeia adapt ê¢â â init-core ê¢â â check ê¢â â readback num projeto e grava `relatorios/migracao-<projeto>.md` (audit por padrêÂ£o, `--aplicar` para valer) |
| `scripts/faxina.sh` | classifica cada seêÂ§êÂ£o de um CLAUDE.md longo: fica no AGENTS.md, vira `context/`, ou êÂ© resêÂ­duo |
| `scripts/drift-report.sh` | relatêÂ³rio de drift: skills canêÂ´nicas nos 4 destinos, skills espelhadas e AGENTS.md global; `--cron` mostra a linha semanal |
| `scripts/drift-instructions.sh` | avisa quando `~/.claude/CLAUDE.md` mudou depois do `~/.codex/AGENTS.md` ou quando falta regra portêÂ¡til lêÂ¡ |
| `scripts/promover-memoria.sh` | lista a memêÂ³ria nativa do Claude de um projeto, um runtime propêÂµe atêÂ© N fatos com fonte e data, e sêÂ³ `--aprovar` grava no `context/overview.md` |
| `skills/` | skills canêÂ´nicas em formato polyskill: `session-handoff` (escreve o handoff) e `prime` (lêÂª o contexto antes de agir) |
| `template/` | nêÂºcleo portêÂ¡til (AGENTS.md, CLAUDE.md, context/, tasks/, handoffs/, .agents/skills/, scripts/check.sh) |
| `relatorios/` | saêÂ­da das auditorias e readbacks |
| `context/`, `tasks/`, `handoffs/` | o prêÂ³prio repo usa o nêÂºcleo que propêÂµe |
| `FALHAS.md` | uma linha por falha corrigida |
| `VERSION`, `CHANGELOG.md` | versêÂ£o semver do kit e o que mudou em cada uma |
| `docs/` | material de origem (local, fora do git) |

## Regras

- Modo audit antes de implement. Nada em `~/.claude` ou `~/.codex` êÂ© copiado em massa ou apagado.
- Instalar skill êÂ© prêÂ©via por padrêÂ£o; sêÂ³ grava com `--apply`, e sêÂ³ sobrescreve com `--replace` (com backup).
- Segredos nunca entram no repo; keys sêÂ£o referenciadas, nêÂ£o copiadas.
- Todo check êÂ© marcado passou, falhou ou nêÂ£o rodado. Sem evidêÂªncia, conta como nêÂ£o rodado.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>