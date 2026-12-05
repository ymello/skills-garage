# Padrão editorial de brandkit HTML

Estas medidas descrevem uma implementação de referência de brandkit HTML editorial; são pontos de partida, não normas universais de toda marca.

## Composição e hierarquia

| Elemento | Referência desktop | Até 800 px |
|---|---|---|
| Container | máximo 1160 px; largura disponível menos 80 px | largura menos 40 px |
| Cabeçalho | flex, logo de 160 px, retorno discreto, padding 28 px | preserve espaço sem comprimir logo |
| Abertura | grid 1.3fr / 1fr, gap 60 px, padding 70/50 px | uma coluna, gap 28 px, padding 44/34 px |
| Corpo | navegação de 165 px + conteúdo, gap 50 px | uma coluna |
| Navegação | sticky, topo 30 px, links de 12 px, gap 18 px | estática, horizontal, quebra de linha, gap 16 px |
| Seções | padding vertical 48 px; divisor de 1 px | 38 px |
| Logos | três colunas, gap 24 px | uma coluna |
| Pares claro/escuro | duas colunas, gap 16 px | uma coluna |
| Paleta | cinco colunas, amostras de 92 px | duas colunas |
| Galeria e downloads | duas colunas | uma coluna |

Ajuste grades ao número real de itens. Use `min-width:0` nos filhos de grid/flex e quebra de códigos/nomes longos para não gerar overflow.

Títulos serifados de peso 400 e tracking aproximado de -0.035em, quando compatíveis com a identidade. H1 `clamp(46px,6vw,76px)`, H2 `clamp(34px,4vw,48px)`, line-height 1.08. Sobretítulos de 10 px, caixa alta, tracking 0.18em. Texto de apoio 14–16 px com line-height 1.7. Navegação e legendas discretas, sem sacrificar contraste e leitura.

A personalidade vem da tipografia, proporção e espaço: superfícies planas, divisores finos, títulos expressivos e botões com borda. Evite introduzir sombras pesadas, gradientes, cartões arredondados ou animações que não pertençam à marca. Para marcas com outra direção visual, mantenha a organização funcional e adapte a apresentação.

## Componentes reutilizáveis

- **Palco de logo:** fundo apropriado ao arquivo; imagem em `contain`, altura automática, sem deformação; título, estado e links de formatos logo abaixo. Nomeie pelo uso: “para fundo claro”, evitando confusão entre cor da arte e do fundo.
- **Par de assinatura:** duas amostras da mesma composição em fundos claro/escuro, mais downloads e dependência de fonte. Quantidade de versões acompanha os ativos disponíveis.
- **Swatch:** cor decorativa + nome + código visível em botão + uso. Não expresse o significado só pela cor. Feedback visível e anunciado; fallback permite selecionar o HEX.
- **Espécime:** sobretítulo, título em duas linhas e parágrafo; informe se é fonte oficial, de apoio ou apenas sugestão.
- **Aplicação:** `figure`, imagem inteira, título/legenda e download. Identifique mockup, estudo ou imagem gerada. Estudos recolhidos não recebem a mesma autoridade da composição adotada.
- **Download:** nome, formato, conteúdo e link real; guia e tokens têm acesso direto além do ZIP. Não exiba links provisórios para arquivos inexistentes.

## Modelo de tokens

Exemplo de estrutura; os valores pertencem à marca em questão:

```json
{
  "brand": "Nome da marca",
  "version": "1.0",
  "colors": [
    {"name": "Cor principal", "token": "primary", "hex": "#112233", "usage": "Assinatura e contraste"}
  ],
  "typography": {
    "display": "Família disponível, serif",
    "body": "Família disponível, sans-serif",
    "note": "Estado e dependências das famílias"
  }
}
```

Derive variáveis com namespace, por exemplo `--marca-primary`. Mantenha os HEX canônicos mesmo quando for necessário escolher outra combinação para contraste de texto. Não altere a paleta silenciosamente para corrigir um componente.

## Pacotes distintos

O ZIP de **uso da marca** contém ativos selecionados, tokens e guias, como no padrão de referência. Para enviar a **página HTML navegável**, inclua também HTML, estilos/scripts e todos os caminhos relativos necessários em um pacote de página, ou explique que o ZIP de uso não contém o site. Não prometa funcionamento offline se depender de fontes ou imagens remotas.

## Aceite observável

Um terceiro consegue encontrar a principal, escolher a versão correta para o fundo, copiar uma cor, entender a tipografia e baixar arquivos sem confundir estudos com regras. Downloads existem, tokens concordam e o HTML continua legível no celular. Testes locais não comprovam disponibilidade pública.
