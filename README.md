# orquestra

Orquestrador de demandas para o app desktop do Claude: uma sessão Code conversa com você e abre um
**líder** por demanda em outra sessão do app; o líder cuida de todos os repos da demanda, com um gate
humano no spec e PRs abertos pelas skills do plugin `jaguar-plus`.

## Requisitos

- App desktop do Claude (Claude Code), `jq`, `git`
- Plugin `jaguar-plus` instalado
- Uma pasta raiz com os repos lado a lado (`~/dev`); o plugin fica em `<raiz>/.orquestra/`

## Instalação

```sh
claude plugin marketplace add ~/dev/.orquestra
claude plugin install orquestra@orquestra-local
```

O marketplace é a própria pasta do clone. No primeiro smoke, o app carregou a skill e o `orq`
direto de `~/dev/.orquestra`, então uma edição no clone vale a partir da próxima sessão (a que já
está aberta segue com o texto que leu). Se um dia o app não enxergar a mudança, rode
`claude plugin marketplace update orquestra-local && claude plugin update orquestra@orquestra-local`.

## Uso

1. Abra uma sessão Code na pasta `~/dev` e rode `/orquestra:orquestrador`.
2. Cole o link de uma task do masteringflow. O orquestrador prepara a demanda e abre a sessão do líder.
3. O líder investiga e escreve o spec. O **gate**: nada é implementado até você aprovar o spec; se o spec
   mudar depois da aprovação, o gate volta.
4. Aprovado, o líder implementa nas worktrees. Quando ele terminar, digite `/jp:pr-open` você mesmo na
   sessão do líder.
5. Para saber como estão as demandas, diga "me atualiza" ao orquestrador.

Comandos da mecânica: `scripts/orq ajuda`. Status dos PRs das demandas (merge, conflito, eventos do flow,
alertas): `scripts/orq prs`, ou `/orquestra:demandas-prs`; só lê. Painel HTML local para bater o olho (o que é, o que foi feito, arquivos e PRs de cada demanda):
`scripts/orq painel [--abrir]` gera `demandas/painel.html` e `demandas/<slug>/resumo.html`; `nova`, `estado` e
`fechar` o regravam sozinhos com dados locais, e `orq prs` com os PRs já lidos. O quadro das demandas (situação, próximo passo e
quem, recados por pessoa, decisões): `scripts/orq prs --quadro`, ou `/orquestra:demandas-prs`; estado e vez vêm da fila do
`/jp:flow` (cache de 15 min em `demandas/.fila/`), pessoas e TTL em `config/pessoas.json`. Testes: `bash tests/run.sh`
(usam `tests/fixtures/pessoas.json`, não a config real).

Comandos do plugin jaguar-plus: a documentação daqui escreve `/jp:` e os subcomandos em inglês (ADR 0019 do plugin).
Até o plugin 0.47.0 o prefixo é `/jaguar-plus:` e os subcomandos são os em português; o orq lê o plugin instalado
(`scripts/orq-plugin.sh`) e usa o nome que funciona na máquina: nos prompts que renderiza (`{{JP}}`,
`{{DEVFLOW_LOGIN}}`) e nos textos do quadro e do painel.

## Plugin em dia

`scripts/orq plugin-diario instalar [HH:MM]` agenda no launchd (seg a sex, padrão 08:00) o
`scripts/orq-plugin-atualizar`: ele atualiza o marketplace `onebeat` e, se saiu versão nova do
`jaguar-plus`, roda `claude plugin update` no escopo de usuário e nos repos `jaguar-beta`,
`jaguar-plus` e `jaguar-plus-frontend`. Nunca aceita comando declarado pelo marketplace: se o
update pedir confirmação, só avisa. Versão nova vira notificação do macOS e evento no
status (com o trecho do CHANGELOG e destaque quando o prefixo dos comandos muda: reinicie ou
`orq reviver` as sessões); o `orq status` mostra a linha do plugin. Sem novidade, só registra a
checagem; falha do marketplace avisa na 2ª seguida. `orq plugin-diario status | remover | agora`;
logs em `demandas/.plugin-diario/`.

Design do fluxo no app desktop: `docs/specs/2026-12-16-orquestra-app-desktop-design.md`.
Design original: `docs/specs/2026-10-09-orquestrador-design.md`.

O estado das demandas fica em `demandas/`, fora do git.
