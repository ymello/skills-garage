---
name: aesthetic-direction
description: "Acionar quando for preciso definir o padrão visual de uma marca ou produto, comparar alternativas ou rever uma direção existente. Não acionar para uma tela isolada que já tenha sistema aprovado, para fechar tokens e componentes, nem para operar a ferramenta de desenho."
---

# Aesthetic direction

Escolhe como a marca organiza atenção e se reconhece. Não escolhe o catálogo final de tokens, a operação da ferramenta nem as regras de negócio.

O repertório em [eixos e famílias](references/axes-and-families.md) é combinável. Quatro famílias iniciais não são aparência padrão, taxonomia universal nem uma skill por estilo. Nenhum sistema de referência transfere identidade: ele mostra linguagem ou profundidade documental, não a marca do projeto.

Antes de produzir identidade ou layout, consultar as specs de marca do projeto (por exemplo `brand/design/`) quando estiverem no contexto acessível. Responder em português brasileiro.

## Quando acionar

- Definir o padrão visual de uma marca ou produto.
- Explorar alternativas quando o material existente não chega a uma direção.
- Rever uma direção cuja marca, público ou contexto mudou de forma material.

## Quando não acionar

- Uma tela nova dentro de um sistema já aprovado. Encaminhar ao modo Apply da skill [design-system](../design-system/SKILL.md).
- A direção já está decidida e o pedido é registrar ou aplicar regras. Não reabrir a exploração.
- Discussão só conceitual, sem comparação visual. Não criar arquivo de desenho.
- Auditoria, paridade com código ou geração de código.

## Entradas

Objetivo, público, contexto de uso, marca e decisões já válidas, ativos e fontes disponíveis, conteúdo realista e restrições. Consultar primeiro o que já existe. Perguntar só o que impede uma escolha fiel. Não inventar logo, licença, aprovação ou conteúdo.

Separar o que está fixo (assinatura, significado de cor, tom de voz já decidido) do que continua aberto (escala, densidade, composição, imagem).

## Passos

1. Ler specs, arquivos e decisões existentes. Registrar a lacuna real, não um questionário completo.
2. Se a direção já for suficiente, escrever o breve com as regras encontradas e as dúvidas restantes. Parar aqui se não houver escolha material em aberto.
3. Se houver escolha em aberto, selecionar referências rastreáveis nas três lentes do repertório: linguagem, tarefa e estrutura documental. Uma imagem de referência não é especificação funcional.
4. Descrever duas ou três direções por eixos, com nomes descritivos do projeto. Não usar o nome da família como se fosse a identidade.
5. Comparar as direções nas mesmas condições. Quando a comparação for visual, usar a skill [paper](../paper/SKILL.md) só na etapa autorizada. Sem ferramenta disponível, a comparação pode ficar descrita na ficha, com o bloqueio registrado. Não simular um arquivo desenhado.
6. Recomendar uma direção, com riscos e o que ficaria de fora. A pessoa responsável pela marca escolhe. Combinação entre alternativas só com decisão explícita.
7. Entregar a direção aprovada, ou a lista de questões pendentes. Não converter a escolha em tokens finais nesta skill.

## Comparação

Manter o mesmo texto, os mesmos dados e as mesmas imagens autorizadas. Manter a mesma tarefa e o mesmo espaço disponível. O conteúdo de cada comparação fica fixo.

Mostrar, em cada alternativa, só as peças que o escopo realmente tem:

- um controle de ação (botão);
- um campo com rótulo, ajuda e erro, quando houver formulário;
- um bloco de leitura;
- um bloco de dados, quando houver dados reais.

Não inventar tabela, lista de registros ou gráfico para completar a comparação.

A diferença precisa aparecer na hierarquia, no agrupamento e no ritmo. Trocar só a cor ou o raio não é outra direção.

Invariantes de marca e significados de cor permanecem. Densidade, navegação e espaço mudam conforme a tarefa. Site e produto podem compartilhar a base e ainda assim diferir, desde que a diferença tenha razão de uso.

Se o projeto tiver um só contexto, comparar dentro dele. Não inventar o outro contexto para completar a cena.

Uma direção é reprovada se funcionar só na abertura e falhar nos controles, ou se tornar a leitura operacional ilegível. Não escolher por um único sinal da moda. Aprovação humana não é resultado de teste de usabilidade.

## Entregáveis

Usar [a ficha](templates/direction-brief.md):

- breve de direção;
- ficha de cada alternativa;
- referências com fonte, natureza, data, o que transferir e o que não copiar;
- comparação;
- direção aprovada ou questões pendentes.

Os nomes das alternativas descrevem a proposta daquele projeto. Não viram classificação universal.

## Limites

- Não inventar aprovação, licença, ativo ou aparência atual de um caso histórico.
- Não copiar identidade, símbolo, fonte proprietária ou paleta de terceiros.
- Não tratar nenhum sistema publicado (Carbon, Tangram, Material etc.) nem qualquer família inicial como molde. Não são família nem aparência padrão.
- Não substituir uma estratégia de marca completa.
- Não escolher outra estética para contornar uma dificuldade da ferramenta.
- Não registrar valores finais de token sem a decisão humana.

## Saída

Com direção aprovada, a skill [design-system](../design-system/SKILL.md) consolida spec, tokens e contratos. A skill [paper](../paper/SKILL.md) só entra quando houver montagem ou revisão visual autorizada.
