---
name: orca-orchestration
description: Exceção ao fluxo padrão de um agente por worktree. Regras para coordenar vários agentes no Orca com a camada de orquestração (Runs, Tasks, Dispatches, workers supervisionados, mensagens e decision gates) executando tasks de uma spec aprovada. Use só quando a pessoa responsável pedir ou quando a spec aprovada já tiver duas ou mais tasks grandes e independentes; não use para handoff simples, prompt avulso ou para dividir trabalho que a spec não dividiu.
---

# Orca: orquestração multiagente (exceção)

Fonte: [Orchestration](https://www.onorca.dev/docs/cli/orchestration). Antes de **alterar qualquer estado** de orquestração, carregue o guia completo: `orca skills get orchestration --full`. O comando legado `orchestration run` foi aposentado.

## Exceção, não padrão

O fluxo padrão do projeto é **um único agente numa worktree executando uma task da spec** (skill `orca-workflow`). A orquestração só roda em uma destas condições:

1. A pessoa responsável pediu orquestração explicitamente; ou
2. A spec aprovada já tem **duas ou mais tasks grandes e independentes**, que podem avançar em paralelo sem editar os mesmos arquivos.

Fora disso, use o fluxo padrão. Na dúvida, pergunte à pessoa responsável antes de criar um Run.

## Disparo, sempre assistido

- **Manual:** a pessoa responsável manda a task (ou o conjunto de tasks) da spec que deve ser executada, e o coordenador monta o Run com elas.
- **Automação agendada do Orca:** uma automação (`orca automations`, ver `orca-cli-rules`) pode iniciar o coordenador, criada com `--disabled`, testada manualmente e habilitada só com aprovação da pessoa responsável.
- Nos dois casos a pessoa responsável acompanha o Run: ela resolve os gates, decide os merges e pode parar o trabalho a qualquer momento.

## A spec é a única fonte da divisão

- O coordenador **nunca cria divisão própria**. Ele não quebra, junta nem inventa tasks.
- Cada worker recebe **exatamente uma task da spec**. O `--spec` da task do Orca aponta para a spec e para o ID da task, com os critérios de aceite.
- As dependências do Run são **apenas as declaradas na spec**, informadas com `--deps` na criação da task (guia oficial, `orca skills get orchestration --reference coordinator-loop`).
- Se a spec não tiver a divisão ou as dependências necessárias, pare e peça à pessoa responsável que atualize e aprove a spec. Não preencha a lacuna.

## Quando usar cada ferramenta

| Situação | Ferramenta |
| --- | --- |
| Prompt pontual a um agente que você observa | `orca terminal send` / `chat send` |
| Passar a posse da task, sem acompanhar | handoff (`orca-cli-rules`) |
| Worker que precisa reportar `worker_done`, perguntar ao coordenador e ser rastreado | `orchestration worker-start` |
| Tasks da spec com dependências declaradas (DAG) | Run + tasks + workers + gates |

## Modelo

- **Run**: namespace durável e caixa de entrada do coordenador. Não agenda workers.
- **Task**: spec, dependências e status (`pending`, `ready`, `dispatched`, `completed`, `failed`, `blocked`).
- **Dispatch**: uma tentativa da task num terminal. A conclusão vale pelo dispatch ativo.
- **Decision gate**: pergunta do coordenador que bloqueia a task até ser resolvida.

## Loop supervisionado (resumo)

```bash
orca orchestration run-create --objective "Executar tasks <IDs> da spec <caminho-da-spec>" --json
orca orchestration task-create --spec "Task <ID> da spec <caminho-da-spec>; critérios de aceite na spec" --task-title "<ID>: <título da task>" --json
# task que depende de outra, conforme a spec:
orca orchestration task-create --spec "Task <ID> da spec <caminho-da-spec>" --deps <json_array> --json
orca orchestration task-list --ready --brief
orca orchestration worker-start --task <taskId> --worktree new-child --name <slug-da-task> --agent <agente> --setup run --json
```

## Regras do projeto

1. **Uma worktree filha por worker que edita código** (`--worktree new-child`). Workers só de leitura podem usar `current`.
2. **Uma task da spec por worker.** O worker segue o `orca-workflow` dentro da própria worktree.
3. Contrato do worker: enviar `worker_done` **exatamente uma vez**, mesmo em falha, com `--outcome`, um resumo (o que foi feito, o que foi encontrado, o que falta) e os IDs de task **e** dispatch.
4. Dúvidas do worker vão por `orca orchestration ask`, não por prompt local da TUI. Depois de perguntar, o worker encerra o turno.
5. **Gates ficam com o humano.** Decisões que mudam escopo, como mexer num componente compartilhado ou mesclar na branch da task, viram gate, e quem resolve é a pessoa responsável.
6. Depois de um `worker_done` aceito, use `worker-release`, e não um `terminal close` genérico. Para reler a saída, use `worker-read`.
7. `orchestration reset` afeta o estado global do runtime: só com aprovação, e nunca com outro coordenador ativo.
8. O resultado de cada worker passa pela `orca-review`, incluindo os critérios de aceite da task, antes de entrar na branch de integração.
