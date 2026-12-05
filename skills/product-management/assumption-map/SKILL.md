---
name: assumption-map
description: Extrai e pontua premissas escondidas de um brief ou PRD nas lentes desejabilidade, viabilidade técnica, viabilidade de negócio e usabilidade, e escolhe a mais arriscada com o teste mais barato.
---

# assumption-map

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "quais premissas tem neste PRD?", auditoria de riscos de um brief antes de construir.

**Não usar quando:** a demanda for discovery completo ou crítica adversarial de estratégia.

## Fontes

- O brief, PRD ou nota de conceito.

## Fluxo

1. Registre o estágio (conceito, discovery, pré-construção, pós-lançamento).
2. Extraia premissas nas quatro lentes; ao menos uma por lente.
3. Pontue cada uma: quanto sustenta o plano (1 a 5) e confiança (1 a 5). Prioridade = sustentação − confiança. Marque origem: [dado] ou [palpite].
4. Pegue a mais arriscada, não a mais fácil de testar, e proponha o menor teste com critério de abandono.
5. Lacuna do brief vira premissa marcada `(presumido, confirmar)`.

## Contrato de saída

- Tabela de premissas por lente com notas e origem.
- Premissa mais arriscada e menor teste.
- Critério de abandono como proposta.
- Lista do que foi presumido.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não trate curtida, lista de espera ou conversa como prova de compra.

## Exemplo

PRD de app de check-in: premissa "o organizador paga por evento" com sustentação 5, confiança 2, origem [palpite]. Teste: 5 conversas com pedido de pré-pagamento.

---

> Adaptado de [`assumption-mapper`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/assumption-mapper), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
