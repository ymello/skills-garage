# Workflow Paper

Procedimento para criar ou revisar peças visuais no Paper. As práticas de processo vêm do antigo guia de workflow do design system. Os detalhes de capacidade abaixo vêm da documentação pública lida em 08/11/2026, sem teste de execução e sem acesso a uma conta.

Antes de operar, ler as instruções e os schemas da sessão. Se a sessão divergir deste resumo, a sessão vence para a operação e a divergência fica registrada. A spec do projeto continua vencendo para estética, escopo e regra de negócio.

Não há segunda cópia deste procedimento no guia 07 do design system. Aquele arquivo só encaminha para cá.

## Quando usar

Qualquer criação ou revisão visual autorizada: alternativa estética, componente ou tela. Não usar para discussão só conceitual, domínio, API ou verificação de interface já implementada.

## Preflight

1. Confirmar objetivo, arquivo, etapa autorizada e a direção ou spec aplicável. Sem autorização, não alterar o arquivo.
2. Confirmar que é o arquivo certo. Nome parecido é risco real. Se houver vários arquivos, identificar explicitamente e conferir o arquivo em cada retorno.
3. Ler contexto, tokens e fontes já existentes antes de desenhar. Se os tokens mudarem durante a sessão, reler antes de depender dos nomes.
4. Ver a seleção atual quando a sessão expuser isso.
5. Antes do primeiro uso tipográfico, confirmar família, pesos, disponibilidade e dependência conhecida. Não inventar licença.
6. Se a operação necessária não estiver nas instruções ou nos schemas, registrar a lacuna. Não reconstruir uma assinatura a partir de guias antigos.

## O que a documentação pública sustenta

Fontes lidas em 08/11/2026:

- [Tokens](https://paper.design/docs/tokens)
- [MCP](https://paper.design/docs/mcp)
- [Build log](https://paper.design/build-log)

Confirmado pelo texto dessas páginas, não por execução:

- Tokens são variáveis CSS. Alterar um token atualiza os usos vinculados no mesmo arquivo.
- Tipos enumerados na página Tokens: Color, Radius, Spacing, Container, Breakpoint, Font family, Font weight, Font size, Line height, Letter spacing.
- Dá para incluir e editar tokens pela aba Theme e pelo agente. Destacar um uso mantém o valor e rompe o vínculo.
- Copiar tokens para outro arquivo não mantém sincronização. Bibliotecas estavam descritas como trabalho em andamento.
- A página MCP descreve leitura e escrita de arquivos e pede atenção ao arquivo aberto. A instalação atual descrita usa CLI/stdio. Um setup HTTP anterior ainda é atendido em certas condições. Não fixar host, porta nem transporte neste guia.
- A mesma página recomenda layouts flexíveis e contêineres para a estrutura ser compreensível. Cita React e Tailwind como exemplo e diz que outras tecnologias podem ser escolhidas. Isso não torna framework ou Tailwind requisito do produto.
- A página Tokens diz que, se o projeto usa Tailwind, o sistema de tokens se relaciona a esse formato. Não converter essa frase em obrigação para todo projeto.
- O build log de outubro de 2026 registra rich text lançado. A seção de setembro de 2026 listava Components em "Coming soon". Roadmap antigo não prova ausência permanente nem entrega. Componente nativo vinculado, com propagação entre instâncias, não ficou comprovado.

## O que não prometer

- Nomes e assinaturas de operações de versões anteriores deste repositório. A lista válida é a da sessão.
- Classes de estilo compostas e modos nativos como escuro ou compacto. Na página Tokens de 08/11/2026 isso estava em Roadmap. O contrato de modos fica na spec. Não prometer seletor nativo.
- Alias de token e exportação completa do contrato semântico.
- Opacidade, sombra, largura de borda e movimento como tipos nativos. Não estavam na enumeração. Registrar na spec e aplicar como valor ou anotação. Não afirmar que a ferramenta jamais poderá representá-los.
- Focus trap, teclado, leitor de tela, reduced motion em execução, reflow funcional e teste de usabilidade. Representar o estado não prova o comportamento.
- Que duplicar um conjunto visual crie componente vinculado.

Revalidar páginas e schemas a cada sessão. A data acima não congela o produto.

## Fonte de verdade

- O arquivo Paper é a verdade do que foi desenhado.
- A spec é a verdade das decisões. A ficha de direção é a verdade da escolha estética ainda não consolidada em spec.
- Se o arquivo divergir da spec canônica já autorizada só por erro de execução (token errado, valor que não corresponde à decisão, overflow, slot desalinhado), corrigir o arquivo para a spec.
- Se a divergência mudar decisão material de marca ou direção (cor, tipo, densidade, geometria, significado), parar a alteração afetada e pedir a pessoa responsável. Não sobrescrever em silêncio nem escolher outra estética.
- Registrar arquivo e páginas canônicas. Não misturar arquivo legado no trabalho novo.

## Organização sugerida

Páginas com os nomes do projeto: foundations e tokens; componentes necessários; uma página por área ou jornada. Confirmar na sessão se criação, nome e ordem de páginas existem antes de depender disso.

## Tokens

Seguir o contrato da spec: primitivos, semânticos e, só quando necessário, tokens de componente. Nomes de exemplo na spec não são API.

- Criar token cuja decisão esteja aprovada ou marcada como provisória.
- No desenho, referenciar a variável quando o token existir. Valor solto no lugar de token existente é desvio.
- Valor sem tipo nativo confirmado permanece na spec e entra como valor ou anotação, com a limitação escrita.
- Ordem prática, se a sessão não indicar outra: cores (neutros, marca, feedback) e depois as demais escalas, do menor para o maior.
- Não impor prefixo, paleta ou formato de outro produto. Se o código do projeto já tiver nomes, a spec pode alinhá-los. Isso é handoff futuro, não geração de código.
- Cópia entre arquivos não é biblioteca viva.

## Construção

Confirmar de novo arquivo, seleção e escopo. Este workflow não escolhe outra personalidade para contornar limite técnico.

Texto realista, no idioma do produto. Sem lorem ipsum e sem citar outras ferramentas de desenho nos exemplos.

- Alterações pequenas: um grupo visual por vez, como cabeçalho, linha, grupo de botões ou casca de bloco.
- Reutilizar nó existente quando a sessão oferecer duplicação, atualização de estilo ou de texto. Reconstruir só quando o reuso não servir.
- Reestruturar em vez de apagar e reescrever, quando essa operação existir.
- Orçamento de largura: a soma das colunas e dos espaçamentos cabe na largura útil. Preferir colunas flexíveis quando a quantidade varia. Overflow é falha frequente de revisão.
- Espaço de ajuda e erro: variantes do mesmo componente reservam a mesma altura, ou o texto cabe na mesma quantidade de linhas em todas. O erro não pode existir só no estado que empurra o layout.
- Linhas repetidas: slots de largura fixa para ícone, indicador e ação, mesmo vazios. Depois de três linhas, revisar o alinhamento vertical.
- Altura da prancheta: usar o ajuste de conteúdo que a sessão oferecer. Não inventar altura nem depender de um parâmetro não confirmado no schema.

### Ordem do núcleo

Quando o trabalho for construir a base, e só na medida do escopo:

1. Estilos de texto, ícones, superfície e divisor.
2. Botão, botão de ícone e link.
3. Campo com rótulo, ajuda e erro.
4. Outros componentes apenas se a tarefa atual pedir, com os estados pertinentes.

Um site sem formulário não recebe campo na página final só porque o campo existe na comparação da direção. Estados desenhados lado a lado não são componente vinculado.

## Revisão

Depois de cada grupo relevante, obter uma captura e registrar um veredito curto: espaçamento, tipografia, contraste observado, alinhamento, corte ou overflow, repetição. Corrigir com edição pontual. Não capturar em loop e não refazer o grupo inteiro por um desvio local.

A captura observa composição, clipping e estados desenhados. Não comprova navegação por teclado, foco real, leitura assistiva, animação executada nem envio de formulário. Esses itens ficam especificados e pendentes de teste em ambiente funcional.

Contraste de referência para a revisão visual: 4,5:1 para texto comum e 3:1 para texto grande e limites visuais de controle pertinentes. A conta não é certificação. Critérios aplicáveis continuam na spec e no guia de acessibilidade.

## Encerramento

Usar o procedimento de conclusão exposto na sessão, se existir. Não chamar um nome histórico só porque um guia antigo o usava. Atualizar a spec com o que foi representado, o que ficou só especificado, as pendências e a data. Não mostrar identificadores internos de nó.

## Fora desta skill

Levar o desenho para código exige outro pedido. Nesse pedido separado, comparar revisão canônica, tokens e comportamento, e classificar cada achado como confirmado ou a verificar. Não tirar medida de captura de tela.

Se o Paper não estiver disponível, preparar ou ajustar a spec e registrar o bloqueio operacional. Não simular o arquivo.
