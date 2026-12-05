---
name: sprint-retro
description: Conduz uma retrospectiva de sprint a partir de evidência (tickets, bloqueios, métricas), separa padrão sistêmico de caso isolado e fecha com 2 a 4 ações com dono e critério de sucesso.
---

# sprint-retro

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de retro: "prepara a retro da sprint", "temas para a retrospectiva".

**Não usar quando:** for análise de incidente (use post-mortem próprio) ou avaliação de pessoa.

## Fontes

- Ferramenta de gestão do time (Linear, Jira ou similar), só leitura, se houver: `{{a confirmar}}`.
- Ações da retro anterior (local: `{{a confirmar}}`).
- Métricas de fluxo, se houver (flow-metrics).

## Fluxo

1. Revise as ações da retro anterior: aconteceram? ajudaram?
2. Levante dados da sprint: planejado x entregue, itens bloqueados ou carregados, incidentes.
3. Extraia temas da evidência, citando ticket ou métrica. Marque cada tema como sistêmico (repete) ou isolado.
4. Monte Começar / Parar / Continuar ligado aos temas.
5. Feche com 2 a 4 ações, cada uma com dono, prazo e como saberemos que funcionou.
6. Escreva sem culpa individual: o achado é sobre processo, não pessoa.

## Contrato de saída

- Seguimento da retro anterior.
- Temas com evidência e classificação.
- Começar / Parar / Continuar.
- Tabela de ações: ação, dono, critério, prazo.
- Se a pessoa quiser registrar na ferramenta de gestão do time: lista exata das issues propostas, para confirmação.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Sem dados da sprint: rode como roteiro de perguntas e marque temas como opinião.
- Mais de 4 ações: corte e diga o que ficou de fora.

## Exemplo

Sprint 14: três tickets carregados pela terceira sprint seguida por espera de revisão. Tema sistêmico. Ação: par de revisão diário, dono {{a confirmar}}, critério: nenhum ticket parado em revisão por mais de 2 dias.

---

> Adaptado de [`sprint-retro-facilitator`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/sprint-retro-facilitator), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
