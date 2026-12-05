---
name: orca-cli-rules
description: Regras do projeto para agentes e scripts que usam a CLI do Orca (worktrees, terminais, chats, handoffs, referências, automações agendadas e navegador embutido). Complementa a skill oficial orca-cli da Stably AI, sem substituí-la. Use antes de rodar qualquer comando orca/orca-ide, ao passar uma tarefa para outro agente ou worktree, ao ler ou enviar entrada a terminais de agentes, ou ao criar automações.
---

# Orca CLI: regras de uso

A CLI `orca` controla um Orca em execução: worktrees, terminais de agentes, arquivos e diffs, navegador embutido, automações e artefatos ([CLI overview](https://www.onorca.dev/docs/cli/overview), [reference](https://www.onorca.dev/docs/cli/reference)). As flags mudam entre versões, então a fonte de verdade é o guia servido pelo próprio binário.

## 1. Resolver o executável uma vez por sessão

Ordem da skill oficial:

1. `ORCA_CLI_COMMAND` definido → usar esse valor (WSL gerenciado).
2. Checkout de desenvolvimento do Orca com `ORCA_DEV_REPO_ROOT` → `orca-dev`.
3. Linux fora de um terminal gerenciado pelo Orca → `orca-ide`. **Nunca** `orca` puro: abre o leitor de tela GNOME Orca.
4. Caso contrário → `orca`.

Se o executável escolhido falhar, reporte o erro exato e pare. Não tente outro executável, porque isso pode atingir outro build do Orca.

## 2. Carregar o guia da versão antes de agir

```bash
orca skills get orca-cli                 # guia de comandos da versão instalada
orca skills get orca-cli --references    # referências opcionais (browser, automations...)
orca <comando> --help                    # o que o guia não cobrir
```

- **Não invente flags de memória.** Se o comando não está no guia nem no `--help`, ele não existe.
- Orca fora do ar → `orca open --json` e tente de novo. Erro `runtime_access_denied` = sandbox bloqueou: peça permissão elevada; não reinicie o Orca.

## 3. Hábitos obrigatórios

- `--json` em toda chamada feita por agente ou script.
- Seletores explícitos (`id:<repoId>::<path>`, `path:`, `branch:`, `issue:`) em scripts; `active`/`current` só dentro da worktree certa. Copie o campo `id` inteiro, porque `repo-123` sozinho é só o repo.
- **Ler antes de enviar:** `terminal read` (ou `--screen` para TUIs) antes de `terminal send`, salvo quando a próxima entrada é óbvia.
- Esperar sem polling cego: `orca terminal wait --terminal <h> --for tui-idle --timeout-ms <ms> --json`.
- Saídas longas: leitura por cursor (`--cursor <nextCursor>`).
- Handles de terminal valem só durante aquele runtime. Depois de restart ou erro `terminal_handle_stale`, rode `terminal list`, pegue o handle novo e nunca mande para os dois.
- Progresso vai em `worktree set --comment` (ver `orca-workflow`), não em mensagens soltas.
- Lançamento sem resposta: repita **o mesmo comando** com `--retry-launch <operationId>`. Não lance de novo, ou você terá dois agentes.

## 4. Começar agentes

```bash
# checkout novo
orca worktree create --name <tarefa> --no-parent --agent codex --prompt "<brief>" --json
# worktree existente
orca agent launch --agent claude --worktree id:<repoId>::<path> --prompt "<brief>" --json
```

`--model` e `--effort` (este exige `--model`) escolhem modelo e esforço. Leia `result.launch.outcome.kind` (chat ou terminal), `outcome.handle` e `prompt.outcome` para confirmar que o brief chegou.

## 5. Handoff × supervisão

- **Handoff** ("passa pra outro agente") transfere a posse e o agente original para. Está pronto quando a worktree, o handle e a entrega do prompt foram reportados. Não espere o outro terminar. **Não** use `orchestration task-create`/`dispatch` para isso.
- **Precisa do resultado de volta, com rastreio** → `orca-orchestration`.
- Prompt leve para um agente que você está acompanhando → `terminal send` / `chat send`.

## 6. Ações com efeito durável (confirmar antes)

- `orca worktree rm ... --force` e `orca terminal close --worktree <sel> --all` apagam estado. Só com pedido explícito.
- Automações agendadas: criar sempre com `--disabled`, inspecionar, rodar manualmente uma vez e só então habilitar. Use `--timezone America/Sao_Paulo` quando o horário importa.

```bash
orca automations create --name "<nome>" --trigger weekdays --time 09:00 \
  --prompt "<prompt>" --provider codex --repo <repo> --disabled --json
```

- Compartilhar skills por link (`orca skills share`) exige permissão desligada por padrão em Settings. Trate o link como credencial e não o publique sem aprovação.
