# BMR Contabilidade — Design System

Sistema de design da **BMR Contabilidade**, escritório contábil brasileiro. Todo o conteúdo aqui é derivado de um único material de origem: o bundle `bmr-design-system/` anexado a este projeto (pasta local, somente leitura).

## Fontes de origem

| Fonte | O que trouxe |
| --- | --- |
| `bmr-design-system/README.md` | Regra do monograma, famílias tipográficas, propósito do bundle |
| `bmr-design-system/assets/*.svg` | 6 SVGs oficiais: principal, horizontal e símbolo, em azul e branco |
| `bmr-design-system/brand/*.html` | Cards de logo (principal, horizontal, símbolo, variações de cor) |
| `bmr-design-system/foundations/cores.html` | Paleta exata com razões de contraste |
| `bmr-design-system/foundations/tipografia.html` | Gilda Display + Poppins, regras do descritor |

Não havia Figma, repositório, deck nem tela de produto no material. Nenhum link externo foi fornecido.

## Contexto de produto

A BMR é um escritório de contabilidade. O material de origem cobre **apenas identidade de marca** — não existe nenhuma interface de produto documentada. Por isso:

- **Não há UI kits neste design system.** Recriar telas exigiria inventar o produto, o que descaracterizaria o sistema. Ver "Lacunas e próximos passos".
- **Não há slides de exemplo**, porque nenhum template de apresentação foi fornecido.
- Os componentes foram autorados a partir das fundações da marca, cobrindo as necessidades típicas de um site institucional e de um portal do cliente (formulários, tabelas de obrigações, avisos de prazo).

## Índice

| Arquivo / pasta | Conteúdo |
| --- | --- |
| `styles.css` | Ponto de entrada — só linhas `@import` |
| `tokens/fonts.css` | Carregamento das famílias (Google Fonts) |
| `tokens/colors.css` | Cores base da marca + aliases semânticos |
| `tokens/typography.css` | Famílias, escala de texto, tracking |
| `tokens/spacing.css` | Espaçamento, raios, medidas de card |
| `tokens/elevation.css` | Scrim, sombras de camada flutuante, movimento |
| `assets/` | 6 SVGs oficiais da assinatura |
| `guidelines/` | 15 cards de fundação (Brand, Colors, Type, Spacing) |
| `components/core|forms|navigation|feedback|data/` | 23 componentes React + `.d.ts` + `.prompt.md` |
| `thumbnail.html` | Tile do design system |
| `SKILL.md` | Wrapper para uso como Agent Skill no Claude Code |

## Componentes

**core** — `Button`, `IconButton`, `Logo`, `SectionLabel`, `Card`, `Badge`, `Tag`
**forms** — `Field`, `Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, `Switch`
**navigation** — `Tabs`, `Breadcrumb`, `Pagination`
**feedback** — `Alert`, `Toast`, `Tooltip`, `Dialog`
**data** — `StatCard`, `DataTable`

### Adições intencionais

O material de origem não define inventário de componentes, então o conjunto acima é um set padrão dimensionado para as necessidades da BMR. Duas adições merecem nota:

- **`Logo`** — envelopa os SVGs oficiais para que ninguém redigite o monograma.
- **`SectionLabel`** — transforma em componente o rótulo em caixa alta 10px/0,22em que aparece em todos os cards do bundle original.

## Fundamentos de conteúdo

O material de origem é escrito em **português do Brasil**, em registro técnico e seco. Características observadas e adotadas:

- **Tom normativo, impessoal.** As instruções descrevem a regra, não conversam com o leitor: "Sempre em vetor, nunca redigitada", "só texto ≥24px", "nunca sobre azul institucional". Não há "você" nem "nós".
- **Precisão numérica como argumento.** Valores aparecem com vírgula decimal e unidade explícita: "traço 11,3% / 3,3% da capitular", "tracking 0,22em", "largura a 96% do monograma", "9,99:1 s/ branco". Quando existe um número, ele é citado — não arredondado.
- **Caixa alta apenas em rótulos curtos.** "MONOGRAMA E DETALHE", "TEXTO E DESCRITOR" — duas a três palavras, sem pontuação final.
- **Legendas em minúsculas separadas por ponto médio:** "Negativa · monocromática · bicolor (≥24px, nunca sobre azul institucional) · azul". O `·` é o separador da casa.
- **Vocabulário do domínio contábil sem simplificação:** DAS, DCTFWeb, FGTS, competência, regime tributário, obrigação. A marca fala com quem entende — ou com quem quer aprender o termo certo.
- **Sem emoji.** Em nenhum arquivo do material de origem. Não introduza.
- **Sem exclamação, sem superlativo, sem promessa.** Nenhum "revolucionário", "melhor", "incrível".
- Nomes de cor em português descritivo: "azul institucional", "azul vibrante", "branco quente", "creme", "cinza texto".

## Fundamentos visuais

**Paleta.** Cinco cores, todas do bundle original. `#1F3A93` azul institucional é a cor da marca e de toda ação primária (9,99:1 sobre branco). `#007BFF` azul vibrante é **cor de detalhe**, restrita a texto de 24px ou mais e nunca aplicada sobre o azul institucional. `#FFFEFB` branco quente é o fundo padrão — nunca branco puro. `#FFF5E0` creme é o fundo de apoio, usado para diferenciar um card sem recorrer a sombra. `#4A4A4A` cinza texto para corpo; `#EAE6DC` para bordas; `#A9A29B`/`#9C958D` para legendas.

**Tipografia.** Três famílias. **Gilda Display** é a serifa do monograma e de títulos editoriais — no logo, sempre em vetor, jamais redigitada. **Poppins** carrega texto, interface e o descritor da marca (Medium, caixa alta, tracking 0,22em, largura a 96% do monograma). **Libre Baskerville** estava embutida no bundle e é a serifa de leitura longa — pareceres e artigos.

**Espaçamento.** A escala do original é irregular de propósito: 14, 18, 26, 28 px aparecem literalmente nos cards. Foram preservados como tokens em vez de encaixados numa grade de 4/8. Padding de card: 26px. Gap de grid: 16px. Padding de página: 28px.

**Superfícies e sombras.** O bundle **não usa sombra em nenhum lugar**. Card = fundo branco + borda de 1px `#EAE6DC` + raio de 4px. Hierarquia vem de borda e de fundo creme, não de elevação. As únicas exceções autorizadas são camadas que flutuam sobre o conteúdo — `Toast` e `Dialog` — com sombra azulada de baixo contraste (`--shadow-overlay`, `--shadow-dialog`).

**Cantos.** Raio de 4px em quase tudo (é o valor do original). 2px para elementos minúsculos, 8px para blocos grandes, pílula só em `Badge` e `Switch`.

**Bordas.** Sempre 1px. Nunca borda colorida só num lado como acento.

**Fundos.** Sólidos. Sem gradiente, sem textura, sem padrão repetido, sem imagem full-bleed no material de origem. O contraste vem do par branco quente / creme e do bloco cheio de azul institucional.

**Imagens.** O material de origem não contém nenhuma fotografia ou ilustração. Não há direção de cor de imagem definida — se fotografia for necessária, peça referência ao cliente antes de assumir tratamento (quente, frio, granulado).

**Transparência e blur.** Só o scrim do diálogo (`rgba(74,74,74,.42)`) e o texto secundário sobre azul (`rgba(255,254,251,.72)`). Nenhum backdrop-filter.

**Estados.** Hover de ação primária **escurece** o azul (`#182F78`); press escurece mais (`#132560`). Hover de secundário/ghost recebe fundo levíssimo, nunca muda de cor de texto. Foco: borda azul institucional + anel de 3px `rgba(31,58,147,.32)`. Desativado: opacidade 0,45. Não há mudança de escala nem "shrink" no press.

**Animação.** Discreta e só funcional: 120/180/280ms com `cubic-bezier(.4,0,.2,1)`, aplicada a cor e borda. Sem bounce, sem entrada elástica, sem parallax.

**Layout.** Largura máxima de conteúdo 1120px. Grids de 2 a 5 colunas com gap de 16px — o padrão do bundle original é `repeat(N,1fr)` com gap 14–20px. Nenhum elemento fixo é definido no material de origem.

## Iconografia

**O material de origem não contém nenhum ícone.** Não há font de ícone, sprite, PNG ou SVG de ícone — apenas os 6 SVGs da assinatura. Emoji não aparece em nenhum arquivo. Caracteres unicode são usados apenas como pontuação decorativa: `·` (ponto médio) como separador de legenda e `×` como fechar.

Consequência prática, e esta é uma **substituição sinalizada**:

- Para protótipos, use **Lucide** via CDN (`https://unpkg.com/lucide@latest`), stroke de 1,5–2px, tamanho 16–20px, cor herdada do texto. Foi escolhido porque o traço linear fino combina com a leveza das bordas de 1px da marca; é uma escolha nossa, não da BMR.
- `IconButton` recebe o ícone como `children` — o sistema não embute nenhum set.
- Nunca desenhe um ícone à mão nem use emoji como ícone.
- **Se a BMR tiver um set de ícones, envie:** ele substitui o Lucide imediatamente.

## Fontes: nota de entrega

As fontes chegaram embutidas em base64 nos HTMLs do bundle, mas em **subsets muito reduzidos** (Poppins com 8KB por peso), suficientes só para o texto daqueles cards. Usar os subsets quebraria qualquer texto novo. As três famílias são fontes do Google Fonts, então `tokens/fonts.css` carrega **as famílias completas do Google Fonts** — mesmas fontes, entrega diferente, sem substituição de tipo.

Se a BMR tiver licença de arquivos próprios (ou quiser hospedagem local), envie os `.woff2` completos e trocamos o `@import` por `@font-face` locais.

## Lacunas e próximos passos

1. **Nenhuma interface de produto foi fornecida** — sem site, sem portal, sem app. Não há UI kit.
2. **Nenhum template de apresentação** — sem slides de exemplo.
3. **Nenhuma imagem ou ilustração** — direção fotográfica indefinida.
4. **Nenhum ícone** — Lucide entrou como substituto sinalizado.
5. **Variações monocromática e bicolor do logo** existem na norma escrita, mas sem SVG próprio nos assets.
6. **Libre Baskerville** estava embutida no bundle sem uso documentado; foi atribuída a leitura longa por inferência.
