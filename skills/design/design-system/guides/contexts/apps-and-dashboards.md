# Apps e painéis

Decisões próprias de tarefa recorrente, dados e operação. Tokens, contraste, foco, estados e voz estão nos guias da base. Este arquivo não os repete e não cria um segundo sistema.

- Foundations: [02-foundations.md](../02-foundations.md)
- Escolha de componente: [03-component-selection.md](../03-component-selection.md)
- Composição: [04-composition-rules.md](../04-composition-rules.md)
- Acessibilidade: [05-accessibility.md](../05-accessibility.md)
- Estados: [10-states-and-empty-states.md](../10-states-and-empty-states.md)
- Voz: [11-ux-writing.md](../11-ux-writing.md)
- Movimento: [08-motion.md](../08-motion.md)
- Operação visual: [workflow Paper](../../../paper/references/workflow.md)

A marca pode ser a mesma do site. Densidade, navegação e escala podem diferir, com a razão escrita na spec. Não herdar paleta, select em folha inferior nem paginação infinita de outro produto.

## Tarefa primeiro

A ação principal e o objeto da tarefa permanecem localizáveis. Narrativa de campanha não lidera a tela operacional. O piloto, quando este contexto estiver em escopo, é uma tela com tarefa e dados realistas, não uma abertura promocional.

## Densidade

Confortável ou compacta é modo escolhido na spec, não encolhimento livre de tipo e de alvo. Números que se comparam alinham. Rótulos continuam legíveis. O guia de acessibilidade separa recomendação de critério; densidade não afrouxa esse critério.

## Dados

Escolher tabela ou lista pela tarefa: comparar muitos atributos, ou percorrer um item. Documentar anatomia, densidade, seleção, expansão, ações de linha e quando não usar tabela. Tabela não substitui planilha.

Seleção em lote precisa de estado selecionado visível e de uma forma de ver quantos itens estão selecionados, além da cor. Paginação, "carregar mais" e rolagem contínua são opções da spec, não uma regra móvel universal.

Volume grande pede filtro quando a tarefa é encontrar, estado sem resultados, carregamento, erro com tentativa de novo e, se for o caso, dado parcial. Não desenhar só o estado cheio.

## Formulários, permissão e erro

Uma tarefa longa pode ser dividida. Preservar o que a pessoa já preencheu quando houver erro. Reservar espaço de ajuda e erro. A mensagem diz o que aconteceu e o que tentar.

Permissão: ocultar, desabilitar ou explicar, conforme a spec, com caminho de recuperação quando a pessoa não pode agir. Não inventar um overlay para cada seleção. Se o padrão de select do projeto for ele mesmo uma camada, não empilhá-lo sobre outro overlay.

## Se a direção nomear um sistema publicado

Consultar a documentação oficial do sistema e levar para a spec só o que a ficha de direção autorizou. Sem essa direção, ignorar a referência. Não trazer logo, shell, paleta nem tipo de outro sistema para "parecer sistema", e não completar cor nem gráfico com o que só existe em outro sistema.

## O que não antecipar

Busca, abas, paginação, avatar, upload, gráfico, calendário e overlays entram quando o fluxo escolhido precisar. Não copiar o catálogo inteiro para a tela parecer completa.
