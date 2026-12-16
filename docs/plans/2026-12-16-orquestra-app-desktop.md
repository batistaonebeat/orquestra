# orquestra no app desktop — Plano de implementação

> **Para agentes:** SUB-SKILL OBRIGATÓRIA: superpowers:subagent-driven-development ou
> superpowers:executing-plans, tarefa por tarefa. Os passos usam `- [ ]` para acompanhar.

**Objetivo:** tirar o herdr do orquestra e fazer o fluxo rodar com sessões do app desktop do Claude:
o orquestrador abre um líder por demanda, e o líder cuida de todos os repos da demanda.

**Arquitetura:** o `scripts/orq` deixa de abrir agentes e passa a só preparar arquivos e imprimir o
que o orquestrador manda para a sessão nova (`start_session`). A conversa entre as sessões vai pelas
ferramentas do app: nota no fim do turno do líder e `SendMessage`. Quadro, painel, fila e `orq-github`
ficam intactos.

**Stack:** bash 3.2 (macOS), jq, git, `shasum`. Testes em `tests/run.sh`, com stubs.

**Spec:** `docs/specs/2026-12-16-orquestra-app-desktop-design.md`. Leia-o antes. Ele cita o design
original `docs/specs/2026-10-09-orquestrador-design.md`.

## Restrições globais

- O bash tem de ser compatível com o 3.2: sem `declare -A`, sem `${x,,}`, sem `mapfile`.
- O `orq` continua sendo "só definições + `main "$@"; exit $?`" na última linha.
- Toda saída é texto curto, legível por um LLM. Erro sai por `die` (código ≠ 0) e explica o próximo passo.
- O estado fica em `$ESTADO/<slug>/` e nunca entra no git.
- Slug: `^[a-z][a-z0-9-]{0,17}$` (o `validar_slug` atual).
- Nenhum texto novo do repositório leva dado de cliente, segredo, URL de banco ou conteúdo de task. O fork é público.
- `orq-prs`, `orq-prs.jq`, `orq-quadro.jq`, `orq-painel*`, `orq-fila`, `orq-github` e `orq-plugin*`
  **não mudam**, para os merges do `upstream` continuarem limpos.
- Todos os testes de `tests/run.sh` passam ao fim de cada tarefa (`bash tests/run.sh` termina em `tudo verde`).

## Foco do review

1. **Demanda criada antes desta versão.** Tem o arquivo `agentes` e não tem `sessao`. `status`,
   `fechar` e `reviver` não quebram e continuam achando as worktrees listadas em `agentes`
   (testado na Tarefa 4).
2. **O spec mudou depois do aprovado.** `implementando` e `pr-aberto` recusam e dizem como voltar ao
   gate. `pr-aberto → pr-aberto` (regravar links) **não** confere o hash (testado na Tarefa 2).
3. **Repo sem `topology.json` ou sem `origin`.** `orq worktree` recusa e explica, sem criar a pasta
   pela metade (testado na Tarefa 3).
4. **`orq nova` com título que tem `"`, `|` ou acento.** O título sai fiel no arquivo `titulo` e no
   texto impresso (testado na Tarefa 1).
5. **`orq sessao` com id fora do formato `local_…`.** Recusa, porque um id errado faria o
   orquestrador falar com a sessão errada (testado na Tarefa 1).

---

### Tarefa 1: `orq` sem herdr — `nova`, `sessao`, `status` e o `main`

**Arquivos:**
- Modificar: `scripts/orq` (`cmd_nova`, `cmd_status`, `main`; novo `cmd_sessao`)
- Testar: `tests/run.sh` (seção `nova`)

**Interfaces:**
- Produz: `orq nova <slug> <arquivo-brief> [--card <url>] [--titulo "<texto>"]`, `orq sessao <slug> [<local_id>]`,
  `orq status [slug]`. Arquivos da demanda: `card` (como no `orq card`), `titulo` (1 linha), `sessao`
  (1 linha, o id). O `orq nova` imprime em stdout, entre as linhas `--- prompt ---` e `--- fim ---`, o texto
  a mandar como `prompt` do `start_session`:
  `Você é o líder da demanda <slug>. Leia o arquivo <ESTADO>/<slug>/.prompt-lider.md e siga as instruções dele à risca.`
  Antes desse bloco vem uma linha `titulo: <titulo ou slug>`.

- [ ] **Passo 1: Escrever os testes que falham.** Na seção `echo "nova"` de `tests/run.sh`, troque as
  asserções do herdr (agent start, workspace, pane, display-agent, "agent prompt") por:

```bash
out="$("$ORQ" nova pivot "$T/brief.md" --card "https://masteringflow.co/kanban?task=abc-123" --titulo '#1234 Exemplo "Global" | já')"
igual "fase inicial" "$(cat "$ESTADO/pivot/estado")" nova
igual "card gravado" "$(cat "$ESTADO/pivot/card")" "https://masteringflow.co/kanban?task=abc-123"
igual "título fiel" "$(cat "$ESTADO/pivot/titulo")" '#1234 Exemplo "Global" | já'
echo "$out" | grep -qF 'titulo: #1234 Exemplo "Global" | já' && ok "imprime o título" || nok "título: $out"
echo "$out" | grep -qF "Leia o arquivo $ESTADO/pivot/.prompt-lider.md e siga" && ok "imprime o prompt do líder" || nok "prompt: $out"
[ ! -s "$STUB_DIR/calls" ] && ok "nova não chama o herdr" || nok "nova chamou o herdr"
deve_falhar "card fora do masteringflow" "fora do masteringflow" "$ORQ" nova outra "$T/brief.md" --card https://example.com
[ ! -e "$ESTADO/outra" ] && ok "card inválido não deixa pasta" || nok "pasta criada com card inválido"
out="$(env -u HERDR_ENV -u ORQ_HERDR "$ORQ" status pivot 2>&1)"; echo "$out" | grep -q "pivot — nova" && ok "status sem herdr" || nok "status: $out"
deve_falhar "sessao com id inválido" "local_" "$ORQ" sessao pivot "abc"
deve_passar "grava a sessão" "$ORQ" sessao pivot local_0a1b2c
igual "sessão lida" "$("$ORQ" sessao pivot)" local_0a1b2c
"$ORQ" status pivot | grep -q "sessão local_0a1b2c" && ok "status mostra a sessão" || nok "status sem sessão"
```

  Mantenha as asserções do prompt renderizado que não dependem do herdr (self-review, passada de UI,
  `{{`, prefixo `/jp:`). `nova pivot` sem flags tem de continuar funcionando: as outras seções criam demandas assim.

- [ ] **Passo 2:** Rode `bash tests/run.sh`. Esperado: falhas na seção `nova` (flags desconhecidas, `sessao` inexistente).

- [ ] **Passo 3: Implementar.**
  - `cmd_nova`: interpreta `--card` (valida com `CARD_RE` **antes** de criar a pasta) e `--titulo`; cria
    a pasta, `brief.md`, `estado`=nova, `historico`, `card` e `titulo`; chama `renderizar`; imprime a saída
    descrita em Interfaces. Não grava `agentes` nem `workspace`.
  - `cmd_sessao <slug> [id]`: sem id, imprime o `sessao` (ou `"<slug>: sem sessão"`, com código 0); com id,
    valida `^local_[A-Za-z0-9_-]+$` e grava, registrando no histórico.
  - `cmd_status`: para cada demanda, a linha `■ <slug> — <fase>[ — <prs>]` (formato atual), mais
    `    sessão <id>` quando há `sessao` e `    worktree <repo> <caminho>` para cada linha de `worktrees`
    (arquivo da Tarefa 3; se ainda não existir, nada). Sem chamar `vivos`/`snapshot`.
  - `main`: remove o teste de `HERDR_ENV`.

- [ ] **Passo 4:** Rode `bash tests/run.sh`. Esperado: a seção `nova` verde. As seções do herdr (dev, esperar,
  reviver, falar, rotular, subida protegida) podem falhar: a Tarefa 4 as remove. Anote quais falham.

- [ ] **Passo 5: Commit.** `git commit -m "feat(orq): nova, sessao e status sem herdr"` (só `scripts/orq` e `tests/run.sh`).

### Tarefa 2: trava do spec aprovado por hash

**Arquivos:** Modificar `scripts/orq` (`cmd_estado`) · Testar `tests/run.sh` (seção `estado e gate`)

**Interfaces:**
- Produz: arquivo `aprovado` na demanda, uma linha por arquivo: `<nome> <sha256>` (`spec.md` sempre;
  `contrato.md` se existir). Função `conferir_aprovado <slug>`, que morre com
  `"o spec mudou depois da aprovação (<arquivo>): volte com orq estado <slug> spec-pronto \"<delta>\" e passe pelo gate de novo"`.

- [ ] **Passo 1: Testes que falham** (depois de `orquestrador aprova`):

```bash
[ -s "$ESTADO/pivot/aprovado" ] && grep -q "^spec.md [0-9a-f]\{64\}$" "$ESTADO/pivot/aprovado" && ok "aprovado grava o hash" || nok "hash do aprovado"
echo "mudança" >> "$ESTADO/pivot/spec.md"
deve_falhar "spec mudado barra implementando" "mudou depois da aprovação" "$ORQ" estado pivot implementando
sed -i '' '$d' "$ESTADO/pivot/spec.md" 2>/dev/null || sed -i '$d' "$ESTADO/pivot/spec.md"
deve_passar "spec igual libera implementando" "$ORQ" estado pivot implementando
```

  E na seção `pr-aberto`: com o spec alterado, `implementando → pr-aberto` falha com "mudou depois da
  aprovação"; depois de restaurar, passa; e, com o spec de novo alterado, `pr-aberto → pr-aberto` com
  link novo **passa**.

- [ ] **Passo 2:** Rode. Esperado: FAIL em "aprovado grava o hash".
- [ ] **Passo 3: Implementar.** Ao entrar em `aprovado`, grave os hashes (`shasum -a 256`). Chame
  `conferir_aprovado` nas transições `aprovado>implementando` e `implementando>pr-aberto`. Um novo
  `spec-pronto>aprovado` regrava o arquivo.
- [ ] **Passo 4:** Rode. Esperado: as seções `estado e gate` e `pr-aberto` verdes.
- [ ] **Passo 5: Commit.** `feat(orq): aprovado trava o spec por hash`

### Tarefa 3: `orq worktree`

**Arquivos:** Modificar `scripts/orq` (novo `cmd_worktree`) · Testar `tests/run.sh` (nova seção `worktree`, no lugar de `dev`)

**Interfaces:**
- Consome: `conferir_aprovado` (Tarefa 2).
- Produz: `orq worktree <slug> <repo>` → `git fetch origin` no checkout `$RAIZ/<repo>`; cria
  `$WORKTREES/<repo>-wt-<slug>` **destacada** em `origin/<LINHA>`, onde LINHA =
  `.linha // .mainline` de `$RAIZ/<repo>/.claude/flow/topology.json`; acrescenta `<repo> <caminho>` em
  `$ESTADO/<slug>/worktrees`; imprime o caminho e a linha
  `agora: rode /jp:branch-open de dentro da worktree e depois git -C <caminho> switch <branch>`.
  Recusa: fase ≠ `implementando`; hash do spec mudou; repo sem `topology.json` ou sem LINHA; sem remoto
  `origin`; worktree já existe.

- [ ] **Passo 1: Testes que falham.** Use um repo com remoto bare e um `topology.json` com `"linha": "main"`,
  e outro com `"mainline": "master"`:

```bash
deve_passar "cria worktree destacada" "$ORQ" worktree pivot jaguar-plus-frontend
W="$ORQ_RAIZ/worktrees/jaguar-plus-frontend-wt-pivot"
igual "destacada (sem branch)" "$(git -C "$W" branch --show-current)" ""
igual "na LINHA do remoto" "$(git -C "$W" rev-parse HEAD)" "$(git -C "$ORQ_RAIZ/jaguar-plus-frontend" rev-parse origin/master)"
grep -qx "jaguar-plus-frontend $W" "$ESTADO/pivot/worktrees" && ok "worktree registrada" || nok "registro"
deve_falhar "worktree duplicada" "já existe" "$ORQ" worktree pivot jaguar-plus-frontend
deve_falhar "repo sem topology" "topology.json" "$ORQ" worktree pivot sem-topo
[ ! -e "$ORQ_RAIZ/worktrees/sem-topo-wt-pivot" ] && ok "nada criado sem topology" || nok "pasta criada"
deve_falhar "repo sem origin" "origin" "$ORQ" worktree pivot sem-origin
```

  E, numa demanda ainda em `aprovado`, `deve_falhar "worktree antes de implementando" "implementando"`.
- [ ] **Passo 2:** Rode. Esperado: FAIL ("comando desconhecido 'worktree'").
- [ ] **Passo 3: Implementar `cmd_worktree`** e ligá-lo no `case` do `main`. Faça todas as conferências antes do `git worktree add`.
- [ ] **Passo 4:** Rode. Esperado: a seção `worktree` verde.
- [ ] **Passo 5: Commit.** `feat(orq): worktree destacada na LINHA para o branch-open`

### Tarefa 4: sai o herdr — `reviver`, `fechar` e a limpeza

**Arquivos:**
- Modificar: `scripts/orq` (`cmd_reviver`, `cmd_fechar`, `ajuda`, cabeçalho)
- Remover de `scripts/orq`: `h`, `env_pane`, `rotulo`, `rotular_pane`, `exibir_agente`, `iniciar_agente`,
  `tela_tem`, `subir_agente`, `vivos`, `snapshot`, `relevante`, `gh_intervalo`, `github_poll`,
  `cmd_dev`, `cmd_falar`, `cmd_ler`, `cmd_teclas`, `cmd_esperar`, `cmd_rotular`, `agente_registrar`,
  `slug_do_agente`, `HERDR`, `INTERVALO`
- Remover: `prompts/dev.md`, `tests/herdr-stub`
- Testar: `tests/run.sh` (remover as seções `dev`, `esperar`, `falar`, `rotular`, `subida protegida`, os
  testes de `orq falar` da seção do plugin e o bloco "integração: o esperar global acorda com a linha github";
  reescrever `reviver` e `pr-aberto e fechar`; **manter** os testes do `orq-github` chamado direto)

**Interfaces:**
- Consome: arquivo `worktrees` (Tarefa 3); `agentes` antigo (6ª coluna = worktree, quando a 4ª é `dev`).
- Produz: `orq reviver <slug>` → recusa se a fase é `concluida`; grava `.prompt-lider.md.retomada`
  (prompt + bloco RETOMADA atual) e imprime o mesmo bloco `titulo:` / `--- prompt ---` do `orq nova`,
  apontando para o arquivo `.retomada`. `orq fechar <slug>` → remove as worktrees de `worktrees` **e** de
  `agentes` com as regras atuais (mudança não commitada, sem upstream, commit não pushado = mantida); marca
  `concluida`; imprime `sessão do líder: <id> (arquive no app, com o ok do usuário)` quando há `sessao`.

- [ ] **Passo 1: Testes que falham.** `reviver pivot` imprime `RETOMADA` no `.retomada` e
  `Leia o arquivo $ESTADO/pivot/.prompt-lider.md.retomada`; `reviver` de demanda concluída falha.
  `fechar pivot` mantém a worktree suja e a sem upstream (vindas de `worktrees`), imprime
  `sessão do líder: local_0a1b2c`, e a fase vai para `concluida`. O teste "worktree no caminho antigo"
  (via `agentes`) continua igual. Acrescente: `grep -q "herdr" "$ORQ"` não encontra nada.
- [ ] **Passo 2:** Rode. Esperado: FAIL nos testes novos.
- [ ] **Passo 3: Implementar** as remoções e as duas funções. Reescreva o `ajuda` com os comandos que ficam
  (`nova`, `sessao`, `estado`, `worktree`, `status`, `prs`, `painel`, `fila`, `nota`, `card`, `stg`, `reviver`,
  `fechar`, `plugin-diario`). O cabeçalho do arquivo passa a dizer "sessões do app desktop + git + estado em arquivos".
- [ ] **Passo 4:** Rode `bash tests/run.sh`. Esperado: `tudo verde`.
- [ ] **Passo 5: Commit.** `refactor(orq): remove o herdr; reviver e fechar para o app desktop`

### Tarefa 5: prompt do líder

**Arquivos:** Modificar `prompts/lider.md` · Testar `tests/run.sh` (asserções no `.prompt-lider.md` renderizado)

**Interfaces:**
- Consome: `orq worktree` (Tarefa 3), os marcadores da seção 5.3 do spec.
- Produz: os marcadores, escritos literalmente no começo do relatório do líder: `SPEC PRONTO`,
  `PERGUNTA:`, `PEDIDO DE OK:`, `PEDIDO DE LOGIN:`, `PRONTO PARA PR:`, `PRS ABERTOS`. A Tarefa 6 depende
  desses textos exatos.

- [ ] **Passo 1: Testes que falham** sobre `$ESTADO/pivot/.prompt-lider.md`: contém cada um dos seis
  marcadores; contém `orq worktree {{SLUG}}` já renderizado (`orq worktree pivot`); **não** contém `orq dev`,
  `orq esperar`, `orq falar`, `orq ler`, `herdr` nem `PRONTO PARA TESTE EM STG`; nenhum `{{` sobra.
- [ ] **Passo 2:** Rode. Esperado: FAIL.
- [ ] **Passo 3: Reescrever o `prompts/lider.md`** pela seção 5.5 do spec. Fica: regras inegociáveis (a 3
  vira "permissões são do humano, na barra lateral"; a 4 vira "você fala com o orquestrador terminando o
  turno com um marcador"); fase 1; fase 2 sem devs (worktree por repo com `orq worktree`, `/jp:branch-open`
  de dentro dela, `git switch`, conferir que a branch do checkout principal não mudou (L7), um subagent por
  repo que lê antes o `CLAUDE.md` do repo e recebe o `contrato.md`, check de integração); passada de UI;
  `PRONTO PARA PR` com o `cd` na worktree; self-review num subagent novo; a Regra do jaguar-plus **sem
  mudança**; fechamento terminando em `PRS ABERTOS`. Sai: a seção "Depois do PR aberto: teste em STG".
  Antes de propor um push depois do merge da rodada de HML, o líder diz que isso reabre a rodada e qual é o
  próximo comando (L1). Antes de pedir um comando do fluxo, lista tudo o que ele escreve no GitHub (L3).
- [ ] **Passo 4:** Rode. Esperado: `tudo verde`.
- [ ] **Passo 5: Commit.** `feat(prompts): líder para o app desktop, sem devs e com marcadores`

### Tarefa 6: skill do orquestrador

**Arquivos:** Modificar `skills/orquestrador/SKILL.md` · Testar `tests/run.sh` (asserções de texto sobre a skill)

**Interfaces:**
- Consome: `orq nova` / `sessao` / `status` / `reviver` / `fechar` (Tarefas 1 e 4) e os marcadores (Tarefa 5).

- [ ] **Passo 1: Testes que falham** sobre `skills/orquestrador/SKILL.md`: não contém `HERDR_ENV`, `orq esperar`,
  `orq falar`, `orq ler`, `orq teclas`; contém `start_session`, `SendMessage`, `orq sessao`, `list_sessions`
  e cada um dos seis marcadores.
- [ ] **Passo 2:** Rode. Esperado: FAIL.
- [ ] **Passo 3: Reescrever a skill** pela seção 5 do spec:
  - **Ao iniciar:** `orq status`; avisar se a sessão não está em modo auto (seção 10 do spec).
  - **Nova demanda:** a partir de um link do masteringflow, ler a task. O caminho fica com o implementador,
    dentro da restrição: nada de token ou senha; se pedir login, o Cassio entra no navegador do app. O brief
    segue a L6, com código e Title guardados. Slug `t<código>-<palavra>`. `orq nova … --card --titulo`;
    `start_session` com `initiation` "user_asked", `context` "fresh", sem `cwd`, `title` = título, `name` =
    slug, `prompt` = o bloco impresso e `background` ≥ 80 caracteres; depois `orq sessao <slug> <local_id>`.
  - **Tabela de marcadores** (seção 5.3), com "a nota é o relato, não a prova: confira `orq status`"; ao
    ser retomado, `list_sessions` `{"linked": true}` para achar líder "precisa de você".
  - **Gate** como hoje, com `SendMessage` para o id de `orq sessao <slug>`.
  - `PRONTO PARA PR`: pedir ao Cassio que digite `/jp:pr-open` na sessão do líder, com o link
    `[#código Título](#<local_id>)`.
  - **Reviver** (só num turno do Cassio, com o ok dele) e **fechar** (oferecer `archive_session`, só com o sim).
  - **Outros pedidos:** "me atualiza" → `/orquestra:demandas-prs`, como hoje; `nota`, `card`, `painel` como hoje.
  - A seção "Teste em STG" sai, e fica uma linha: "segunda etapa; não rodar nesta versão".
- [ ] **Passo 4:** Rode. Esperado: `tudo verde`.
- [ ] **Passo 5: Commit.** `feat(skill): orquestrador com as sessões do app desktop`

### Tarefa 7: pessoas, carregamento do plugin e README

**Arquivos:**
- Criar: `.claude-plugin/marketplace.json`, `tests/fixtures/pessoas.json` (cópia do `config/pessoas.json` atual)
- Modificar: `config/pessoas.json`, `README.md`, `tests/run.sh` (exportar `ORQ_CONFIG` da fixture no topo)

**Interfaces:**
- Produz: marketplace local `orquestra-local` com o plugin `orquestra` (`source: "./"`).

- [ ] **Passo 1:** No topo do `tests/run.sh`, `export ORQ_CONFIG="$AQUI/fixtures/pessoas.json"`, com a
  fixture copiada do `config/pessoas.json` **antes** de editá-lo. Rode: `tudo verde`. Agora o quadro
  testado não depende da config real.
- [ ] **Passo 2: Editar `config/pessoas.json`:** em `logins`, `"batistaonebeat": "Você"` e
  `"mariomendonca-1beat": "Mario"`. Revisores, merge, deploy, repos e o resto ficam como estão (o Cassio confirmou).
  Rode `jq . config/pessoas.json` (JSON válido) e `bash tests/run.sh` (`tudo verde`).
- [ ] **Passo 3: Criar `.claude-plugin/marketplace.json`** com `name: "orquestra-local"`, `owner.name: "Cassio"`
  e `plugins: [{name: "orquestra", source: "./", description: <a do plugin.json>}]`. Confira com
  `claude plugin validate .`, se o comando existir na versão instalada; se não existir, use `jq .`.
- [ ] **Passo 4: Instalação (precisa do ok do Cassio, porque muda a configuração dele).** Peça o ok e então rode
  `claude plugin marketplace add ~/dev/.orquestra` e `claude plugin install orquestra@orquestra-local`.
  Confira numa sessão nova do app, na pasta `~/dev`, que `/orquestra:orquestrador` e `/orquestra:demandas-prs`
  aparecem. Se o app copiar o plugin para o cache, depois de editar o clone vale
  `claude plugin marketplace update orquestra-local && claude plugin update orquestra@orquestra-local`.
  Escreva no README qual dos dois casos valeu.
- [ ] **Passo 5: README.** Troque requisitos e uso pelo fluxo do app: instalação (passo 4), abrir o
  orquestrador numa sessão em `~/dev`, colar o link da task, o `/jp:pr-open` digitado na sessão do líder e
  `bash tests/run.sh`. Tire as menções a herdr, `HERDR_ENV`, `orq rotular` e `orq esperar`.
- [ ] **Passo 6: Commit.** `chore: pessoas do Cassio, marketplace local e README do app desktop`

### Tarefa 8: smoke no app e push

**Arquivos:** nenhum novo. Ajustes que o smoke revelar voltam como commits pequenos, com teste quando couber.

- [ ] **Passo 1:** `bash tests/run.sh` → `tudo verde`.
- [ ] **Passo 2: Smoke com o Cassio**, numa sessão do app em `~/dev` com `/orquestra:orquestrador`. Uma
  demanda de brinquedo **sem card** ("smoke: listar os scripts do orquestra"), só até o gate: `orq nova`
  → líder aberto com o título → líder termina com `SPEC PRONTO` → o orquestrador é retomado e apresenta o
  gate → o Cassio devolve com ajuste → `SendMessage` chega ao líder → `SPEC PRONTO` de novo → `orq fechar`
  → oferecer arquivar. Sem implementar, sem branch, sem push. Anote o que travou.
- [ ] **Passo 3:** Corrija o que o smoke achou (teste primeiro, quando for código do `orq`).
- [ ] **Passo 4: Push** da branch `feat/app-desktop` para o `origin` (o fork). Não abrir PR para o Mario nem fazer merge na `main` sem o Cassio pedir.

---

## Autorrevisão

- **Cobertura do spec:** 5.1 → Tarefa 7; 5.2 → Tarefas 1 e 6; 5.3 → Tarefas 5 e 6; 5.4 → Tarefa 2;
  5.5 → Tarefas 3 e 5; 5.6 → Tarefas 4 e 6; 5.7 → Tarefa 7; 5.8 → Tarefa 4; 6 → Tarefas 1 a 4 e 8;
  7 → restrições globais; 10 (branch-open na worktree, modo auto) → Tarefas 3, 5 e 6.
- **Fora de propósito:** teste em STG, plugin diário e eventos do GitHub (seção 8 do spec). O `orq stg` e o
  `plugin-diario` continuam existindo e testados, mas a skill não os usa.
