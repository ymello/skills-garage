# Design system — {nome do projeto}

> Decisões reutilizáveis deste projeto. Preenchida no modo Bootstrap da skill `design-system` e lida no modo Apply.
> `TBD` é pergunta aberta: não inventar valor.
> Nomes de token abaixo são exemplos, não convenção obrigatória nem API da ferramenta.
> Um arquivo principal basta. Separar anexo só quando o volume justificar.

## 1. Contexto

- **Produto:** {o que é, em uma linha}
- **Plataformas:** {web | web móvel | iOS | Android | outra}
- **Público:** {quem usa}
- **Contextos em escopo:** {app/painel | site/landing | ambos | outro}
- **Idioma:** {pt-BR ou outro}
- **Restrições de marca:** {logo, fontes, cores obrigatórias, ou "nenhuma"}
- **Fontes canônicas:** {specs de marca do projeto (por exemplo `brand/design/`) se existirem, ficha de direção, este arquivo, arquivo visual}

Uma base comum não obriga o projeto a construir site e painel ao mesmo tempo. Se os dois estiverem em escopo, compartilham foundations e podem diferir em densidade, navegação e composição, com a razão escrita na seção 10.

## 2. Direção escolhida

- **Estado:** {aprovada | pendente | não se aplica, marca já definida}
- **Nome descritivo:** {não é taxonomia universal}
- **Famílias e eixos:** {combinação usada}
- **Ficha:** {referência da ficha de direção}
- **Quem aprovou e quando:** TBD
- **Invariantes:** {o que não muda entre contextos}
- **O que não copiar:** {referências e marcas de terceiros}
- **Referência opcional, se a ficha nomear:** {nenhuma | Carbon | Tangram | outra}. Consultar a documentação oficial. Não preencher esta linha para destravar cor.
- **Fora da direção:** {explorações encerradas; não reabrir sem motivo}

Se a direção ainda estiver aberta, parar e usar a skill de direção estética. Não preencher cor e tipo finais nesta seção para destravar o desenho.

## 3. Tokens

Três níveis. Um token de componente aponta para o semântico quando possível. Não criar uma camada completa de aliases sem necessidade.

| Nível | Conteúdo | Exemplos apenas ilustrativos |
| --- | --- | --- |
| Primitivo | Valores disponíveis: paleta, espaço, tamanho, peso, raio, borda, sombra, opacidade, duração, curva | `color.blue.600`; `space.4`; `radius.small` |
| Semântico | Papel: texto, superfície, ação, feedback, foco, borda de controle, divisor, hierarquia tipográfica | `text.primary`; `surface.default`; `action.primary.background` |
| Componente | Decisão que precisa variar sem alterar o papel semântico inteiro | `button.primary.background`; `field.border.error` |

### Ficha de cada token

| Nome | Nível | Tipo / unidade | Papel | Valor ou referência | Fonte / justificativa | Modos / contextos | Restrições | Situação |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TBD | {primitivo \| semântico \| componente} | TBD | TBD | TBD | TBD | TBD | TBD | {proposta \| aprovada \| representada \| só especificada} |

Situação `representada` significa desenhada ou criada como token na ferramenta. Não significa teste funcional.

### Cor

Papéis, não só amostras. Divisor e borda de controle são papéis separados. Borda de controle visa contraste de pelo menos 3:1 sobre a superfície. Texto comum visa 4,5:1. Texto grande e elementos visuais de controle pertinentes visam 3:1. Calcular o par; não estimar no olho. A tabela não certifica conformidade.

| Papel | Token | Valor ou referência | Uso | Contraste do par |
| --- | --- | --- | --- | --- |
| Ação primária | TBD | TBD | Preenchimento de ação, não hierarquia por cor | TBD |
| Sobre a ação | TBD | TBD | Texto ou ícone sobre a ação | TBD |
| Texto | TBD | TBD | Texto principal | TBD |
| Texto secundário | TBD | TBD | Texto de apoio, ainda legível | TBD |
| Superfície | TBD | TBD | Fundo de página ou bloco | TBD |
| Superfície sutil | TBD | TBD | Faixas e linhas alternadas, se existirem | TBD |
| Divisor | TBD | TBD | Separação decorativa, não limite de controle | TBD |
| Borda de controle | TBD | TBD | Contorno de campo e controle | TBD |
| Sucesso / erro / alerta / informação | TBD | TBD | Feedback, cada um no próprio significado | TBD |
| Foco | TBD | TBD | Indicador de foco desenhado | TBD |

Pares aprovados: {lista texto/fundo com razão}. Cor de marca que não atinge contraste como texto fica marcada "só preenchimento", com o par sobre ela definido.

Se a ferramenta da sessão não tiver o tipo de token, o valor permanece nesta spec. Na leitura pública de 08/11/2026, os tipos enumerados eram cor, raio, espaçamento, container, breakpoint, família, peso, tamanho, entrelinha e tracking. Opacidade, sombra, borda e movimento não estavam nessa lista.

### Tipografia

Estilos compostos: família, fallback, tamanho, peso, entrelinha e tracking. Não soltar tamanho ou peso para imitar outro papel.

- **Famílias e fallback:** TBD
- **Disponibilidade e licença conhecidas:** {não inventar}
- **Pesos usados:** TBD

| Estilo | Tamanho | Entrelinha | Peso | Tracking | Uso |
| --- | --- | --- | --- | --- | --- |
| display | TBD | TBD | TBD | TBD | Abertura, se houver |
| título | TBD | TBD | TBD | TBD | Seções |
| corpo | TBD | TBD | TBD | TBD | Texto padrão |
| corpo compacto | TBD | TBD | TBD | TBD | Densidade, se adotada |
| legenda | TBD | TBD | TBD | TBD | Apoio |
| rótulo | TBD | TBD | TBD | TBD | Controles |

### Espaço, forma, layout, ícone e movimento

- **Espaço:** {escala nomeada; tipos stack, inline, inset, squish se forem usados}
- **Raio e borda:** {escala, ou "só na spec"}
- **Elevação e opacidade:** {valores e a limitação da ferramenta}
- **Grid:** colunas, margem, gutter e largura máxima por faixa disponível. Não travar um único valor em todas as faixas.

| Faixa | Largura | Colunas | Margem | Gutter | Conteúdo máximo |
| --- | --- | --- | --- | --- | --- |
| estreita | TBD | TBD | TBD | TBD | TBD |
| média | TBD | TBD | TBD | TBD | TBD |
| ampla | TBD | TBD | TBD | TBD | TBD |

- **Ícones:** {conjunto existente, tamanhos, traço ou preenchimento}
- **Imagem:** {fotografia, ilustração ou nenhuma; direitos; alt decorativo ou informativo}
- **Movimento:** {finalidade, duração, curva, o que muda com redução de movimento}. Sem tipo nativo confirmado, fica especificado e não "animado na ferramenta".

## 4. Modos, estados e responsividade

Registrar só a matriz adotada. Não exigir o produto cartesiano. Modo não é estado e não é responsividade.

| Distinção | Adotado neste projeto | Não aplicável |
| --- | --- | --- |
| Modo | {claro, escuro, confortável, compacto, ou "um só"} | {o que não será construído} |
| Estado | {hover, focus, pressed, selected, disabled, loading, error, success, conforme o componente} | {estados sem uso} |
| Responsividade | {quebra, largura máxima, reordenação, substituição de padrão} | {faixas fora de escopo} |

Modo escuro ou densidade compacta só entra se houver necessidade. Preservar os papéis semânticos. Na leitura de 08/11/2026, modos nativos estavam no roadmap da ferramenta; o contrato aqui não promete seletor nativo. Representar o modo alternativo como valores e, se útil, como prancheta separada.

## 5. Componentes

Detalhe visual no arquivo canônico. Esta spec guarda a regra. Construir o núcleo necessário e o que a tarefa atual pedir. Não antecipar o catálogo inteiro.

Núcleo comum, quando o sistema precisar de interface: estilos de texto, ícones, botão, botão de ícone, link, campo com rótulo/ajuda/erro, superfície e divisor.

Por necessidade, não por herança de outro sistema:

- App ou painel: controles de seleção do fluxo, feedback, carregamento, vazio e erro. Tabela, busca, navegação, abas, paginação, overlays, avatar, upload, gráfico e calendário só se a tarefa pedir.
- Site ou landing: cabeçalho, abertura, seção, CTA e rodapé da página escolhida. Formulário, depoimento, preço, FAQ, galeria, conteúdo rico e consentimento só com conteúdo real e base para usá-los.

Bloco de marketing é composição da base, não dezena de primitivas novas. Campo e botão podem existir na comparação da direção sem aparecer na página final.

### Inventário

| Componente | Por que existe | Variantes e motivo | Não usar quando |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

### Contrato

Repetir por componente necessário.

- **Propósito e quando não usar:** TBD
- **Anatomia:** TBD
- **Variantes com motivo:** TBD
- **Tamanhos necessários:** TBD
- **Estados pertinentes:** TBD
- **Conteúdo e rótulos:** TBD
- **Comportamento, teclado e foco esperados:** {especificado; não afirmar que a ferramenta executa}
- **Tokens e dependências:** TBD
- **Adaptação ao espaço:** TBD
- **Nome acessível e semântica:** TBD
- **Composição:** TBD
- **Restrições:** TBD
- **Grau de validação:** {especificado | representado | revisão visual | teste funcional pendente}

Componentes de uso restrito ou interno: {lista, ou "nenhum"}.

Escolhas de plataforma ficam neste contrato. Não universalizar padrão de outro produto, como select sempre em folha inferior ou paginação móvel sempre infinita.

## 6. Voz

- **Tom:** {relacionado à direção aprovada}
- **Glossário:**

| Dizer | Não dizer | Termo técnico |
| --- | --- | --- |
| TBD | TBD | TBD |

Site e produto podem diferir na densidade da frase. O glossário é um só.

## 7. Validação e pendências

| Item | Situação | Evidência | Limite |
| --- | --- | --- | --- |
| Direção | TBD | TBD | TBD |
| Foundations | TBD | TBD | TBD |
| Núcleo | TBD | TBD | TBD |
| Piloto de app/painel | {existente \| fora de escopo} | TBD | TBD |
| Piloto de site/landing | {existente \| fora de escopo} | TBD | TBD |
| Contraste dos pares | TBD | TBD | Não é certificação |
| Foco, teclado, leitor de tela, movimento executado | pendente de ambiente funcional | TBD | Captura de tela não prova |

Diferenças entre esta spec e o arquivo visual: {resolvidas, ou explícitas com quem decide}.

Pendências:

- {item em aberto}

## 8. Arquivo visual

- **Arquivo canônico:** {nome}
- **Páginas:** {foundations, componentes, telas}
- **Última sincronização com esta spec:** {data}
- **O que a sessão não representou como recurso nativo:** {modos, sombra, movimento, componente vinculado, ou outro}

## 9. Paridade futura com código

Quando existir implementação e houver pedido de auditoria, comparar revisão canônica, tokens, cobertura e comportamento. Classificar confirmado ou a verificar. Correção, migração, publicação e geração de código exigem outro pedido.

## 10. Regras deste projeto

{Exceções e regras locais: o que, por quê, a que contexto se aplicam. Exceção fica aqui, não numa camada genérica nova.}
