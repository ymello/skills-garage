---
name: ai-eval-plan
description: Desenha o plano de avaliação de uma feature de IA (prompt, modelo, agente) antes de lançar: dataset, rubricas, checagens automáticas, juiz calibrado, barra de aprovação e gate de regressão.
---

# ai-eval-plan

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "como avaliar esse prompt/agente", eval harness, métricas de qualidade de IA ou gate de regressão.

**Não usar quando:** for avaliar pessoa, conteúdo editorial (editorial-review) ou benchmark público de modelo.

## Fontes

- Descrição da feature, exemplos reais ou logs.

## Fluxo

1. Defina a tarefa e o que é resposta boa e ruim, em uma linha cada.
2. Liste os modos de falha que importam (alucinação, formato, segurança, tom, latência).
3. Monte o dataset: origem (logs reais antes de sintéticos), conjunto rápido e completo, casos de borda e adversariais.
4. Defina rubrica 1 a 5 com âncoras por dimensão.
5. Coloque checagens determinísticas antes do juiz por LLM (JSON válido, campos, sem dado pessoal, latência).
6. Calibre o juiz por LLM contra rótulos humanos numa amostra.
7. Defina baselines e a barra de aprovação antes de rodar.
8. Descreva o gate de regressão em CI e a queda que bloqueia merge.

## Contrato de saída

- Plano nas 6 seções: medida, dataset, métricas e rubrica, baselines, barra, gate.
- Barra numérica explícita (valores `{{a confirmar}}` se não houver dado).
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não deixe exemplos do eval entrarem no prompt.
- Não defina a barra depois de ver as notas.
- Não rode o eval nem altere CI sem pedido.

## Exemplo

Agente de triagem de leads: 120 casos de logs reais, 20 adversariais. Barra: correção média ≥ {{a confirmar}}, zero falhas de dado pessoal.

---

> Adaptado de [`ai-eval-plan`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/ai-eval-plan), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
