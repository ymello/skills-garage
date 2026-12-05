---
name: linear-method
description: >-
  Use ao planejar, organizar, triar ou acompanhar trabalho de times no Linear
  (issues, ciclos, projetos, iniciativas, project updates) seguindo o Linear
  Method e as docs oficiais.
---
# Linear Method  -  como conduzir agilidade no Linear

Use esta skill para planejar, organizar e acompanhar o trabalho de times no Linear seguindo o Linear Method e a documentação oficial. Tudo marcado como **[Método]** ou **[Docs]** tem fonte na seção Fontes. O que vem marcado como **[Convenção sugerida]** é recomendação desta skill, não regra oficial: trate como padrão ajustável.

Regra de ouro: antes de escrever no Linear (criar, editar, mover, arquivar), confirme com o responsável o que vai mudar, a menos que a operação já tenha sido autorizada. Leitura é livre.

## 1. Princípios do método [Método]

- **Construa para quem cria.** Manter as pessoas produtivas importa mais do que gerar relatórios perfeitos.
- **Feito para o propósito.** Não invente fluxos novos pra cada time; isso vira caos quando a empresa cresce.
- **Crie ritmo, não faça sprint.** Trabalhe em cadência (ciclos), num ritmo saudável, sem correr até o fim.
- **Direção com significado.** Milestones, projetos e iniciativas entram no planejamento semanal.
- **Busque clareza.** Não invente termos. Projeto se chama projeto.
- **Diga não ao trabalho inútil.** Remova ou automatize o "trabalho em volta do trabalho".
- **Primeiro simples, depois poderoso.**
- **Decida e siga em frente.** Nem sempre existe a melhor resposta.

Práticas:
- Defina iniciativas ambiciosas e reserve espaço para trabalho não planejado.
- Ligue o trabalho do dia a dia a metas maiores por meio de projetos; revise projetos e datas-alvo nas reuniões de iniciativas e puxe trabalho dos projetos ao planejar ciclos.
- Ciclos de n semanas (2 é o mais comum). Não sobrecarregue; o que não terminou rola automaticamente.
- Backlog gerenciável: não guarde todo pedido para sempre, os importantes voltam.
- Misture funcionalidade e qualidade: bugs, correções e ferramental entram nos ciclos.
- Todo projeto e toda issue têm **um** dono nomeado.
- Specs de projeto curtas: porquê, o quê e como.
- Anexe pedidos e feedback de usuários à issue relevante.
- Issues tão pequenas quanto possível; conclua várias por semana.
- Meça progresso com trabalho real (diff de código ou design); evite PRs gigantes.
- Times multifuncionais (design + engenharia) e changelog.

## 2. Direção: metas e prioridade [Método]

- **Metas úteis:** mensuráveis, trabalhando de trás pra frente a partir da meta (ex.: 10 usuários → 100 → US$ 1.000 de MRR).
- **Habilitadores e bloqueios:** classifique como *enabler* (nova funcionalidade que dá valor) ou *blocker* (atrito que impede o uso). Pergunte: impede alguém de usar o produto ou é "seria bom ter"? É importante agora? Ajuda nas metas maiores?
- **Projetos enxutos:** 1–3 semanas com 1–3 pessoas. Correções pequenas levam horas ou um dia. Se não der pra reduzir, divida em etapas.
- **Momentum:** decida hoje e aja hoje; na dúvida, aja e corrija depois.
- **Construa com usuários:** pergunte qual é o problema, resolva o problema e não a feature, ouça o público certo.
- **Lance e continue lançando**, com changelog público.

## 3. Estrutura no Linear

| Nível | O que é | Regras |
|---|---|---|
| Workspace | Contém um ou vários times | [Docs] |
| Time | Pessoas que trabalham juntas com frequência; tem workflow, ciclos, triagem e labels próprios | [Docs] Uma pessoa pode estar em vários times |
| Iniciativa | Agrupa projetos em torno de um objetivo. Status: Proposed, Planned, Active, Completed, Canceled. Owner, lead team, data-alvo, prioridade, labels | [Docs] Para agrupar por filtro, use *project views* |
| Projeto | Grupo de issues com resultado claro ou data planejada; pode ser compartilhado entre times | [Docs] Obrigatórios: nome e status. Recomendados: lead, ícone, overview. O lead escreve a spec e conduz |
| Milestone | Etapa dentro do projeto, com data-alvo opcional e % de progresso | [Docs] Se ficar grande, vira projeto |
| Ciclo | Período fixo de 1–8 semanas, recorrente, não amarrado a release | [Docs] |
| Issue | Unidade de trabalho; pertence a um time; título e status obrigatórios; só um projeto | [Docs] |
| Sub-issue | Divide issue grande demais pra uma só, pequena demais pra projeto | [Docs] Herda time, prioridade e projeto, não labels |

[Convenção sugerida] Iniciativa = objetivo de trimestre/semestre. Projeto = entrega de 1–3 semanas. Milestone = marco demonstrável. Issue = tarefa que fecha em horas ou poucos dias.

## 4. Escrevendo boas issues [Método]

O Linear **não usa user stories** (considera antipadrão). Issues curtas, em linguagem simples, descrevendo a tarefa.

- **Título:** curto, verbo no imperativo. Ex.: "Adicionar filtro por status na lista de pedidos", não "Como usuário eu quero...".
- **Descrição:** opcional; só o contexto necessário e links.
- **Bug ou pedido:** cite o feedback do usuário literalmente e linke a conversa original.
- **Resultado definido:** código, design, documento ou ação. Se não for tarefa, vira ideia de projeto, documento, ou é quebrada.
- **Exceções aceitas:** placeholders como "Explorar design" ou "Escrever spec do projeto".
- **Cada um escreve as próprias issues.** Ao escrever para outra pessoa, descreva o problema e deixe quem executa definir a solução.
- **Experiência do usuário se discute na spec do projeto**, não na issue.

[Convenção sugerida] Modelo mínimo quando houver descrição:
```
Contexto: 1–3 linhas + link
Feito quando: critério(s) verificável(is)
Fora de escopo: (opcional)
```
Se não cabe no ciclo, quebre em sub-issues ou várias issues.

## 5. Triagem [Docs]

- Caixa de entrada do time: issues de integrações (Slack, Sentry, suporte), de quem não é do time e as criadas na view Triage.
- **Ações:** Accept (vai pro status padrão, comentário opcional), Decline (Canceled, com explicação), Mark as duplicate (mescla na canônica, levando anexos e pedidos) e Snooze (volta na data ou com atividade nova).
- Para pedir informação, comente e mantenha em Triage, ou use snooze.
- Dá para exigir prioridade antes de sair da triagem (Team Settings > Triage).
- **Triage responsibility:** escala rotativa. Triage Rules e Triage Intelligence automatizam roteamento (planos Business/Enterprise).
- Issues em triagem ficam fora das views por padrão; filtre pelo status "Triage".

[Convenção sugerida]
1. Esvaziar a fila pelo menos uma vez por dia útil.
2. Toda issue aceita sai com prioridade, label de tipo e, se couber, projeto.
3. Recusar com motivo ("não é tarefa", "baixa prioridade sem dono" são válidos).
4. Na dúvida, aceitar no Backlog, não no ciclo.

## 6. Status e workflow [Docs]

- Workflow por time, padrão **Backlog > Todo > In Progress > Done > Canceled**; duplicatas vão para *Duplicate*.
- **Categorias:** Backlog, Unstarted, Started, Completed, Canceled (e Triage quando habilitada).
- Workflow do próprio Linear: Backlog (Icebox, Backlog), Unstarted (Todo), Started (In Progress, In Review, Ready to Merge), Completed (Done), Canceled (Canceled, Could not reproduce, Won't Fix).
- **Automações de sub-issues** (opcionais, por time): a pai fecha quando todas as sub-issues terminam, e vice-versa.

[Convenção sugerida]
- Backlog = aceito, não planejado. Todo = planejado no ciclo atual. In Progress = alguém trabalhando agora. In Review = aguardando revisão. Done = entregue.
- No máximo 1–2 issues In Progress por pessoa; nada In Progress sem responsável.
- Não crie status além do necessário.

## 7. Prioridade e estimativa [Docs]

**Prioridade:** No priority, Low, Medium, High, Urgent. Sem prioridades personalizadas, de propósito; para mais granularidade use status ou labels. Urgent notifica o responsável, inclusive por e-mail. Projetos também têm prioridade.

**SLAs** (opcional, Settings > Issues > SLAs): padrão de 24 h para Urgent e 1 semana para High; sem SLA para Medium, Low e No priority. Valem na criação/atualização, não retroativamente. Quem acompanha é notificado quando está em risco ou estourou.

**Estimativa:** Exponential (1, 2, 4, 8, 16), Fibonacci (1, 2, 3, 5, 8), Linear (1–5) e T-shirt (XS–XL, vira Fibonacci nos gráficos). Escala estendida acrescenta dois valores. Issue sem estimativa conta como 1 ponto por padrão (desligável). Ciclos e projetos usam as estimativas para calcular escopo.

[Convenção sugerida]
- **Urgent:** incidente ou cliente bloqueado, agora.
- **High:** entra neste ciclo.
- **Medium:** próximos ciclos.
- **Low:** quando sobrar espaço.
- Estimativa acima de 5 (Fibonacci) ou L deve ser quebrada.
- Uma única escala por time; não troque no meio do caminho.

## 8. Labels [Docs]

- Labels de workspace (comuns, ex.: "Bug") ou de time.
- **Label groups**: um nível de aninhamento, só uma label por grupo por issue, até 250 labels por grupo. Sub-times herdam do time pai.
- Projetos e iniciativas têm labels próprias; grupos de iniciativa podem ser de seleção única ou múltipla.

[Convenção sugerida] Poucos grupos:
- **Tipo:** Bug, Feature, Improvement, Chore/Debt.
- **Área:** frontend, backend, mobile etc.
- **Origem:** cliente, interno.

Não use labels para o que já é propriedade nativa (prioridade, status, estimativa).

## 9. Ciclos e rituais [Docs + Método]

**Configuração [Docs]:** 1–8 semanas, dia de início fixo, cooldown opcional (pausa, dívida técnica, planejamento; não dá para atribuir issues ao cooldown). Até 15 ciclos futuros.

**Automações [Docs]:**
- O que não terminou rola para o próximo ciclo, exceto o que foi para Backlog, Triage, Canceled ou Done durante o cooldown.
- Issues Started ou Completed sem ciclo podem entrar automaticamente no ciclo atual.
- Issues concluídas logo após o fim do ciclo, antes do próximo, contam no anterior.

**Gráfico [Docs]:** linha cinza = escopo, azul pontilhada = meta, azul sólida = concluídas. Na meta ou acima, o time está no ritmo. *Cycle success* = concluídas + 25% das iniciadas.

**Rituais [Convenção sugerida, alinhada ao método]:**
- **Planejamento (início do ciclo):** puxe dos projetos ativos e do backlog priorizado, reserve folga para não planejado e bugs, use a média dos últimos ciclos como teto.
- **Sync semanal:** leia os project updates em silêncio e reaja (✋ pergunta, ▶️ pedir demo), como o Linear faz [Docs].
- **Revisão do ciclo (fim ou cooldown):** escopo vs. concluído, o que rolou e por quê, limpeza leve do backlog.

## 10. Project updates, saúde e roadmap [Docs]

- Update com saúde (**On track / At risk / Off track**) e texto livre com status, desafios e próximos passos. O lead posta o primeiro; depois qualquer membro.
- Lembretes configuráveis (ex.: semanal às quartas) e canal de Slack. No Linear, o lead posta updates semanais.
- O update mostra automaticamente o progresso desde o último quando a variação passa de 2%.
- Iniciativas têm updates próprios, com lembretes.
- **Roadmap:** view de Initiatives e timeline de projetos (agrupado por data-alvo), com milestones e %.

[Convenção sugerida] Modelo de update:
```
Saúde: On track | At risk | Off track
Desde o último update: 2–4 bullets do que foi entregue (com links)
Próximos passos: 2–3 bullets
Riscos/bloqueios: o que precisa de decisão e de quem
Data-alvo: mantida | mudou para X (motivo)
```
Marque At risk na primeira dúvida séria, não na véspera.

## 11. Antipadrões

- User stories e cerimônia em vez de tarefas claras [Método].
- Backlog infinito, tudo guardado "para um dia" [Método].
- Ciclos sobrecarregados ou tratados como corrida [Método].
- Projetos gigantes, com muita gente ou sem dono único [Método].
- Issues enormes e PRs gigantes [Método].
- Termos inventados e fluxos personalizados demais por time [Método].
- Muitos status e labels duplicando prioridade, ou prioridade inflacionada [Docs + Convenção].
- Discutir experiência do usuário na issue em vez da spec [Método].
- Construir a feature pedida sem entender o problema [Método].
- Project update atrasado ou sempre "On track" [Convenção].

## 12. Checklists de rotina e ferramentas MCP do Linear

Nomes típicos do servidor MCP oficial do Linear. Confira o esquema com a ferramenta de descoberta antes de chamar; nomes e parâmetros podem mudar.

**Contexto inicial (uma vez por sessão):** `get_workspace`, `list_teams`, `list_issue_statuses`, `list_issue_labels`, `list_projects`, `list_cycles`, `list_users`.

**Triagem (diária):**
1. `list_issues` filtrando status Triage por time; abrir as duvidosas com `get_issue`.
2. Decidir entre aceitar, recusar, duplicata ou pedir informação; aplicar com `save_issue` (status, prioridade, labels, projeto, responsável) e comentar com `save_comment`.
3. Plantão: `get_triage_responsibility`.

**Planejamento semanal / do ciclo:**
1. Ciclo atual e próximo com `list_cycles`; issues do ciclo e o que rolou com `list_issues`.
2. Projetos ativos e milestones com `list_projects`, `get_project`, `list_milestones`.
3. Montar o ciclo com `save_issue` (cycle, estimate, assignee, priority); quebrar trabalho grande com `save_issue` com parent.
4. Conferir carga por pessoa e escopo contra a média dos ciclos anteriores.

**Revisão do ciclo:**
1. `list_cycles` (histórico) e `list_issues` do ciclo fechado.
2. Registrar aprendizados num documento (`save_document`) ou comentário.
3. Limpar o backlog: recusar ou arquivar o que não volta, sempre com confirmação.

**Project update (semanal):**
1. Juntar fatos com `get_project`, `list_milestones`, `list_issues` (concluídas e bloqueadas) e `get_status_updates`.
2. Redigir no modelo da seção 10 e publicar com `save_status_update` (project, health, body) **depois de o lead aprovar**.
3. Criar ou ajustar projeto e milestone: `save_project`, `save_milestone`.

**Labels e templates:** `list_issue_labels`, `save_issue_label`, `retire_issue_label`, `list_templates`, `get_template`.

**Dúvida sobre um recurso:** use `search_documentation` antes de supor.

**Limites:** o MCP pode não expor configurações de time (ciclos, SLAs, triage rules, workflow) nem a criação/edição de iniciativas. Sem ferramenta, oriente a mudança pelo app (Settings) em vez de inventar uma chamada.

## Fontes

Linear Method: https://linear.app/method, /method/introduction, /method/product-direction, /method/set-useful-goals, /method/prioritize-enablers-and-blockers, /method/scope-projects, /method/building-with-momentum, /method/write-issues-not-user-stories, /method/manage-design-projects, /method/build-with-users, /method/launching, /method/build-in-public.

Docs (https://linear.app/docs/...): conceptual-model, teams, initiatives, projects, project-milestones, project-status, project-priority, initiative-and-project-updates, use-cycles, cycle-graph, triage, configuring-workflows, priority, estimates, sla, labels, parent-and-sub-issues; changelog https://linear.app/changelog/2023-03-16-slas.

Observação: /method/cycles, /projects, /issues, /triage, /labels, /estimates não existem como subpáginas do Method (404); esses temas vêm das docs.
