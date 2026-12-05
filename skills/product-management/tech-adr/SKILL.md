---
name: tech-adr
description: Registra uma decisão de arquitetura em ADR: contexto, opções reais consideradas, decisão, consequências positivas e negativas, riscos e gatilho de revisão.
---

# tech-adr

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de ADR, "documenta por que escolhemos X", registro de decisão técnica.

**Não usar quando:** a decisão ainda não foi tomada e o pedido é comparar opções (faça análise primeiro) ou for só escolha de ferramenta trivial.

## Fontes

- `docs/adr/` ou local de ADRs do projeto: `{{a confirmar}}`.
- Discussão, issue ou RFC que originou a decisão.

## Fluxo

1. Colete título, contexto, opções (mínimo 2), decisão, motivo, status, autor, data e decisores.
2. Escreva o contexto: o problema nas duas primeiras frases, restrições e pressões.
3. Para cada opção: descrição, prós, contras e por que perdeu, citando a restrição específica.
4. Declare a decisão em linguagem simples, legível sozinha.
5. Liste consequências negativas reais (dívida, carga operacional, o que precisa continuar verdadeiro).
6. Defina gatilho de revisão mensurável, com dono.
7. Pontue com a rubrica do original (0 a 40); 32 ou mais está pronto.

## Contrato de saída

- ADR em Markdown com numeração `ADR-{{a confirmar}}`.
- Status: Proposto até confirmação da pessoa responsável.
- Nota da rubrica.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Só uma opção: pergunte quais foram descartadas antes de escrever.
- Não mude status para Aceito sem confirmação humana.

## Exemplo

ADR: usar Supabase como banco principal. Opção descartada: Postgres gerenciado próprio, perdeu por falta de tempo de operação do time. Revisão se passar de {{a confirmar}} usuários ativos.

---

> Adaptado de [`architecture-decision-record`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/architecture-decision-record), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
