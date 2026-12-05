---
name: pre-mortem
description: Faz o pre-mortem de um plano: presume que fracassou e escreve cinco histórias de falha de causas diferentes, separa a mais provável da mais letal, sinais precoces e mitigações.
---

# pre-mortem

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "pre-mortem", "de que jeitos isso pode dar errado antes de eu me comprometer?".

**Não usar quando:** o plano já estiver em execução e o problema já tiver acontecido (faça debrief) ou for ataque às premissas (strategy-red-team).

## Fontes

- O plano, o prazo de avaliação e o que está em jogo.

## Fluxo

1. Colete plano, prazo em que se saberá se funcionou, o que está em jogo e preocupações já conhecidas.
2. Presuma que falhou.
3. Escreva cinco histórias concretas, uma por raiz: execução, timing ou mercado, pessoas, fator externo, premissa errada.
4. Separe a mais provável da mais letal.
5. Para as principais, nomeie o sinal precoce observável.
6. Proponha mitigações para agora, ordenadas por alavanca.

## Contrato de saída

- Cinco histórias.
- Mais provável e mais letal.
- Sinais precoces.
- Mitigações priorizadas.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não invente probabilidade numérica; use baixo, médio, alto com justificativa.

## Exemplo

Lançamento de mentoria em janeiro. Mais letal: premissa errada, o público quer curso gravado e não encontro ao vivo. Sinal: menos de {{a confirmar}} reservas na primeira semana.

---

> Adaptado de [`pre-mortem-panel`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/pre-mortem-panel), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
