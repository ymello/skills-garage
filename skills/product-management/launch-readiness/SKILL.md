---
name: launch-readiness
description: Avalia se um produto, feature ou oferta está pronto para lançar e devolve Go, Go condicional ou No-Go, com bloqueios, riscos, dono e prazo.
---

# launch-readiness

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "estamos prontos para lançar?", revisão pré-lançamento ou go/no-go.

**Não usar quando:** for desenho da estratégia de lançamento (use launch) ou revisão de página (conversion-review).

## Fontes

- Brief de lançamento e checklist preenchido.
- Ferramenta de gestão do time (Linear, Jira ou similar), só leitura, se houver: `{{a confirmar}}`.

## Fluxo

1. Leia o brief e defina o nível do lançamento (1, 2 ou 3).
2. Percorra o checklist por área: produto e técnica (rollback testado), marketing e comunicação, suporte, vendas e preço, dados (eventos verificados em homologação, linha de base).
3. Marque cada item incompleto como bloqueio (resolver antes) ou risco (monitorar).
4. Exija evidência para cada área marcada como pronta.
5. Emita a recomendação com justificativa. Se condicional, diga exatamente a condição e o prazo.
6. Valide: todo bloqueio tem um dono nomeado e prazo; rollback testado; existe decisor e horário de corte; existe checagem pós-lançamento (T+2h, T+24h).

## Contrato de saída

- Status geral, data, nível.
- Bloqueios com dono e prazo.
- Riscos com mitigação.
- Áreas prontas com a evidência.
- Recomendação em 3 a 5 frases.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Dono genérico ("o time"): não aceite; peça nome.
- Preço, data ou métrica sem fonte: `{{a confirmar}}` e no máximo Go condicional.

## Exemplo

Lançamento nível 2. Eventos de compra não verificados em homologação: bloqueio, dono {{a confirmar}}, prazo D-2. Recomendação: Go condicional.

---

> Adaptado de [`launch-readiness`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/launch-readiness), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
