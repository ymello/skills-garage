---
name: email-triage
description: Organiza uma caixa de entrada com quatro verbos (arquivar, responder agora, virar tarefa, aguardar), regra dos dois minutos e duas janelas diárias de triagem.
---

# email-triage

> Origem: adaptado de [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills), de Mohit Aggarwal (licença MIT).

## Quando usar

Pedido de "inbox zero", "meu email está fora de controle", processar backlog de emails.

**Não usar quando:** for redigir resposta específica (rascunho separado) ou extrair tarefas de uma thread (email-to-tasks).

## Fontes

- Caixa indicada pela pessoa (pessoal ou trabalho): `{{a confirmar}}`, lida só em modo leitura.

## Fluxo

1. Levante o estado: volume, mais antigo não lido, perfil (newsletter x email real), tentativas anteriores e por que falharam.
2. Defina as regras: arquivar é o padrão; responder agora se leva menos de 2 minutos; tarefa para o que exige trabalho, com link do email; aguardar com rótulo `@aguardando` e revisão semanal.
3. Processe o backlog do mais antigo para o mais novo, em lotes, com contagem por verbo. Acima de 30 dias, ofereça a falência do backlog.
4. Limite a estrutura a no máximo 4 rótulos.
5. Proponha duas janelas diárias de 15 a 20 minutos e email fechado entre elas.

## Contrato de saída

- Passagem do backlog com contagem por verbo.
- Cartão de regras.
- Cadência.
- Lista proposta de ações na caixa (arquivar, rotular) para aprovação.
- Lista de `{{a confirmar}}` pendentes.

## Falhas e paradas

- **Nada é publicado, enviado, agendado ou alterado em plataforma sem aprovação explícita da pessoa responsável.** A skill entrega rascunho ou análise.
- **Escrita em ferramenta de gestão (criar ou editar issue, projeto, ciclo, comentário) só depois de mostrar a mudança exata e a pessoa responsável confirmar.**
- Faltou número, nome, data ou fato real: escreva `{{a confirmar}}` e siga com o que dá para avaliar. Não invente.
- Não arquive, apague, rotule nem responda email sem aprovação explícita da pessoa responsável para o lote.
- Respostas de "responder agora" saem como rascunho.

## Exemplo

2.400 emails, a maioria newsletters. Proposta: arquivar ~2.100, 9 respostas curtas em rascunho, 17 tarefas, 4 em @aguardando.

---

> Adaptado de [`email-triage-system`](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/email-triage-system), de Mohit Aggarwal, licença MIT. Tradução e adaptação para pt-BR; as referências a `professional-brain` e `action-runner` foram removidas.
