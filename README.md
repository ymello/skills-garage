# Skills Garage

An open workshop of agent skills for Claude Code, Cursor, Codex, and any tool that reads `SKILL.md`.

These are skills I already use at the bench, and used to send around as zip files. They are now on the shelf, with the hood up. Take what fits your repo.

Each skill is a folder with a `SKILL.md` (and, when needed, `references/`, `templates/`, or `assets/`). The agent loads a skill only when the request matches its description.

Skill bodies are written in Brazilian Portuguese, and answers should stay in pt-BR even when a file (or a heading) is in English.

The repo is [`ymello/skills-garage`](https://github.com/ymello/skills-garage).

## What's on the shelf

### Orca (multi-agent development on parallel worktrees)

- [`orca-setup`](skills/orca/orca-setup/): Prepare a repository for Orca (Stably AI's ADE) with agents on parallel worktrees.
- [`orca-workflow`](skills/orca/orca-workflow/): Spec-driven development workflow for Orca: one task, one worktree, one agent.
- [`orca-cli-rules`](skills/orca/orca-cli-rules/): Project rules for agents and scripts that use the Orca CLI (worktrees, terminals, chats, handoffs, scheduled automations, and the built-in browser).
- [`orca-orchestration`](skills/orca/orca-orchestration/): Coordinate several Orca agents (Runs, Tasks, workers, and decision gates) against an approved spec; only on an explicit request or when two or more large, independent tasks exist.
- [`orca-review`](skills/orca/orca-review/): Review and QA agent changes in Orca before a commit, push, or PR, against the spec and task acceptance criteria.

### Design

- [`aesthetic-direction`](skills/design/aesthetic-direction/): Define the visual direction of a brand or product, compare alternatives, or revisit an existing direction.
- [`design-system`](skills/design/design-system/): Build a reusable design-system foundation, apply an approved system, or audit gaps between spec, visual file, and product (Bootstrap, Apply, and Audit modes).
- [`paper`](skills/design/paper/): Procedure for creating or reviewing visual work in the Paper tool, following the project spec.
- [`html-brandkit`](skills/design/html-brandkit/): Create or update complete, responsive HTML brand kits in an editorial layout, with logos, copyable colors, typography, messages, applications, tokens, and downloads.

### C-suite (executive table)

- [`c-suite`](skills/c-suite/c-suite/): Opens the table: diagnoses the kind of decision, handles company direction or routes to the right chair, and returns a single note with an owner and a deadline.
- [`c-suite-ai`](skills/c-suite/c-suite-ai/): AI strategy, what is worth automating, governance, and agent design, with cost and risk in view.
- [`c-suite-systems`](skills/c-suite/c-suite-systems/): Information, security, compliance, vendors, and recovery: the company's information floor.
- [`c-suite-market`](skills/c-suite/c-suite-market/): Positioning, go-to-market, funnels, attribution, and brand.
- [`c-suite-operations`](skills/c-suite/c-suite-operations/): Processes, goals, team structure, and the bottleneck that blocks scale.
- [`c-suite-technology`](skills/c-suite/c-suite-technology/): Architecture, build vs buy, technical debt, and engineering leadership.

The six C-suite skills are meant to travel together. If you take only one chair, also take the router (`c-suite`), or accept that it will not have the full table. See [`skills/c-suite/README.md`](skills/c-suite/README.md).

### Marketing

- [`paid-event-design`](skills/marketing/paid-event-design/): Design the briefing for a paid live event (challenge, workshop, immersion, or long session) whose job is to lead to a larger offer, before any sales copy is written.

### Games

- [`game-spec-driven`](skills/games/game-spec-driven/): Plan, prototype, and validate games and features with adaptive specs, vertical slices, and playtest evidence (skill body in English).

### Dev

- [`scratchpad`](skills/dev/scratchpad/): Keep a living repository scratchpad (`SCRATCHPAD.md`) of short, reusable notes: learnings, decisions, and pitfalls, read before work starts.

### Product management

- [`linear-method`](skills/product-management/linear-method/): Plan, triage, and follow team work in Linear (issues, cycles, projects, initiatives, project updates) using the Linear Method and the official docs.
- [`sprint-retro`](skills/product-management/sprint-retro/): Run a sprint retrospective from evidence (tickets, blockers, metrics), separate a system pattern from a one-off, and close with 2 to 4 actions that have an owner and a success criterion.
- [`flow-metrics`](skills/product-management/flow-metrics/): Read flow metrics (cycle time, throughput, WIP, aging items), name the likely bottleneck, and propose 2 or 3 small, reversible experiments.
- [`assumption-map`](skills/product-management/assumption-map/): Extract and score hidden assumptions in a brief or PRD (desirability, technical feasibility, business feasibility, usability) and pick the riskiest one with the cheapest test.
- [`pre-mortem`](skills/product-management/pre-mortem/): Run a pre-mortem: assume the plan failed, write five failure stories of different causes, separate the most likely from the most lethal, and list early signals and mitigations.
- [`email-to-tasks`](skills/product-management/email-to-tasks/): Pull every explicit and implicit request out of an email or thread, with a quote, owner, verb, deadline, and done-when, plus open questions and a draft confirmation reply.
- [`email-triage`](skills/product-management/email-triage/): Sort an inbox with four verbs (archive, reply now, turn into a task, waiting), the two-minute rule, and two daily triage windows.
- [`learning-roadmap`](skills/product-management/learning-roadmap/): Turn "I want to learn X" into a staged roadmap: foundations first, an order that avoids overload, what to skip, verifiable milestones, and a realistic timeline.
- [`career-transition`](skills/product-management/career-transition/): Build a realistic career-change plan: skills that transfer, real gaps, a staged bridge, a check on financial runway, and a repositioning narrative.
- [`launch-readiness`](skills/product-management/launch-readiness/): Judge whether a product, feature, or offer is ready to launch, and return Go, Conditional Go, or No-Go, with blockers, risks, an owner, and a date.
- [`tech-adr`](skills/product-management/tech-adr/): Record an architecture decision as an ADR: context, real options considered, the decision, upsides and downsides, risks, and a review trigger.
- [`ai-eval-plan`](skills/product-management/ai-eval-plan/): Design the evaluation plan for an AI feature (prompt, model, or agent) before launch: dataset, rubrics, automatic checks, a calibrated judge, a pass bar, and a regression gate.
- [`schema-markup`](skills/product-management/schema-markup/): Generate Schema.org JSON-LD for a page, with required and recommended fields for rich results, plus the validation steps.

Third-party skills I use and recommend, but did not copy here (so you get the author's current version), live in [RECOMMENDED.md](RECOMMENDED.md).

## How to bring this to your bench

**Option 1: skills CLI** (needs Node.js):

```bash
npx skills add ymello/skills-garage --list      # preview
npx skills add ymello/skills-garage             # install
```

**Option 2: copy the folders.** Download the zip (or clone this repo) and copy the skill folder you want into your tool's skills directory, for example `.claude/skills/`, `.agents/skills/`, or `.cursor/skills/` in the project, or the equivalent in your user profile. A skill is the whole folder, not just `SKILL.md`.

## How to ask

Ask in plain language, or call the skill by name. Examples:

- "Prepare this task to run in Orca" loads `orca-workflow`.
- "Define the visual direction of this brand" loads `aesthetic-direction`.
- "Look at this with a C-suite hat: I don't know if this is product, sales, or people" loads `c-suite`.
- "I want to design a paid challenge before writing the page" loads `paid-event-design`.
- "Before we touch this, read the repo scratchpad" loads `scratchpad`.

## Honest notes on the wall

- The Orca skills were written from the official docs and **have not been run on a real Orca**; check `orca --help` before trusting a flag.
- Skills that use `{{a confirmar}}` ask the agent to leave a gap marked instead of inventing the fact.
- Nothing here replaces human review. C-suite and product-management skills must not publish, send, spend, or change anything in a live system without an explicit go-ahead.

## License

[MIT](LICENSE) for what is original in this repository. Adapted work keeps its original license and is listed in [THIRD_PARTY.md](THIRD_PARTY.md). See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to help.

## Português

Skills Garage é uma oficina aberta de skills para agentes de IA (Claude Code, Cursor, Codex e qualquer ferramenta que lê `SKILL.md`).

Aqui está o que eu já usava na bancada e mandava em zip para outras pessoas: escolhido, arrumado na prateleira, com o capô aberto. Leve para o seu repositório o que fizer sentido.

Cada skill é uma pasta com um `SKILL.md` (e, quando precisa, `references/`, `templates/` ou `assets/`). O agente só puxa a skill quando o pedido combina com a descrição dela.

Os nomes das pastas e das skills estão em inglês. O corpo das skills (salvo `game-spec-driven` e alguns guias de design) está em português do Brasil, e a resposta ao usuário deve continuar em pt-BR.

O repositório é [`ymello/skills-garage`](https://github.com/ymello/skills-garage).

### O que tem na prateleira

**Orca:** `orca-setup`, `orca-workflow`, `orca-cli-rules`, `orca-orchestration`, `orca-review`. Desenvolvimento com agentes em worktrees paralelas, guiado por spec.

**Design:** `aesthetic-direction`, `design-system`, `paper`, `html-brandkit`. Direção visual, sistema reutilizável, operação no Paper e brandkit HTML.

**C-suite:** `c-suite` (entrada), `c-suite-ai`, `c-suite-systems`, `c-suite-market`, `c-suite-operations`, `c-suite-technology`. As seis skills foram feitas para ir juntas. Veja [`skills/c-suite/README.md`](skills/c-suite/README.md).

**Marketing:** `paid-event-design`. Briefing de um evento ao vivo pago que existe para vender uma oferta maior, antes de qualquer copy.

**Jogos:** `game-spec-driven`. Spec adaptativa, vertical slices e evidência de playtest (corpo em inglês).

**Dev:** `scratchpad`. Bloco vivo do repositório em `SCRATCHPAD.md`, com aprendizados, decisões e armadilhas, lido antes de trabalhar.

**Product management:** `linear-method`, `sprint-retro`, `flow-metrics`, `assumption-map`, `pre-mortem`, `email-to-tasks`, `email-triage`, `learning-roadmap`, `career-transition`, `launch-readiness`, `tech-adr`, `ai-eval-plan`, `schema-markup`.

Skills de terceiros que eu uso e recomendo, mas não copiei para cá, estão em [RECOMMENDED.md](RECOMMENDED.md).

### Como levar para a sua bancada

```bash
npx skills add ymello/skills-garage --list
npx skills add ymello/skills-garage
```

Ou copie a pasta da skill para `.claude/skills/`, `.agents/skills/` ou `.cursor/skills/`. Uma skill é a pasta inteira.

### Como pedir

Peça em linguagem natural, ou cite a skill pelo nome. Exemplos: "Prepare esta task para rodar no Orca" (`orca-workflow`); "Defina a direção visual desta marca" (`aesthetic-direction`); "Olha isso com cara de C-suite" (`c-suite`); "Quero desenhar um desafio pago antes de escrever a página" (`paid-event-design`); "Antes de mexer nisso, lê o scratchpad do repositório" (`scratchpad`).

### Recados honestos da parede

- As skills do Orca foram escritas a partir da documentação oficial e **não foram executadas num Orca real**; confira com `orca --help` antes de confiar numa flag.
- Skills com `{{a confirmar}}` pedem que o agente deixe a lacuna marcada em vez de inventar o dado.
- Nada aqui substitui revisão humana. Skills de C-suite e de gestão não devem publicar, enviar, gastar ou alterar nada em plataforma sem aprovação explícita.

A licença do que é original aqui é [MIT](LICENSE). Partes adaptadas mantêm a licença de origem, listadas em [THIRD_PARTY.md](THIRD_PARTY.md).
