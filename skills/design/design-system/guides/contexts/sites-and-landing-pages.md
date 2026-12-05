# Sites e landing pages

Decisões próprias de narrativa, leitura, imagem e conversão. Tokens, contraste, foco, estados e voz estão nos guias da base. Este arquivo não os repete.

- Foundations: [02-foundations.md](../02-foundations.md)
- Escolha de componente: [03-component-selection.md](../03-component-selection.md)
- Composição: [04-composition-rules.md](../04-composition-rules.md)
- Acessibilidade: [05-accessibility.md](../05-accessibility.md)
- Estados: [10-states-and-empty-states.md](../10-states-and-empty-states.md)
- Voz: [11-ux-writing.md](../11-ux-writing.md)
- Movimento: [08-motion.md](../08-motion.md)
- Operação visual: [workflow Paper](../../../paper/references/workflow.md)

A marca pode ser a mesma do produto. A página não precisa da densidade do painel. A diferença fica na spec, com a razão. Não tratar a abertura como a única prova da direção: controles, seções e rodapé continuam da mesma base.

## Narrativa e leitura

Ordem típica, ajustável ao conteúdo real: para quem é, o que muda, prova, ação. Título, corpo e legenda têm papéis distintos quando a direção for editorial. Texto longo tem medida e ritmo; não esticar a linha na faixa larga.

O piloto, quando este contexto estiver em escopo, é uma página com narrativa e CTA, conteúdo fixo dentro da comparação. Não inventar a página.

## Imagem

Imagem tem propósito, direito de uso conhecido e texto alternativo coerente com o guia de acessibilidade. Não inventar fotografia, depoimento ou preço. Informações essenciais não ficam só na imagem.

## CTA e seções

Uma ação primária por região de decisão. O rótulo é verbo do glossário. Repetir o CTA não cria um componente novo: usa a hierarquia da base.

Seções se adaptam ao espaço: empilhar, limitar a largura, reordenar ou substituir um padrão quando a spec justificar. Texto corrido não usa a exceção de conteúdo bidimensional do reflow para rolar a página inteira nos dois eixos.

Bloco de marketing é composição de texto, superfície, botão e link. Não é uma família nova de primitivas.

## Se a direção nomear um sistema publicado

Consultar a documentação oficial do sistema e levar para a spec só o que a ficha de direção autorizou. Sem essa direção, ignorar a referência. Não trazer logo, shell, paleta nem tipo de outro sistema para "parecer sistema", e não completar cor nem gráfico com o que só existe em outro sistema.

## O que a página não ganha por existir na base

Campo, tabela, avatar e modal não entram na página final só porque participaram da comparação da direção ou porque estão no núcleo. Site sem coleta não ganha formulário. Depoimento, preço, FAQ, galeria, conteúdo rico e consentimento entram quando o projeto tem esse conteúdo e base para publicá-lo.

Se a página não tem região de dados, não exige estado vazio de lista. Ainda assim, mídia ausente, erro de conteúdo e CTA continuam especificados quando essas situações existem.
