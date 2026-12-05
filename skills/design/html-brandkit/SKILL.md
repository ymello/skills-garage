---
name: html-brandkit
description: Cria ou atualiza brandkits completos em HTML responsivo em padrão editorial, com logos, cores copiáveis, tipografia, mensagens, aplicações, tokens e downloads. Use para transformar uma identidade de marca em um guia HTML navegável e um pacote de uso.
---

# Brandkit HTML

Transforme os materiais da marca em uma central de consulta e aplicação: HTML estático, visual editorial, arquivos utilizáveis e rastreabilidade das decisões. Use o método desta skill como referência de organização; adapte cores, fontes e linguagem à marca do pedido. Instruções explícitas do usuário prevalecem sobre este método.

## Contexto e fontes

- Procure primeiro os arquivos e decisões já existentes no contexto acessível. Não peça novamente um logo antes dessa busca.
- Identifique marca, versão, identidade adotada, ativos disponíveis e público do kit. Pergunte somente quando uma lacuna impedir uma entrega fiel; avance no que estiver definido.
- Separe composição principal aprovada, variantes de aplicação, estudos e pendências. Um arquivo rotulado como aprovado em um pacote antigo não substitui uma decisão mais recente.
- Preserve os originais. Havendo divergência, registre a fonte que prevalece e o motivo; não silencie diferenças nem invente aprovação, família tipográfica, licença, tamanho mínimo ou especificação de impressão.

## Referências e ponto de partida

Leia [o padrão editorial](references/editorial-pattern.md) para construir a página. Use [o HTML inicial](assets/brand-kit-starter.html) como ponto de partida quando não houver código existente; ele é uma demonstração a adaptar, não uma marca pronta. Reutilize o código do projeto quando existir.


## Entrega da página

Produza uma página navegável com as seções sustentadas pelo material disponível:

1. Cabeçalho discreto com logo e retorno ao site, quando houver destino real.
2. Abertura com versão, título editorial, descrição curta e download do kit existente.
3. Navegação por âncoras, lateral no desktop e em linhas no mobile.
4. Marca: principal primeiro, variantes identificadas, regras de proporção/respiro e arquivos por aplicação.
5. Assinatura curta/tríade, quando existir: pares claro/escuro, estado de cada variante e dependências de fontes.
6. Cores: amostra, nome, HEX selecionável/copiável e papel na composição.
7. Tipografia: espécime de título, sobretítulo e corpo; famílias disponíveis e limites conhecidos.
8. Mensagens: tagline, assinatura e voz realmente definidas, sem criar promessas comerciais.
9. Aplicações: painéis e mockups legendados; estudos secundários em `details`, quando útil.
10. Downloads: arquivos individuais, guia de uso, tokens JSON/CSS e ZIP curado.

Adapte quantidade e ordem à marca; não fabrique tríades, variantes, mockups ou fontes para preencher o índice. Se faltar um ativo, indique a pendência ou omita o componente, sem links quebrados. Remova os exemplos do starter antes da entrega.

## Regras de implementação

- Prefira HTML/CSS estáticos e JS mínimo para copiar cores; não introduza framework, backend, login, analytics ou serviço externo sem necessidade do pedido.
- Centralize as cores em `tokens.json` e derive `tokens.css` e amostras da mesma definição. Preserve o valor exato da fonte adotada.
- Use os logos reais, com proporção preservada. Não reconstrua o lettering com texto/fonte aproximada. SVG em curvas e SVG com texto vivo têm dependências diferentes: descreva-as corretamente. PNG pode preservar a renderização quando a fonte não puder acompanhar o kit.
- Monte a página com semântica, foco visível, navegação por teclado, alt útil e texto legível. Copiar cor precisa comunicar sucesso ou falha via `role="status"`; mantenha o HEX selecionável quando clipboard não estiver disponível.
- Inclua dimensões/proporções das imagens e carregamento tardio das galerias. Não force cortes no logo.
- Use caminhos relativos para o pacote funcionar fora do repositório original. Não dependa de caminhos locais, conversas anteriores ou ferramentas exclusivas do ambiente de criação.
- Para consulta por link no padrão editorial, use `noindex` e deixe fora da navegação pública principal, salvo orientação diferente. `noindex` não controla acesso: não inclua informação privada em uma página pública.

## Arquivos e distribuição

Estrutura sugerida, adaptável ao projeto:

```text
brand-kit.html
assets/brand-kit/
  logos/                 # somente variantes existentes
  applications/          # materiais selecionados
  tokens.json
  tokens.css
  brand-guide.md
  brand-kit.zip
```

O guia explica versão, fontes, principal/variantes/estudos, cores, tipografia, regras e pendências. Inclua no ZIP somente arquivos selecionados para uso e seus guias; mantenha as pastas coerentes com os links internos. Um manifesto explícito de arquivos evita empacotar o repositório por acidente. Reconstrua o ZIP após alterar ativos. Não inclua o próprio ZIP, segredos, materiais privados, referências de terceiros sem direito de redistribuição ou histórico bruto.

## Verificação e conclusão

- Confira âncoras, referências locais, imagens e cada download; abra o ZIP e confira seus caminhos e conteúdo.
- Compare os valores exibidos no HTML, JSON e CSS e confirme nomes e dependências dos vetores.
- Quando houver navegador, confira desktop e mobile, incluindo 320/390/768/1440 px, ausência de overflow, legibilidade, teclado, copiar cor e abrir estudos. Corrija os problemas observados. Se não puder verificar visualmente, informe isso.
- Entregue HTML, arquivos e ZIP com links e descreva apenas limitações materiais. Distingua arquivo gerado, validação técnica, aprovação visual e publicação. Não publique nem substitua decisões de marca sem autorização correspondente.
