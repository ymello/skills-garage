---
name: orca-workflow
description: Processo de desenvolvimento obrigatório no Orca, guiado por spec. Cada worktree recebe uma task de uma spec aprovada (requisitos, design e tasks) e um único agente a executa nas fases ler spec → implementar → checkpoint → revisar → testar → commit/push/PR → arquivar, com regras de branch, base e checkpoints de status. Use ao iniciar, retomar ou encerrar qualquer tarefa de código num projeto que usa Orca, inclusive bug fix pequeno.
---

# Orca: fluxo de desenvolvimento

O Orca é *worktree-native*: cada tarefa ganha sua própria cópia do repo, com branch e terminais próprios, e é isso que deixa agentes paralelos seguros. O ciclo oficial por feature é **Create → Work → Review → Ship → Archive/Delete** ([Worktrees](https://www.onorca.dev/docs/model/worktrees)). Este fluxo encaixa o desenvolvimento guiado por spec (spec-driven) nesse ciclo.

## Spec-driven: a entrada de toda worktree

- Nenhuma worktree começa sem uma **spec aprovada** pelo humano, no formato spec-driven do projeto: requisitos (com critérios de aceite), design e lista de tasks. A skill de referência é `tlc-spec-driven`.
- Local da spec: **<A DEFINIR POR PROJETO>**, por exemplo `specs/<feature>/` ou `.kiro/specs/<feature>/`.
- Spec ainda não aprovada? Pare na fase de spec (Specify → Design → Tasks) e peça aprovação antes de criar a worktree de implementação.
- Cada worktree executa **exatamente uma task** da spec e referencia a spec e a task (ver fase 0).
- Mudou o escopo durante a implementação? Atualize a spec e peça nova aprovação. Não amplie a task por conta própria.

## Regras fixas

1. **Fluxo padrão: um único agente, numa única worktree, executando uma task da spec.** Orquestração multiagente é exceção (skill `orca-orchestration`).
2. **Uma task = uma worktree = uma branch.** Nunca duas tasks na mesma worktree; nunca trabalhar direto no checkout primário.
3. **Base padrão do repo** (normalmente `origin/main`). Só empilhar sobre outra branch quando o trabalho empilhado for pedido explicitamente.
4. **Referencie a spec e a task** na criação: caminho e ID no prompt e no comentário da worktree. Se a task tiver issue (Linear, GitHub, GitLab ou Jira), vincule também com `--reference`.
5. **Checkpoint a cada mudança de fase** com `worktree set --comment` e `--workspace-status`.
6. **Nada vai para o remoto sem revisão do diff, testes passando e critérios de aceite da task conferidos** (skill `orca-review`).
7. Toda chamada de CLI segue a skill `orca-cli-rules`: executável certo, `--json` e nenhuma flag inventada.

## Fases

### 0. Criar a worktree da task

Pelo app (Create Workspace, com Project, agente e issue) ou pela CLI:

```bash
orca worktree create --name <slug-da-task> --no-parent --agent <agente> \
  --reference <url-da-issue-da-task> \
  --prompt "Execute a task <ID> da spec <caminho-da-spec>. Leia requisitos, design e tasks antes de editar." --json
orca worktree set --worktree <id-retornado> \
  --comment "task <ID> da spec <caminho-da-spec>; lendo a spec" --workspace-status todo --json
```

- `--no-parent` sem `--base-branch` cria uma task independente na base padrão.
- `--reference` só aceita URLs (ou chaves Jira). Sem issue, omita a flag e deixe a spec e a task no prompt e no comentário.
- `--setup inherit` (padrão) segue a política do repo; o `orca.yaml` define o setup.

### 1. Ler a spec

- Leia os requisitos, o design e a task atribuída, além do `AGENTS.md` e do código afetado, antes de editar.
- Anote os critérios de aceite da task: eles são o portão da fase de revisão.
- Se a spec estiver ambígua ou conflitar com o código, pare e pergunte ao humano. Não decida sozinho.
- Checkpoint: `--workspace-status in-progress`, com a task e o plano em uma linha.

### 2. Implementar e fazer checkpoints

- Implemente só o que a task pede, com mudanças mínimas e no estilo do arquivo.
- Checkpoints nos momentos que a doc recomenda: fatia relevante pronta, hipótese confirmada ou refutada, bloqueio, transição investigação → correção → verificação.
- Formato: primeira linha = o que aconteceu, onde, e o próximo passo.

```bash
orca worktree current --json   # ler antes de escrever, para não apagar contexto do humano
orca worktree set --worktree active \
  --comment "debounce no SearchBar (src/components/SearchBar.tsx); rodando testes" \
  --workspace-status in-progress --json
```

### 3. Revisar

- Seguir `orca-review`: diff contra a base, Annotate AI Diff e Attribution, conferindo o diff contra a task e os critérios de aceite.
- Checkpoint: `--workspace-status in-review`.

### 4. Testar

- Rodar testes, lint e typecheck do projeto (comandos **a definir por projeto**, registrados no `AGENTS.md`) em terminal da própria worktree:

```bash
orca terminal create --worktree active --title "tests" --command "<comando de teste>" --json
```

- UI: validar no navegador embutido do Orca (skill oficial `orca-cli`, referência browser).
- Confirme cada critério de aceite da task com teste ou verificação registrada.

### 5. Entregar (commit, push, PR)

- Commit pelo painel Source Control ou git normal. Hooks de pre-commit **sempre rodam**; falhou, corrige (pode usar **Fix with AI**), nunca contorna.
- Push normal. Force push só com **Force push with lease** e aprovação explícita.
- PR pelo painel, conferindo base, título, descrição e draft. **Generate pull request details with AI** é rascunho e precisa ser revisado.
- Política de branch (PR obrigatório ou commit direto na main): **a definir por projeto**, registrada no `AGENTS.md`.

### 6. Encerrar

- Depois do merge: marque a task como concluída na spec, aplique `--workspace-status completed` e arquive ou remova a worktree.
- Branch não mesclada que o git preservar: revisar em **Review N Branches** antes de forçar exclusão.
- `orca worktree rm` exige seletor explícito (não aceita `active`/`current`).

## Paralelismo (exceção)

- O padrão continua sendo um agente por worktree, executando uma task.
- Várias tasks independentes da mesma spec podem rodar em worktrees separadas, cada uma com seu agente, quando o humano pedir.
- Corrida de agentes (mesma task, mesma base, 2 ou 3 worktrees, escolher o melhor diff) só quando o humano pedir. A doc sugere que a divergência entre agentes mostra onde está a parte difícil. Apague as worktrees perdedoras.
- Coordenação com Runs, workers e gates: skill `orca-orchestration`, que só roda nas condições descritas nela.
- Passar a task adiante sem supervisão: *handoff* da skill `orca-cli-rules`.
