# Aprendendo com Material 3 e Apple HIG

Comparação entre o nosso design system e os dois sistemas de referência. O objetivo é entender **por que** cada escolha existe.

## Como esta pesquisa foi feita (e o que não está confirmado)

Leia isto antes das comparações.

- **Material 3 (Google).** As páginas de `m3.material.io` são renderizadas no navegador e não puderam ser lidas. Os números vêm do **código oficial do Material Web** (repositório `material-components/material-web`, arquivos de tokens e documentação). O repositório está em **modo de manutenção** ("pending new maintainers"), então serve como referência de tokens, não como projeto em evolução.
- **Apple HIG.** As páginas HTML também não carregam. Foram lidos os dados JSON que alimentam o site da Apple. As páginas de Cor e Tipografia são enormes e só foram lidas em parte.
- Onde aparece **(inferência)**, é interpretação, não afirmação da fonte. Onde aparece **(não confirmado)**, não deve ser citado como fato.
- **Clarity, deference e depth** são os princípios do iOS 7 (2013), vistos em cópias secundárias. **Não** estão nas páginas atuais da HIG que foram lidas. Trate como contexto histórico.
- O motivo oficial do alvo de 44pt da Apple não está nas páginas lidas. A explicação "tamanho da ponta do dedo" é inferência.

Para confirmar os pontos em aberto, o caminho mais curto é abrir `m3.material.io` e `developer.apple.com/design/human-interface-guidelines` no navegador.

## Visão geral

| Tema | Este kit | Material 3 | Apple HIG |
| --- | --- | --- | --- |
| Tokens | Valores brutos e papéis semânticos | Três camadas: reference, system, component | Cores semânticas dinâmicas pelo sistema |
| Pares de cor | `*-surface` / `*-ink` | `X` / `on-X` | Hierarquia de fundos e níveis de label |
| Tipografia | 11 estilos por papel, base 16px | 15 estilos (5 papéis × 3 tamanhos) | Estilos de texto com Dynamic Type |
| Estados | Regras por componente | State layers com opacidades globais | Estado pressionado obrigatório em botão customizado |
| Elevação | Linha, sem sombra (exceto modal) | Níveis 0 a 5, mais degraus de superfície | Fundo base e elevado, material |
| Forma | Um único raio (0.3rem) | 7 degraus, de 0 a pílula | Raios concêntricos |
| Alvo de toque | 44px (`hit-min`) | 48dp | 44×44pt |
| Movimento | Um easing, poucas durações | Muitas curvas e 16 durações | Proposital, opcional, Reduce Motion |

## 1. Camadas de tokens

**Material 3** separa três camadas (fonte: documentação de tema do Material Web):

- **Reference:** valores concretos. `--md-ref-palette-primary40` = `#6750a4`.
- **System:** papéis. `--md-sys-color-primary` aponta para `primary40` no claro e `primary80` no escuro.
- **Component:** atributos de um componente. `--md-filled-button-container-color` aponta para `primary`.

A cadeia é: palette → papel de cor → cor do botão. **O tema escuro só troca o mapeamento do meio.** Nenhum componente muda (inferência, a partir do código).

**Neste kit:** a escala neutra e os âmbares (`neutral-*`, `brand-*`) fazem o papel de *reference*. Os papéis (`bg-page`, `text-body`) fazem o papel de *system*. Não há tokens de componente: os componentes usam papéis direto no CSS.

**Lição:** duas camadas já pagam o custo. Uma terceira (por componente) só se justifica onde existir variação real. Um exemplo do Material: `.square-buttons { --md-filled-button-container-shape: ... }` muda todos os botões dentro daquele seletor sem tocar no componente.

## 2. Pares de cor

**Material 3:** todo `X` tem um `on-X`. `primary` (40) pede `on-primary` (100). No escuro, `primary` (80) pede `on-primary` (20). Os pares são tons escolhidos para contraste, não cores escolhidas a olho. Também há `surface-container-lowest` a `highest` (cinco degraus de superfície) e `outline` / `outline-variant`.

**Apple:** cores definidas **pelo propósito, não pela aparência**. Não redefina o significado (não use a cor de separador como cor de texto). Não fixe valores no código, porque o sistema pode mudá-los. Fundos em três níveis (primário, secundário, terciário) e rótulos em quatro (`label` a `quaternaryLabel`). Toda cor customizada precisa de variante clara, escura e de **contraste aumentado**.

**Neste kit:** `*-surface` / `*-ink` fazem o mesmo papel dos pares. `bg-page`, `bg-raised` e `bg-placeholder` são os degraus de fundo.

**Lições:**
- Defina o fundo **junto com o texto que passa contraste sobre ele**. O contraste vira propriedade do par.
- Os fundos do kit têm três degraus. O Material tem cinco. Hoje não há problema, mas o rodapé e o chrome já precisaram de tokens próprios (`surface-chrome`, `surface-footer` no portfólio). É sinal de que a escala de superfícies pode crescer.
- A Apple pede uma variante de **contraste aumentado**. O kit não tem. Fica no [Roadmap](Roadmap-do-pacote-npm) como pergunta aberta.

## 3. Tipografia

**Material 3:** cinco papéis (display, headline, title, body, label) em três tamanhos, 15 estilos. Cada token guarda **fonte, tamanho, altura de linha, peso e tracking** juntos. Duas famílias: `brand` (display e headline) e `plain` (corpo e label), o que permite trocar a fonte de títulos sem tocar na de leitura.

**Apple:** estilos por papel (`largeTitle`, `title`, `headline`, `body`, `callout`, `caption`...). O tamanho padrão no iOS é 17pt. O texto escala com **Dynamic Type** (o Body vai de 14 a 23 e chega a 53 nos tamanhos de acessibilidade). Evitar pesos leves. Evitar truncar. Permitir ampliar a pelo menos 200%.

**Neste kit:** 11 estilos nomeados por papel, três famílias (heading, body, mono). A divisão entre família de título e de leitura é a mesma ideia do `brand`/`plain`.

**Lições:**
- Nomear por papel, não por tamanho, é consenso nos três sistemas.
- Os tamanhos do kit estão em `px` nos tokens. Para respeitar a preferência de tamanho de fonte do navegador (o equivalente web do Dynamic Type, inferência), vale usar `rem`. A CSS do `bundle` já usa `rem` nos componentes (`--text-body-md: 1rem`), mas o arquivo de tokens declara `px`. Detalhe para o [Roadmap](Roadmap-do-pacote-npm).
- Pesos finos: o kit usa 400 a 800. Está alinhado com a recomendação da Apple.

## 4. Estados

**Material 3 (`state layers`):** uma sobreposição semitransparente na **cor do conteúdo**. Opacidades globais: hover **0.08**, focus **0.12**, pressed **0.12**, dragged **0.16**. Desabilitado: conteúdo a **0.38** e fundo a **0.12**. O anel de foco é um componente à parte, baseado em `:focus-visible`.

**Apple:** botão customizado deve ter sempre **estado pressionado**, "senão pode parecer sem resposta". Evite movimento em interações frequentes.

**Neste kit:** cada componente tem a própria regra. O botão primário troca para um degradê vertical próprio no hover (`brand-hover-start` e `brand-hover-end`), o secundário troca fundo e borda, o desabilitado fica com `opacity: 0.5`, o clique faz `scale(0.97)`.

**Lição:** é a diferença mais ensinável entre os sistemas. O Material resolve todos os estados com **quatro números globais** e funciona sobre qualquer fundo, porque usa a cor do conteúdo. O kit decide componente a componente, o que dá mais controle visual e mais coisa para manter coerente. O botão primário com degradê é um caso onde uma camada de estado não funcionaria bem, e por isso o kit usa um degradê próprio no hover, com tokens específicos.

## 5. Elevação: linha ou sombra

**Material 3:** níveis 0, 1, 3, 6, 8 e 12 dp. A documentação diz que a escala é **deliberadamente limitada**, com repouso nos níveis 0 a 3 e níveis 4 e 5 reservados para estados como hover. O Material Web implementa a elevação como **sombra**. A superfície mais alta também pode ser expressa por cor, com `surface-container-*` e `surface-tint`. A documentação lida não explica a elevação tonal; essa leitura é **inferência**.

**Apple:** a elevação vem do fundo (base mais escuro, elevated mais claro no escuro) e de **material** (Liquid Glass para controles e navegação, materiais padrão para conteúdo). A HIG **não trata sombra** como mecanismo de elevação nas páginas lidas (inferência).

**Neste kit:** "linha, não sombra". Repouso com 1px em `border-subtle`, ativo com 2px em `brand-variant`, sombra só no modal.

**Lição:** a regra do kit **não é invenção isolada**. Não é da Apple nem do Material, mas é coerente com os dois: no escuro, a separação já vem do tom do fundo. Para o tema escuro, a recomendação da Apple (superfície elevada **mais clara**) vale. No kit, `bg-raised` escuro (`#242422`) é mais claro que `bg-page` (`#191919`), como pede a prática.

## 6. Forma

**Material 3:** sete degraus: `none` 0, `extra-small` 4px, `small` 8px, `medium` 12px, `large` 16px, `extra-large` 28px, `full`. O botão usa `full` (pílula). A distinção comunica o tipo do componente (inferência).

**Apple:** raios **concêntricos**. O elemento interno tem raio menor que o contêiner, e o formato do hardware define a curvatura. A página sobre Liquid Glass fala em formas concêntricas.

**Neste kit:** um único raio, `0.3rem`, e `radius-pill` reservado sem uso.

**Lição:** o raio único é uma escolha **sua**, e não vem de nenhum dos dois sistemas. Troca a distinção entre tipos de componente por coerência e por menos tokens. Há um ponto de atenção: se um dia houver elemento com raio **dentro** de outro com raio (um chip dentro de um card, por exemplo), o raio único deixa o canto interno visualmente "grosso". A regra da Apple (raio interno = raio externo menos o espaçamento) resolve isso (inferência). Vale registrar a decisão, como o portfólio faz com a D11.

## 7. Movimento

**Material 3:** curva padrão `cubic-bezier(0.2, 0, 0, 1)`, mais `accelerate` (saída) e `decelerate` (entrada). Durações de 50 a 1000ms em passos de 50 (`short1` a `extra-long4`).

**Apple:** movimento **proposital**, **opcional** (nunca a única forma de comunicar algo), **interrompível**. Com **Reduce Motion**: troque transições por fade, não anime profundidade, use molas mais firmes.

**Neste kit:** `cubic-bezier(0.2, 0, 0.2, 1)` (muito próxima da curva padrão do Material), 120ms para cor e borda, `prefers-reduced-motion` zera durações.

**Lição:**
- A curva do kit é quase a do Material (`0.2, 0, 0.2, 1` contra `0.2, 0, 0, 1`). Isso é coincidência ou escolha, e vale saber qual.
- Quatro durações e duas ou três curvas cobrem quase tudo. O kit tem uma curva. Falta uma curva de saída e outra de entrada se aparecerem menus e modais animados.

## 8. Acessibilidade e alvo de toque

| | Alvo de toque | Contraste de texto |
| --- | --- | --- |
| Este kit | 44px | 4,5:1 nos dois temas |
| Apple | 44×44pt (mínimo absoluto de 28pt no iOS) | 4,5:1 até 17pt, 3:1 em texto maior ou em negrito |
| Material (Android) | 48dp | 4,5:1 para texto, 3:1 para superfícies e elementos que não são texto |

- A região de toque **pode ser maior que o desenho**. O botão do Material Web tem 40px de altura visual e área de toque de 48 (um componente separado de alvo de toque).
- O kit usa `min-height: hit-min` direto no botão, o que torna o desenho tão grande quanto o alvo. É mais simples e funciona. Se um dia o design pedir controle visualmente menor, o alvo precisa continuar com 44px.
- **Nunca só cor.** Apple e Material dizem o mesmo que o kit já faz.
- Apple: ofereça ao menos um esquema de **maior contraste** quando a opção do sistema estiver ligada. O kit não tem.

## 9. Ícones

**Apple (SF Symbols):** nove pesos e três escalas, para o ícone **casar com o peso do texto ao lado**. Variantes outline e fill (fill para seleção).

**Neste kit:** traço fixo (2) e tamanho de 12 a 24px, `currentColor`.

**Lição:** o ícone herda a **cor** do texto, mas o traço não acompanha o **peso** do texto. Com texto em 500 ou 600, o traço de 2 pode parecer leve. Não é problema hoje, mas é a ideia por trás dos pesos do SF Symbols.

## 10. Como cada sistema documenta um componente

| Sistema | Estrutura |
| --- | --- |
| **Material Web** (leitura direta) | Demo interativa, Types, Usage, Accessibility, um bloco por variante, Theming (tabela de tokens com valores padrão), "All tokens" com link para o arquivo. Liga sempre três coisas: artigo de design, documentação da API e código |
| **Apple HIG** (Buttons) | Best practices, Style, Content, Role, Platform considerations, Resources |
| **Este kit hoje** | Um parágrafo por componente, com origem no portfólio |

Pontos que valem copiar:

- **Papéis de botão** (Apple): normal, primary, cancel, destructive. Regra: **nunca** marque como primary um botão destrutivo, mesmo que seja a ação mais provável. O kit ainda não tem variante destrutiva.
- **`loading` em ação que demora** (Apple): o rótulo troca ("Checkout" vira "Checking out…"). O `Button` do kit já tem `loading`.
- **Placeholder não substitui rótulo** (Apple, Text fields): ele some quando a pessoa digita. O `TextField` já exige `label`.
- **Primário no máximo 1 ou 2 por tela** (Apple). O kit é mais estrito: um por bloco.
- **Tabela de tokens por componente** (Material): cada página mostra quais tokens o componente lê. Seria útil nas páginas de componente desta wiki.
- **`size` herdável do contêiner** (SwiftUI `controlSize`): um formulário inteiro muda de tamanho de uma vez. No kit, `size` é por componente.

## O que o kit já faz bem

- Tokens por papel, com tema escuro quente e sem branco puro.
- Pares de superfície e tinta, e "nunca só cor".
- Alvo de 44px em todo controle.
- Rótulo obrigatório em botão só de ícone.
- Movimento reduzido respeitado.

## O que vale decidir depois de estudar os dois

Estas perguntas vão para o [Roadmap](Roadmap-do-pacote-npm) como decisões abertas, sem resposta definida aqui:

1. Tokens de movimento entram no arquivo de tokens?
2. Haverá tokens de componente, ou só valores brutos e papéis?
3. Haverá variante de contraste aumentado?
4. Os estados passam a usar camadas globais, ou continuam por componente?
5. O raio único tem exceção para elementos aninhados?
6. O `size` pode ser definido num contêiner?

## Outros sistemas para estudar depois

Fora do escopo desta primeira pesquisa: Radix e shadcn/ui (como entregar componentes headless e acessíveis em React), Carbon (IBM, que tem a mesma família de fontes do kit), Polaris (Shopify) e GOV.UK (documentação e acessibilidade).
