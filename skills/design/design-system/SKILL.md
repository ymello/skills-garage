---
name: design-system
description: "Acionar para criar a base reutilizável de um design system, aplicar um sistema já aprovado ou auditar divergências entre spec, arquivo visual e produto. Mantém os modos Bootstrap, Apply e Audit. Não acionar para abrir uma direção estética ainda indefinida, para o procedimento operacional do Paper nem para gerar código."
---

# Design system

Transforma uma direção já decidida em regras, tokens e componentes reutilizáveis. Não inventa uma identidade nova a cada tela e não opera a ferramenta por conta própria.

A operação visual está na skill [paper](../paper/SKILL.md) e no [workflow](../paper/references/workflow.md). A escolha estética, quando ainda estiver aberta, está na skill [aesthetic-direction](../aesthetic-direction/SKILL.md). Este arquivo coordena os três modos abaixo.

Responder em português brasileiro. Os guias numerados 01 a 06 e 08 a 11 permanecem em inglês; os guias de contexto estão em português. Carregar só o guia do passo atual.

Antes de produzir identidade ou layout, consultar as specs de marca do projeto (por exemplo `brand/design/`) quando estiverem no contexto acessível.

## Regras permanentes

1. **Token e componente, não valor solto.** Cor, espaço, raio, tipo e o que mais tiver token vêm da spec do projeto. Se a ferramenta não tiver o tipo, o valor fica na spec e a limitação fica escrita. Não improvisar outro valor no meio do desenho.
2. **Não inventar.** Token, variante ou regra ausente vira pergunta aberta.
3. **Reutilizar antes de criar.** Usar o que já está no arquivo. Componente novo só quando nenhum serve, e entra na spec.
4. **Acessibilidade não é opcional.** Ver [guides/05-accessibility.md](guides/05-accessibility.md). Captura de tela não substitui teste funcional.
5. **Significado não é só cor.** Acompanhar ícone, rótulo ou texto.
6. **Catálogo sob demanda.** Núcleo e o que a tarefa pede. Não construir tudo por antecipação.
7. **Exceção fica na spec do projeto.** Não criar uma quarta camada genérica.


## Passo 0 — Modo

Procurar `design-system.md` na raiz do projeto (o modelo está em [templates/design-system-spec.md](templates/design-system-spec.md)). Quando houver arquivo visual, confirmar pela skill Paper se já existem tokens. Não simular essa leitura.

| Situação | Modo |
| --- | --- |
| Sem spec e sem tokens | **Bootstrap** |
| Spec pronta e arquivo ainda sem tokens ou componentes | **Bootstrap** a partir da spec, sem repetir a entrevista |
| Spec e arquivo coerentes | **Apply** |
| Spec e arquivo divergem | Erro óbvio de execução segue a spec canônica autorizada. Decisão material de marca para e pede o responsável. |
| Pedido de comparação ou lacunas, sem ordem de corrigir | **Audit** |
| Direção visual ainda aberta | Não é modo desta skill. Usar direção estética. |
| Discussão só conceitual | Não abrir a ferramenta de desenho. |

## Modo A — Bootstrap

Perguntas objetivas, poucas por vez. Não repetir o que os materiais já respondem.

1. **Entrevista** — [guides/01-bootstrap-interview.md](guides/01-bootstrap-interview.md). Saída: `design-system.md` preenchido a partir do modelo. Se faltar direção, a entrevista encaminha para a skill de direção estética antes de cor e tipo finais. Aprovar a spec antes de alterar o arquivo visual.
2. **Foundations** — [guides/02-foundations.md](guides/02-foundations.md). Primitivos, semânticos e tokens de componente só quando necessários.
3. **Representação** — skill Paper. Núcleo: estilos de texto, ícones, botão, botão de ícone, link, campo com rótulo/ajuda/erro, superfície e divisor, na medida do escopo.
4. **Componentes da tarefa** — [guides/03-component-selection.md](guides/03-component-selection.md), [guides/04-composition-rules.md](guides/04-composition-rules.md), estados em [guides/10-states-and-empty-states.md](guides/10-states-and-empty-states.md) e voz em [guides/11-ux-writing.md](guides/11-ux-writing.md). Contexto: [apps e painéis](guides/contexts/apps-and-dashboards.md) ou [sites e landing pages](guides/contexts/sites-and-landing-pages.md).
5. **Pilotos** — quando os dois contextos estiverem em escopo, uma tela operacional com tarefa e dados e uma página com narrativa e CTA. Um projeto de um contexto só não inventa o outro.
6. Encerrar pelo procedimento da skill Paper e resumir o que existe, o que ficou só especificado e as pendências.

## Modo B — Apply

1. Ler `design-system.md`. A spec do projeto vence os defaults desta skill. Não reabrir a direção, a família ou a identidade.
2. Token ou variante ausente: registrar a lacuna e resolver com quem decide. Não inventar no desenho.
3. Escolher componentes e composição pelos guias 03 e 04. Padrões de outro produto não são universais.
4. Construir pela skill Paper.
5. Revisar acessibilidade e antipadrões ([05](guides/05-accessibility.md), [06](guides/06-anti-patterns.md)). A revisão visual usa os critérios do workflow Paper.
6. Cobrir a matriz de estados, modos e faixas adotada na spec, não todas as combinações possíveis.
7. Movimento, quando a tela tiver transição ou overlay, segue [guides/08-motion.md](guides/08-motion.md). Anotar na spec se a ferramenta não executar.
8. Relatar o que saiu do sistema e por quê.

## Modo C — Audit

Quando pedirem comparação com o produto entregue ou mapa de lacunas, seguir [guides/09-design-code-parity.md](guides/09-design-code-parity.md). Entregar relatório, prioridades e limites. Auditoria não autoriza corrigir, migrar, publicar nem gerar código.

## Guias

| Arquivo | Uso |
| --- | --- |
| [guides/01-bootstrap-interview.md](guides/01-bootstrap-interview.md) | Entrevista e preenchimento da spec |
| [guides/02-foundations.md](guides/02-foundations.md) | Níveis de token, cor, espaço, tipo, grid |
| [guides/03-component-selection.md](guides/03-component-selection.md) | Escolha entre componentes parecidos |
| [guides/04-composition-rules.md](guides/04-composition-rules.md) | Camadas, botões, formulários, feedback |
| [guides/05-accessibility.md](guides/05-accessibility.md) | Critérios e recomendações de acessibilidade |
| [guides/06-anti-patterns.md](guides/06-anti-patterns.md) | O que evitar |
| [guides/07-paper-workflow.md](guides/07-paper-workflow.md) | Encaminhamento; o procedimento está na skill Paper |
| [guides/08-motion.md](guides/08-motion.md) | Movimento |
| [guides/09-design-code-parity.md](guides/09-design-code-parity.md) | Auditoria de paridade, sem execução automática |
| [guides/10-states-and-empty-states.md](guides/10-states-and-empty-states.md) | Estados e vazios |
| [guides/11-ux-writing.md](guides/11-ux-writing.md) | Voz e glossário |
| [guides/contexts/apps-and-dashboards.md](guides/contexts/apps-and-dashboards.md) | Tarefa, dados e densidade |
| [guides/contexts/sites-and-landing-pages.md](guides/contexts/sites-and-landing-pages.md) | Narrativa, leitura e CTA |
| [templates/design-system-spec.md](templates/design-system-spec.md) | Modelo da spec do projeto |

## Referências opcionais

Não são o sistema padrão. Se a direção aprovada nomear uma delas, ler a documentação oficial e levar para a spec só o que a ficha autorizar.

- [Carbon](https://carbondesignsystem.com/) e [Tangram](https://tangram.rdstation.com.br/) são exemplos de sistemas publicados. Consultar o site oficial. Não misturar a paleta de outro sistema para completar a tabela de cor que a spec não trouxe.

## Fora de escopo

Gerar código, impor framework ou transferir a paleta de outro sistema. Entregar nomes de token para um handoff futuro é permitido. Implementar o código é outro pedido.
