---
name: email-to-tasks
description: Extrai de um email ou thread todos os pedidos explícitos e implícitos, com citação, dono, verbo, prazo e critério de pronto, mais as dúvidas e uma resposta de confirmação em rascunho.
---

# email-to-tasks

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "o que estão me pedindo aqui?", "transforma essa thread em tarefas".

**Não usar quando:** for triagem da caixa inteira (email-triage).

## Fontes

- A thread na íntegra.
- Ferramenta de gestão do time (Linear, Jira ou similar), só leitura, se houver: `{{a confirmar}}`.

## Fluxo

1. Pergunte qual é o papel da pessoa na thread.
2. Procure quatro formas de pedido: pedido direto, pergunta que exige trabalho, responsabilidade implícita e compromisso que a própria pessoa assumiu ("eu vejo isso").
3. Cite a linha de origem de cada tarefa. Sem citação, não há tarefa.
4. Escreva cada tarefa como dono + verbo + prazo + critério de pronto. Prazo não dito vira proposta marcada.
5. Pedido vago vira pergunta, não palpite.
6. Separe: tarefas da pessoa, delegadas ou de outros, compromissos assumidos.
7. Redija a resposta de confirmação curta.

## Contrato de saída

- Tabelas de tarefas com citação e critério de pronto.
- Lista de pedidos vagos com a pergunta.
- Rascunho da resposta de confirmação (não enviado).
- Se pedido: issues propostas para a ferramenta de gestão, exatamente como seriam criadas, aguardando confirmação.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não envie a resposta nem crie issue sem confirmação explícita.

## Exemplo

"Consegue ver a proposta até quinta?" vira: a pessoa envia revisão da proposta a {{a confirmar}} até quinta 18h; pronto quando o PDF estiver na thread.

---

> Adaptado de [`email-to-tasks`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/email-to-tasks), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
