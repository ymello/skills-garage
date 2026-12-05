---
name: schema-markup
description: Gera JSON-LD de Schema.org para uma página, com campos obrigatórios e recomendados para o resultado enriquecido e os passos de validação.
---

# schema-markup

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de schema, JSON-LD, dados estruturados ou rich snippet para página.

**Não usar quando:** for SEO de conteúdo em geral ou para marcar conteúdo que não aparece na página.

## Fontes

- A página (URL ou HTML) e o tipo de resultado desejado.
- Documentação oficial de dados estruturados do Google e Schema.org, consultada no dia.

## Fluxo

1. Identifique o tipo correto (Product, Event, Course, FAQPage, Article, Organization) e o aninhamento.
2. Use apenas valores visíveis na página. Valor ausente vira `{{a confirmar}}`.
3. Separe campos obrigatórios de recomendados conforme a documentação atual.
4. Monte o bloco `<script type="application/ld+json">`.
5. Liste a validação: Rich Results Test e validador do Schema.org.

## Contrato de saída

- Tipo e aninhamento.
- JSON-LD pronto para colar.
- Obrigatório x recomendado.
- Passos de validação e regras (conteúdo visível, sem avaliação inventada).
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não aplique AggregateRating sem avaliações reais e visíveis.
- Não altere o site nem faça deploy; entregue o bloco.

## Exemplo

Página de evento pago: Event com Offer (preço `{{a confirmar}}`), location e startDate visíveis na página.

---

> Adaptado de [`schema-markup`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/schema-markup), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
