---
name: flow-metrics
description: Interpreta métricas de fluxo (cycle time, throughput, WIP, itens envelhecendo) de um time, aponta o gargalo provável e propõe 2 a 3 experimentos pequenos e reversíveis.
---

# flow-metrics

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido para ler cycle time, throughput ou WIP: "o que essas métricas dizem?", "por que a entrega está lenta?".

**Não usar quando:** for planejamento de sprint (use sprint-retro para retrospectiva) ou meta individual de desempenho.

## Fontes

- Ferramenta de gestão do time (Linear, Jira ou similar), só leitura, se houver: `{{a confirmar}}`.
- Exportação ou print de métricas enviada pela pessoa responsável.

## Fluxo

1. Peça as métricas: cycle time como distribuição (p50 e p85), throughput por período, WIP atual e itens parados. Peça histórico de alguns períodos.
2. Registre contexto: tamanho do time, tipo de trabalho, mudanças recentes (férias, reorganização, processo novo).
3. Leia as métricas juntas, nunca uma isolada. Cycle time subindo, throughput parado e WIP alto indica que o time começa demais e termina de menos.
4. Use a Lei de Little (cycle time ≈ WIP ÷ throughput) para testar se WIP é a alavanca.
5. Compare com a linha de base do próprio time, não com número de mercado.
6. Proponha 2 a 3 experimentos (ex.: limite de WIP em Revisão), cada um com o que observar.
7. Nomeie como a métrica pode ser manipulada (tickets fatiados só para encolher cycle time) e a alternativa honesta.

## Contrato de saída

- Tabela: métrica, leitura, saúde (verde, amarelo, vermelho).
- Gargalo provável, com o raciocínio que liga as métricas.
- Experimentos com sinal a observar.
- Armadilha de manipulação.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Só há médias: diga que a cauda não pode ser lida e peça a distribuição.
- Um único período: não declare tendência.

## Exemplo

Time de 5 pessoas, p85 de cycle time subiu de 6 para 11 dias, throughput estável, WIP de 14. Leitura: excesso de trabalho iniciado. Experimento: WIP máximo de 8 por duas semanas; observar p85.

---

> Adaptado de [`flow-metrics-interpreter`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/flow-metrics-interpreter), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
