---
name: orca-review
description: Revisão e QA de mudanças feitas por agentes no Orca antes de commit, push ou PR, conferindo os critérios de aceite da spec e da task. Cobre o diff contra a base, Annotate AI Diff com envio em lote ao agente, Attribution (linhas de IA × humanas), testes, hooks e regras seguras de commit, amend e force push. Use sempre que uma worktree estiver pronta para revisão, ao revisar o PR de outro agente ou ao escolher o vencedor entre worktrees paralelas.
---

# Orca: revisão e QA

Fontes: [Review an AI diff](https://www.onorca.dev/docs/recipes/review-ai-diff), [Annotate AI Diff](https://www.onorca.dev/docs/review/annotate-ai-diff), [Attribution](https://www.onorca.dev/docs/review/attribution), [Commit & push](https://www.onorca.dev/docs/review/commit-push).

## Loop de revisão

1. Abrir o diff da worktree contra o *start-from ref*.
2. Em cada hunk: a mudança é necessária para a task? É mínima? Segue o padrão do arquivo e o design da spec?
3. Usar **Attribution** para priorizar: linhas marcadas como IA recebem mais escrutínio. A atribuição é local e não vai pro git.
4. Comentar com **Annotate AI Diff**, em frases completas.
5. No fim, **Send to agent** manda todos os comentários num prompt só.
6. Quando o agente ficar ocioso, reabrir o diff, resolver os comentários atendidos e deixar follow-ups.
7. Repetir até ficar limpo. Só então commit.

## Portão de qualidade (todos obrigatórios)

- [ ] A worktree referencia a spec e a task executada.
- [ ] **Cada critério de aceite da task** (e os requisitos da spec que ela cobre) foi conferido, com o teste ou a verificação que o comprova.
- [ ] O diff não vai além da task. Escopo extra volta para a spec, com nova aprovação.
- [ ] O design da spec foi seguido; divergências estão justificadas e aprovadas.
- [ ] Testes, lint e typecheck passando na worktree.
- [ ] UI verificada no navegador embutido, quando houver UI.
- [ ] Sem segredo, `.env` ou arquivo gerado indevido no diff.
- [ ] Checkpoint `--workspace-status in-review` com o resumo.

## Regras de commit e push

- Hooks de pre-commit rodam sempre. Falhou → corrigir, inclusive com **Fix with AI**, que só pede reparo. **Proibido** `--no-verify` ou contornar hook.
- Mensagem gerada com **Generate with AI** é rascunho: revisar antes de commitar.
- **Amend** só em commit não publicado. Commit já enviado exige confirmação do humano.
- Push normal. Branch reescrita → só **Force push with lease** (`--force-with-lease`), com aprovação explícita. Nunca force push comum.
- PR: conferir base, título, descrição e draft antes de criar. Use `Fixes`/`Refs` conforme o vínculo com a issue.
- Conflitos: **Review conflicts** primeiro; **Resolve with AI** só com revisão do resultado. Desistiu? **Abort merge/rebase**.

## Worktrees paralelas (corrida de agentes)

Revise cada diff, aplique este loop ao vencedor, faça commit/push/PR a partir dele e apague as worktrees perdedoras. Onde os agentes concordam, a resposta tende a estar certa. Onde divergem, está a parte difícil: registre isso no PR.
