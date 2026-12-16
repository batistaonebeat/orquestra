# orquestra no app desktop do Claude — Design

Data: 2026-12-16 · Branch: `feat/app-desktop` (fork `batistaonebeat/orquestra`)
Status: proposto. O desenho foi aprovado na conversa; este documento espera a aprovação do texto.
Base: `docs/specs/2026-10-09-orquestrador-design.md` (o original do Mario). Aqui fica só o que muda.

## 1. Intenção

O orquestra do Mario funciona assim: uma sessão do Claude Code conversa com o usuário, abre um
**líder** por demanda e mostra o spec para aprovação. Depois do aprovado, o líder segue sozinho até
o par de PRs aberto, usando as skills do `jaguar-plus`. A mecânica toda passa pelo **herdr**
(painéis de terminal).

O Cassio trabalha no **app desktop do Claude (aba Code)**, com os repos em `~/dev`, e as demandas
nascem de **tasks do kanban masteringflow**. Esse app já sabe abrir sessões, mostrá-las na barra
lateral e avisar a sessão que as abriu quando elas param. Por isso o objetivo é trocar a camada do
herdr pelas sessões do app, manter o resto do fluxo (spec com aprovação, self-review isolado,
quadro, painel, lições) e fazer a demanda começar pelo link do card.

## 2. Metas, não-metas e anti-metas

**Metas**
- Tocar de 2 a 4 demandas em paralelo conversando só com o orquestrador, e abrir a sessão de um
  líder só quando quiser discutir um spec a fundo.
- A demanda começa pelo link `masteringflow.co/kanban?task=…`. O brief chega completo (lição L6) e a
  sessão do líder nasce com o título `#<código> <Título da task>`.
- Nenhuma implementação antes do spec aprovado pelo Cassio.
- Fechar o orquestrador ou perder a sessão de um líder não perde a demanda: tudo se retoma pelos
  arquivos de `demandas/<slug>/`.
- O quadro "me atualiza" mostra o Cassio como "Você".

**Não-metas (desta versão)**
- Teste em STG pelo Chrome (L8), atualização diária do plugin (launchd) e o acordar por eventos do
  GitHub. Ficam para uma segunda etapa (seção 8).
- Uma sessão por repo (os "devs" do Mario). Veja a seção 3.
- Rodar em outra máquina, na nuvem ou com outro usuário.

**Anti-metas** (o que seria fracasso mesmo funcionando)
- Um líder começar a implementar, cortar branch ou fazer push antes do aprovado.
- O orquestrador decidir sozinho um pedido de permissão, um OK de publicação ou um login.
- Dado de cliente (conteúdo do card, nomes de cliente do spec) sair dos lugares aprovados: ele fica
  em `demandas/` (fora do git) e nas ferramentas homologadas, nunca no repositório nem em artefato
  publicado.
- Ler ou imprimir segredo para fazer o fluxo andar.

## 3. Limites do app que moldam o desenho

Conferidos nas ferramentas de sessão do app em 2026-12-16:

1. **Só o turno do usuário abre sessão.** Num turno que começou por mensagem de outra sessão ou por
   um evento automático, o app recusa abrir sessão. Então o orquestrador abre o líder quando o
   Cassio pede ("puxa a task X"), e o líder, cujos turnos começam por mensagens do orquestrador,
   **não consegue abrir sessões de dev**.
2. **Pasta da sessão.** Uma sessão aberta pelo orquestrador nasce na mesma pasta dele (`~/dev`, que
   não é repositório git). Só pode ir para outra pasta (`cwd`) quando o usuário nomeia o lugar.
   O líder roda em `~/dev`, como no original.
3. **Volta automática.** Quando uma sessão aberta pelo orquestrador termina um turno, o app retoma
   o orquestrador com uma nota que cita o último relatório dela. Isso substitui o `orq esperar`.
   A nota é o relato do líder, não a prova: o orquestrador confere os arquivos antes de agir.
4. **Ida.** O orquestrador fala com o líder por `SendMessage` endereçado pelo nome da sessão (o
   slug, como o `ListAgents` o mostra); o id `local_…` serve para o link e para arquivar. O
   líder tem de estar no **mesmo modo de permissão** do orquestrador; se não estiver, o app segura a
   mensagem para aprovação. O líder herda o modo.
5. **Comando de usuário não se injeta.** `/jp:pr-open` (como `promote`, `sync` e `qa`) tem
   `disable-model-invocation`. O herdr "digitava" o comando na pane; aqui uma mensagem entre sessões
   chega como texto e não dispara o comando. Quem digita é o Cassio, na sessão do líder.
6. **Permissão travada** aparece como "precisa de você" na barra lateral da sessão do líder, e o
   Cassio responde lá mesmo. Não há equivalente ao `orq teclas`.
7. **Papel.** O herdr punha `ORQ_PAPEL` no ambiente de cada pane. As sessões do app não recebem
   variáveis por sessão, então o `orq` não sabe quem o chamou.

## 4. Abordagens consideradas

| | Abordagem | Troca | Decisão |
|---|---|---|---|
| A | **Trocar o herdr pelas sessões do app.** O orquestrador é uma sessão da aba Code; cada líder é uma sessão ligada a ela. | Fluxo nativo de onde o Cassio já trabalha. Perde os devs por repo (limite 1) e o acordar por GitHub; a trava de papel fica mais fraca (limite 7). | **Escolhida** |
| B | Instalar o herdr e usar o orquestra como está | Zero código. Obriga a trabalhar no terminal, fora do app, e o `/orquestra:` só sobe via `claude --plugin-dir`. | Descartada: vai contra o motivo da adaptação |
| C | Uma sessão só, com subagents no lugar dos líderes | Simples, sem coordenação entre sessões. Some a sessão visível do líder para discutir o spec, e o contexto do orquestrador incha com cada demanda. | Descartada |

## 5. Desenho

### 5.1 Onde mora e como carrega

- Código: `~/dev/.orquestra` (clone do fork, remoto `upstream` = Mario). Estado:
  `~/dev/.orquestra/demandas/` (já está no `.gitignore`). Worktrees: `~/dev/worktrees/`. É o mesmo
  layout do original, com a raiz `~/dev`; o `achar_raiz` acha a raiz subindo de `$PWD`.
- O orquestrador é uma sessão da aba Code com a pasta `~/dev`, aberta pelo Cassio, que roda
  `/orquestra:orquestrador`.
- **Carregar o plugin no app** fica com o builder. Restrição: `/orquestra:orquestrador` e
  `/orquestra:demandas-prs` funcionam numa sessão do app com a pasta `~/dev`, e editar o clone passa a
  valer sem passos manuais além de um comando documentado no README. (Caminhos possíveis: um
  `marketplace.json` local apontando para o clone e instalação no escopo de usuário; ou as skills
  ligadas em `~/dev/.claude/skills/`.)

### 5.2 Nova demanda a partir de uma task do kanban

1. O Cassio cola o link da task (ou descreve uma demanda sem card).
2. O orquestrador lê a task e monta o brief com o que a L6 pede: descrição, comentários, nomes dos
   anexos (e o sprint-prep-report, se houver), Mystery Analysis ligada e PRs já existentes
   (`gh pr list --search "<nº>"` nos três repos). Também guarda o **código** do cabeçalho "Task
   Details" e o **Title** sem mudanças.
   - **Como ler a task fica com o builder.** Restrições: o Claude não manuseia token nem senha. Se
     precisar de login, quem entra é o Cassio no navegador do app; o conteúdo da task fica só em
     `demandas/<slug>/brief.md`.
3. Slug: `t<código>-<palavra>` (ex.: `t1234-exemplo`), dentro do limite atual de 18 caracteres.
4. `orq nova <slug> <brief> [--card <url>] [--titulo "<#código Título>"]` cria a pasta, grava
   `estado`=nova, o `card` e o `titulo`, renderiza `.prompt-lider.md` e **imprime** o texto a mandar
   para a sessão. Não abre nada sozinho.
5. O orquestrador abre o líder com `start_session` (`initiation` "user_asked", `context` "fresh", na
   mesma pasta, `title` = `#<código> <Título>`, ou o slug quando não há card; `name` = slug; `prompt` =
   o que o `orq nova` imprimiu).
6. `orq sessao <slug> <local_id>` grava o id em `demandas/<slug>/sessao`. É o que o orquestrador
   usa para falar com o líder e para dar link da sessão ao Cassio.

### 5.3 Sinais entre orquestrador e líder

O líder termina **todo** turno com uma linha de marcador no começo do relatório. Essa linha é o que
a nota do app traz ao orquestrador:

| Marcador do líder | O que o orquestrador faz |
|---|---|
| `SPEC PRONTO` | Confere `orq status <slug>` = `spec-pronto` e apresenta o gate (seção 5.4) |
| `PERGUNTA: …` | Leva ao Cassio e responde ao líder com `SendMessage` |
| `PEDIDO DE OK: …` (publicar sql-check, push que reabre rodada, escrita no GitHub) | Leva ao Cassio com a lista de efeitos (L1, L3); só repassa `ok` com o sim dele |
| `PEDIDO DE LOGIN: /jp:devflow …` | Pede ao Cassio que rode o login; depois avisa o líder |
| `PRONTO PARA PR: <worktree>` | Diz ao Cassio para abrir a sessão do líder (com link) e digitar `/jp:pr-open` |
| `PRS ABERTOS` | Confere `orq status <slug>` = `pr-aberto` e mostra links, ordem de merge e o veredito do self-review |
| (outro texto, ou nada) | Lê o estado e os arquivos e, na dúvida, pergunta ao líder; nunca supõe que acabou |

Quando o orquestrador é retomado, ele também olha `list_sessions` (`linked: true`): se um líder está
como "precisa de você", avisa o Cassio com o link da sessão.

### 5.4 Gate e fases

- As fases e transições ficam como no original (`nova → investigando → spec-pronto → aprovado →
  implementando → pr-aberto → concluida`). Os textos e as recusas do `orq estado` também ficam.
- **Trava de papel (limite 7):** `aprovado` grava o hash do `spec.md` (e do `contrato.md`, se houver)
  em `demandas/<slug>/aprovado`. `implementando` e `pr-aberto` recusam quando o spec mudou depois
  da aprovação, a menos que tenha havido um novo `spec-pronto → aprovado`. O prompt do líder
  continua proibindo `aprovado`. Fica registrado que o `orq` não impede o líder de chamar
  `aprovado`: ele garante que o que se implementa é o spec que o Cassio aprovou.
- Aprovar, ajustar ou discutir: como no original. "Discutir" vira "abra a sessão `#<código> …`"
  (com link).

### 5.5 O líder

O prompt do líder (`prompts/lider.md`) continua com as fases 1 e 2, o fechamento, o `resumo.md`, a
passada de UI, o self-review num subagent novo e a Regra do jaguar-plus (sql-check). Muda:

- **Sem devs.** Uma demanda de vários repos é do líder do começo ao fim. Para cada repo, ele cria
  uma worktree com `orq worktree <slug> <repo>` (destacada na LINHA; a branch nasce do
  `/jp:branch-open` rodado dentro dela, seção 10; gravada em `demandas/<slug>/worktrees`) e implementa naquele repo com um subagent por
  repo, que recebe o `contrato.md` e lê antes o `CLAUDE.md` daquele repo (os subagents não o
  carregam sozinhos). O check de integração contra o `contrato.md` continua do líder.
- **Branch sempre fora do checkout principal (L7).** O branch-open (ou `git worktree add -b`) roda
  a partir da worktree da demanda, nunca no checkout principal.
- **Sinais**: o marcador da seção 5.3 no começo de todo relatório; `orq esperar`, `orq falar` e
  `orq ler` saem do prompt.
- Para o `/jp:pr-open`, o líder deixa o shell na worktree (`~/dev/worktrees/…` fica dentro da pasta da
  sessão, então o `cd` persiste), escreve `PRONTO PARA PR: <worktree>` e para.
- Teste em STG: a seção "Depois do PR aberto" fica fora desta versão (seção 8).

### 5.6 Retomar e fechar

- `orq reviver <slug>` não abre nada: imprime o prompt "retome lendo `demandas/<slug>/`", e o
  orquestrador abre uma sessão nova, com o OK do Cassio e num turno dele (limite 1), e grava o
  `orq sessao` de novo.
- `orq fechar <slug>` remove as worktrees da demanda com as mesmas regras de hoje (mantém as que
  têm mudança não commitada, branch sem upstream ou commit não pushado) e marca `concluida`. O
  orquestrador então oferece arquivar a sessão do líder, e arquiva só com o sim do Cassio.

### 5.7 Quadro e pessoas

- `config/pessoas.json`: `batistaonebeat` → "Você"; `mariomendonca-1beat` → "Mario"; o Igor e o
  Guilherme continuam. Quem revisa, merja e deploya cada repo é o que o Cassio confirmar (seção 9).
  Os repos são os três de `~/dev`; a entrada do `jaguar-plus-ui` pode ficar, porque não atrapalha.
- `orq prs`, o quadro, o painel e a fila do flow não mudam, porque não dependem do herdr. Assim as
  correções do Mario nesses arquivos continuam entrando por merge do `upstream`.

### 5.8 O que sai

`orq dev`, `falar`, `ler`, `teclas`, `esperar`, `rotular`, as funções do herdr no `orq`, o teste
de `HERDR_ENV` na skill e no `main`, `prompts/dev.md` e os stubs/testes do herdr. O `orq ajuda`, o
README e a skill do orquestrador passam a descrever o fluxo do app.

## 6. Testes

- `tests/run.sh` continua sendo o teste: casos novos para `orq nova` (sem herdr, com `--card` e
  `--titulo`), `orq sessao`, `orq worktree`, a trava por hash do spec, `orq reviver` imprimindo o
  prompt e `orq fechar` sem workspace. Os testes de `prs`, quadro e painel seguem verdes sem mudança.
- Smoke no app: uma demanda de brinquedo, com dois repos git no scratchpad e `ORQ_RAIZ` apontando
  para lá, do `orq nova` até `spec-pronto`, gate, `implementando` e commit local. Sem push.
- Primeira demanda real: uma task simples, de um repo só.

## 7. Segurança (PSI-001)

- O conteúdo da task e o spec ficam em `demandas/` (fora do git). Nada disso vai para o fork, para
  corpo de PR feito pelo orquestrador ou para artefato publicado.
- A Regra do jaguar-plus (sql-check) copia a `DATABASE_URL` do `.env` do jaguar-plus sem exibi-la.
  É regra do time; fica como está e não se estende a nada novo.
- O orquestrador não aprova permissão, não loga no Dev-flow e não publica no GitHub sem o sim do
  Cassio (como no original).
- Achado à parte: o repositório do Mario é **público** e expõe o IP de trava do banco de STG, a URL
  de STG, logins de pessoas e detalhes do fluxo interno. Um fork de repositório público também é
  público. Severidade estimada: baixa. O Cassio decidiu manter o fork público (seção 9).

## 8. Segunda etapa (fora desta versão)

- **Teste em STG (L8).** Precisa do Chrome e de uma credencial de banco lida do `.env`; redesenhar
  sem ler segredo.
- **Plugin em dia** (launchd + `orq-plugin-atualizar`).
- **Acordar por eventos do GitHub** (merge, review, deploy). Hoje fica no "me atualiza".

## 9. Decidido pelo Cassio / em aberto para ele

Decidido na conversa: a abordagem A; o fork em `batistaonebeat`, clonado em `~/dev`; o líder abre
com o título da task; `/jp:pr-open` digitado pelo Cassio; STG e plugin diário para depois.

Decidido em 2026-12-16: **fica o fork público** `batistaonebeat/orquestra`, sabendo que ele é
visível na internet sem login (conferido). Por isso nada com dado de cliente, segredo ou conteúdo
de task entra no repositório; isso já é regra pela seção 7.

Em aberto, para o Cassio:
1. **Quem revisa, merja e deploya** `jaguar-plus`, `jaguar-plus-frontend` e `jaguar-beta` nas
   demandas do Cassio (o `pessoas.json` hoje diz Igor no plus e Guilherme no front e no beta).

## 10. Calls tomados na escrita (o Cassio pode corrigir)

- **Tirar o herdr, sem modo duplo.** O fork se afasta do Mario em `orq`, `prompts/lider.md`, na skill
  e em `tests/run.sh`, e um merge do `upstream` nesses arquivos vai ser manual. Quadro, painel e fila
  continuam casando. Um modo "app" convivendo com o herdr dobraria o código para um caminho que o
  Cassio não usa.
- **Branch pelo `/jp:branch-open`, rodado dentro da worktree.** `orq worktree <slug> <repo>` cria a
  worktree **destacada** na LINHA do repo (depois de `git fetch`). O líder roda o branch-open de
  dentro dela, o que mantém as conferências da skill (LINHA em dia, nome, ledger) e respeita a L7.
  Depois confere que a branch do checkout principal não mudou.
- **Modo de permissão.** O Cassio usa o modo auto. A skill avisa ao iniciar se o orquestrador não
  estiver em auto, porque o líder herda o modo e, fora dele, para a cada comando. Ela não troca o
  modo sozinha.

## 11. Calls do builder

- Como o plugin carrega no app (5.1) e como ler a task do masteringflow (5.2), dentro das
  restrições escritas.
- Formato exato dos arquivos novos (`sessao`, `worktrees`, `aprovado`, `titulo`).
- Texto da skill e do prompt do líder, desde que cubra as seções 5.3 a 5.6.
