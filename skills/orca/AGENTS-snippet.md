<!-- Bloco para colar no AGENTS.md do projeto. Os nomes de skill abaixo assumem que estas skills estão instaladas no projeto. -->

## Processo de desenvolvimento com Orca (obrigatório)

Este projeto é desenvolvido no Orca (https://www.onorca.dev), com agentes rodando em worktrees isoladas. As regras abaixo valem para todo agente (Claude Code, Codex, Cursor, Grok ou outro) e têm prioridade sobre hábitos padrão do agente. Instrução explícita do tech lead prevalece sobre elas.

### Spec-driven

- Toda implementação parte de uma **spec aprovada** (requisitos com critérios de aceite, design e lista de tasks), no formato da skill `tlc-spec-driven`.
- Local das specs: **<A DEFINIR POR PROJETO>** (ex.: `specs/` ou `.kiro/specs/`).
- Sem spec aprovada, não crie a worktree de implementação: escreva ou ajuste a spec e peça aprovação.
- Fluxo padrão: **um único agente numa worktree executando uma task da spec**. Orquestração multiagente é exceção.

### Skills obrigatórias

| Quando | Skill |
| --- | --- |
| Antes de qualquer task de código: ciclo da task | `orca-workflow` |
| Antes de qualquer comando `orca` / `orca-ide` | `orca-cli-rules` + skill oficial `orca-cli` (`orca skills get orca-cli`) |
| Só quando a pessoa responsável pedir ou a spec tiver 2+ tasks grandes e independentes | `orca-orchestration` + `orca skills get orchestration --full` |
| Antes de commit, push ou PR | `orca-review` |
| Configurar ou mudar `orca.yaml` e `.worktreeinclude` | `orca-setup` |
| Escrever, ajustar ou ler a spec (sempre antes da worktree) | `tlc-spec-driven` |

### Regras

1. **Uma task da spec = uma worktree = uma branch = um agente**, criada a partir da base padrão do repo. Não trabalhe no checkout primário nem misture tasks.
2. **Referencie a spec e a task** no prompt e no comentário da worktree. Se a task tiver issue, vincule também com `--reference`.
3. **Checkpoint a cada fase** com `orca worktree set --worktree active --comment "<o que, onde, próximo passo>" --workspace-status <todo|in-progress|in-review|completed> --json`. Leia o comentário atual antes (`orca worktree current --json`).
4. **Fases na ordem:** ler a spec → implementar → checkpoint → revisar → testar → commit/push/PR → arquivar. Não pule revisão nem teste. O portão de qualidade confere os critérios de aceite da task.
5. **CLI:** resolva o executável (no Linux é `orca-ide`; nunca `orca` puro fora do terminal do Orca), use `--json`, leia o terminal antes de enviar e **não invente flags**: só o que estiver em `orca skills get orca-cli` ou `--help`.
6. **Git:** hooks sempre rodam (proibido `--no-verify`); sem force push, exceto *force push with lease* com aprovação; amend só em commit não publicado; PR com base, título e descrição conferidos.
7. **Handoff** transfere a posse e encerra o seu papel. Orquestração é exceção: o coordenador nunca divide o trabalho por conta própria, cada worker recebe exatamente uma task da spec, as dependências são as da spec e os gates são resolvidos pelo humano. O disparo é manual ou por automação agendada, sempre assistido.
8. **Segurança:** worktree não é sandbox. Os agentes seguem o modo de permissão configurado no próprio Orca. Nunca coloque segredos em `orca.yaml`. Ações destrutivas ou externas (remover worktree com `--force`, fechar todos os terminais, `orchestration reset`, habilitar automação, compartilhar link de skill, publicar ou fazer deploy) só com pedido explícito.
9. **A definir por projeto** (preencher antes de usar):
   - Local das specs: <ex.: specs/ | .kiro/specs/>
   - Política de branch: <PR obrigatório para main | commit direto na main>
   - Comandos de setup / teste / lint / typecheck: <comandos>
   - Integração com Linear (skill oficial `orca-linear`): <sim | não>
