# Skills Orca

Skills para desenvolver com o Orca, mais o bloco de regras [AGENTS-snippet.md](AGENTS-snippet.md) para colar no `AGENTS.md` de um projeto. São genéricas: o que depende do projeto está marcado como **a definir por projeto**.

## O que é o Orca

Orca é o **ADE (Agent Development Environment)** open source (MIT) da Stably AI: um app desktop (macOS, Windows, Linux, mais companion mobile e runtime remoto) que roda vários agentes de código de linha de comando (Claude Code, Codex, Cursor CLI, Grok, OpenCode e outros) em paralelo, cada um em sua própria git worktree, com diffs, terminal, navegador embutido e a CLI `orca` (`orca-ide` no Linux) para agentes e scripts controlarem o ambiente.

- Site e docs: https://www.onorca.dev · https://www.onorca.dev/docs
- Repositório: https://github.com/stablyai/orca (docs em `docs/site/content/docs/`, skills oficiais em `skills/` e `skill-guides/`)
- Versão mais recente vista: tag `v1.4.256`. Docs lidas no commit `be1ae87` da main (10/11/2026, 23:30 BRT).

Homônimos descartados: o leitor de tela **GNOME Orca** (dono de `/usr/bin/orca`, motivo do nome `orca-ide` no Linux) e o fatiador 3D **OrcaSlicer**. Nenhum dos dois é IDE nem CLI de desenvolvimento com agentes.

## Spec-driven

Estas skills adotam desenvolvimento guiado por spec, e tudo nelas parte disso:

- Toda worktree recebe como entrada uma **spec aprovada** (requisitos com critérios de aceite, design e tasks), no formato da skill `tlc-spec-driven` (Tech Lead's Club, CC-BY-4.0; instale a partir do repositório original, https://github.com/tech-leads-club). O local das specs é **a definir por projeto** (ex.: `specs/` ou `.kiro/specs/`).
- Fluxo padrão: **um único agente numa worktree executando uma task**, nas fases ler spec → implementar → checkpoint → revisar → testar → commit/push/PR → arquivar (`orca-workflow`).
- Orquestração é exceção: só roda quando a pessoa responsável pede ou quando a spec já tem duas ou mais tasks grandes e independentes. Cada worker recebe uma task da spec, as dependências do Run são as da spec e os gates ficam com o humano. O disparo é manual ou por automação agendada do Orca, sempre assistido (`orca-orchestration`).
- O portão de qualidade confere os critérios de aceite da task (`orca-review`).

## Árvore

```
orca/
├── README.md            # este arquivo
├── AGENTS-snippet.md    # bloco de regras para colar no AGENTS.md do projeto
├── orca-setup/          # CLI, orca.yaml, .worktreeinclude, skills oficiais, AGENTS.md
│   ├── SKILL.md
│   └── templates/ (orca.yaml, .worktreeinclude)
├── orca-workflow/       # processo obrigatório: spec aprovada → 1 task = 1 worktree = 1 agente → arquivar
├── orca-cli-rules/     # regras de uso da CLI: executável, --json, sem flags inventadas, handoff, automações
├── orca-orchestration/  # exceção: Runs/workers só com tasks e dependências da spec; gates com o humano
└── orca-review/         # diff review, Annotate AI Diff, Attribution, critérios de aceite, regras de git
```

As skills complementam as skills oficiais `orca-cli` e `orchestration` da Stably, sem substituí-las. As oficiais carregam do binário o guia da versão instalada, então não copiamos listas de flags que mudam a cada release.

## Fontes (todas lidas nesta pesquisa)

| Tema | Fonte |
| --- | --- |
| Visão geral, agentes suportados | https://github.com/stablyai/orca · https://www.onorca.dev |
| Worktrees, ciclo por feature, shared dirs, .worktreeinclude | https://www.onorca.dev/docs/model/worktrees |
| orca.yaml (chaves, limites, qual checkout fornece cada regra) | https://github.com/stablyai/orca/blob/main/docs/site/content/docs/model/orca-yaml.mdx (a página no site deu 404) |
| Aviso "worktree não é sandbox" | https://www.onorca.dev/docs/agents/supported · https://www.onorca.dev/docs/model/agents-sessions |
| Hooks e memória (AGENTS.md, CLAUDE.md, .claude/, .codex/) | https://www.onorca.dev/docs/agents/hooks-memory |
| CLI: instalação, verificação, `orca-ide` no Linux, hábitos | https://www.onorca.dev/docs/cli/overview · https://www.onorca.dev/docs/cli/reference · https://www.onorca.dev/docs/install |
| Skill oficial orca-cli (resolução do executável, handoff, retry-launch) | https://github.com/stablyai/orca/blob/main/skills/orca-cli/SKILL.md · https://github.com/stablyai/orca/blob/main/skill-guides/orca-cli.md |
| Registro de skills, `skills get/install/update` | https://www.onorca.dev/docs/cli/skills |
| Checkpoints de worktree | https://www.onorca.dev/docs/cli/worktree-checkpoints |
| Orquestração (e `--deps` em `task-create`) | https://www.onorca.dev/docs/cli/orchestration · https://github.com/stablyai/orca/blob/main/skill-guides/orchestration/references/coordinator-loop.md |
| Automações (`--disabled` primeiro) | https://www.onorca.dev/docs/cli/automations |
| Revisão de diff e anotações | https://www.onorca.dev/docs/recipes/review-ai-diff · https://www.onorca.dev/docs/review/annotate-ai-diff · https://www.onorca.dev/docs/review/attribution |
| Commit, push, force-with-lease, amend, Fix with AI | https://www.onorca.dev/docs/review/commit-push |
| Corrida de agentes | https://www.onorca.dev/docs/recipes/parallel-agents |

## Decisões desta biblioteca (não vêm das docs)

Estas regras são escolhas nossas, apoiadas nas docs, e não comportamento do Orca:

- Os agentes seguem o modo de permissão configurado no próprio Orca; as skills não tomam essa decisão.
- Automações sempre criadas `--disabled` (a doc usa isso como "primeira automação segura").
- Proibir `--no-verify` e force push comum.
- Spec aprovada como entrada obrigatória de toda worktree, com `tlc-spec-driven` como formato de referência.
- Um agente por worktree como padrão; orquestração só por pedido da pessoa responsável ou com 2+ tasks grandes e independentes na spec, sem divisão própria do coordenador.

## A definir por projeto

- Local das specs (ex.: `specs/` ou `.kiro/specs/`).
- Comandos de setup, teste, lint e typecheck (`orca.yaml` e `AGENTS.md`).
- Política de branch: PR obrigatório ou commit direto na main.
- Integração com Linear (skill oficial `orca-linear`).

## Limitações

- Nada aqui foi executado num Orca real. As regras vêm das docs e das skills oficiais lidas em 10/11/2026.

Nota: a skill de regras da CLI se chama `orca-cli-rules` para não colidir com a skill oficial `orca-cli` quando as duas forem instaladas na mesma pasta de skills do agente.
