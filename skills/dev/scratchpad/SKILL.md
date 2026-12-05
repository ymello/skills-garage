---
name: scratchpad
description: "Mantém o scratchpad vivo do repositório (`SCRATCHPAD.md`): um bloco de recados curtos com aprendizados, decisões e armadilhas, lida antes de trabalhar e atualizada quando algo se confirma. Use no começo de trabalho substantivo, ou quando surgir um recado reutilizável. Não use como diário de sessão, lista de tarefas, especificação ou lugar de segredo."
---

# Scratchpad

Toda oficina que se preza tem um bloco na bancada com recados que o time realmente usa: o que já se aprendeu, o que está decidido e o buraco em que alguém já caiu. Esta skill cuida desse scratchpad no repositório.

O arquivo padrão é `SCRATCHPAD.md` na raiz. Se o repositório já tiver um scratchpad em outro caminho e a pessoa confirmar, use esse. Não crie um segundo scratchpad.

## Quando usar

- Início de um trabalho que mexe no repositório de verdade (explorar, planejar, implementar, revisar).
- Acabou de se confirmar um aprendizado, uma decisão operacional ou uma armadilha que vai se repetir.
- O scratchpad está velho, duplicado ou contradiz o que o repositório faz hoje.

## Quando não usar

- Anotar o que aconteceu na sessão, status de tarefa ou "ontem fizemos X".
- Registrar requisito de produto, ADR formal ou decisão que já tem um lugar canônico. Aponte para esse lugar; não copie o conteúdo para a parede.
- Guardar senha, token, dado pessoal ou detalhe de ambiente local.

## Antes de trabalhar

1. Leia `SCRATCHPAD.md` se ele existir, antes de explorar fundo, implementar ou revisar.
2. Leve a sério o que estiver em vigor. Se um recado colidir com o pedido atual, avise a pessoa; não ignore em silêncio.
3. Se o arquivo não existir, siga o trabalho. Só crie o scratchpad quando a pessoa pedir, ou quando o primeiro recado reutilizável estiver confirmado.

## O que entra na parede

Um recado só entra quando há evidência no repositório ou na conversa atual, e quando outra pessoa (ou você, numa sessão futura) se beneficiaria de lê-lo sem ver o histórico.

Três tipos, e só esses:

- **Aprendizado.** Uma descoberta que muda o jeito de trabalhar (o teste que de verdade pega o erro, o comando que não falha, o lugar certo de um arquivo).
- **Decisão.** Um combinado operacional que já vale, com o porquê em uma linha. Se a decisão for de produto ou de arquitetura, o scratchpad só aponta para o documento canônico.
- **Armadilha.** Um jeito plausível de errar que já aconteceu, ou que o repositório convida a repetir, e o desvio concreto.

## Forma de cada recado

```markdown
### Tipo: título que se lê em um relance
- Desde: YYYY-MM-DD
- Vale enquanto: condição visível (stack, regra, fase do produto)
- Recado: o que fazer, ou o que não fazer, em uma ou duas frases.
- Por quê: a evidência curta que justifica o recado.
```

A data é a da verificação ou da última revisão material. Escreva o recado para quem não viu a sessão original.

## Como manter vivo

- Prefira poucos recados lidos a muitos recados esquecidos. Se a leitura passar de dois minutos, aposente o que já foi absorvido pelo hábito, o que expirou ou o que o código já impede.
- Quando um recado morrer, mova-o para `## Arquivo` com a data de saída e uma linha de porquê. Não apague a história recente sem necessidade.
- Atualize no mesmo passo do trabalho que gerou a evidência. Não acumule para "organizar depois".
- Não reescreva o scratchpad inteiro quando a tarefa não trouxe nada novo.
- Se dois recados disserem a mesma coisa, fique com o mais claro.
- Nunca use o scratchpad para completar um vazio com palpite.

## Se precisar criar o arquivo

Use o modelo em [templates/scratchpad.md](templates/scratchpad.md). Comece com a regra de cuidado e só os recados já confirmados. Não invente recado para o scratchpad não parecer vazio.

## O que entregar

Quando a skill rodar, diga se leu o scratchpad, quais recados entraram, saíram ou mudaram, e o caminho do arquivo. Se nada mudou, diga isso numa linha e siga o trabalho.
