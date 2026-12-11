# Componentes que faltam

O design system tem **11 componentes**. O `src/components/` do portfólio tem cerca de **90 arquivos**. Esta página separa o que deveria virar parte do kit do que pertence ao site.

## Critério

Um componente entra no kit se:

1. **Não conhece o domínio.** Não sabe o que é projeto, trajetória, currículo.
2. **Não depende de rota, store ou i18n do portfólio.** O texto chega por propriedade.
3. **Serve a mais de um projeto.**

A lista abaixo é uma **proposta de triagem** feita só pelo nome e pela documentação do portfólio. Cada item precisa de uma leitura do código antes de entrar.

## Candidatos naturais ao kit

### Ações e navegação

| Componente | O que é | Observação |
| --- | --- | --- |
| `ButtonLink` | Link com aparência de botão | |
| `ExternalButtonLink` | Link externo com aparência de botão | Avaliar fundir com `ButtonLink` |
| `SkipLink` | Link "pular para o conteúdo" | Acessibilidade |
| `CopyEmailButton` | Botão que copia um texto | O nome é específico; a ideia (copiar) é genérica |

### Formulário

| Componente | O que é |
| --- | --- |
| `SearchInput` | Campo de busca com botão de limpar |
| `FilterGroup` | Grupo de botões de filtro (`aria-pressed`) |
| `RadioChipGroup` | Opções exclusivas em forma de chip |

### Camadas

| Componente | O que é | Observação |
| --- | --- | --- |
| `Modal` | Diálogo em portal, com foco preso, fundo `inert`, trava de rolagem e tela cheia no celular | Já no kit (issue #16), sem a tela cheia no celular |
| `Lightbox` | Ampliação de imagem | Já no kit (issue #16), com várias imagens e navegação circular |
| `SettingsMenu`, `LanguageSelector` | Menus suspensos | O menu já está no kit como `DropdownMenu` (issue #16); a lógica de idioma fica no portfólio |

### Estado e carregamento

| Componente | O que é |
| --- | --- |
| `LoadError` | Mensagem de falha com "tentar de novo" |
| `StatusCard` | Cartão de estado |
| `SkeletonSwap`, `AsyncSection` | Alternam skeleton, erro e dados |
| `ChipsSkeleton` | Esqueleto de lista de chips |

### Utilitários

| Componente | O que é |
| --- | --- |
| `VisuallyHidden` | Texto só para leitor de tela (no kit existe a classe `uk-visually-hidden`) |
| `Reveal` | Entrada ao rolar |
| `FallbackImage` | Imagem com reserva |
| `Section` | Seção com título e contêiner |

### Tema e movimento

| Componente | O que é |
| --- | --- |
| `ThemeToggle` | Alternar tema |
| `MotionToggle` | Alternar movimento reduzido |

Dependem de como o kit decide controlar o tema. Ver o [Roadmap](Roadmap-do-pacote-npm).

### Estrutura de página

| Componente | Observação |
| --- | --- |
| `Header`, `Footer` | O README do design system já diz que **não estão** na v1. Têm conteúdo do portfólio; o kit pode oferecer a casca |
| `StackMarquee` | Faixa de itens em rolagem, com pausa por hover, foco e toque (decisão D68) |

## Provavelmente só do portfólio

Conhecem o domínio e **não** devem entrar no kit. Ficam no site, consumindo o kit.

- Projetos: `ProjectCard`, `ProjectCardSkeleton`, `ProjectsGrid`, `ProjectsToolbar`, `ProjectsFilterBar`, `ProjectsFiltersModal`, `ProjectsResults`, `ProjectsSummary`, `ProjectsEmptyState`, `ProjectsLoadMore`, `ProjectFacts`, `ProjectStack`, `ProjectLinks`, `ProjectGallery`, `ProjectDocumentSection`, `ProjectDocumentsNav`, `ProjectError`, `ProjectSkeleton`, `RelatedProjects`, `FeaturedProject`
- Trajetória e Informações: `Trajectory*`, `About*`, `CertificateChip`, `GroupCount`, `StackGroupList`, `ProfilePhoto`
- Contato e currículo: `ContactChannels`, `ContactForm`, `ResumeLink`, `ResumeModal`, `LazyResumeModal`, `ResumePdfPages`
- Marca e SEO: `CatLogo`, `JsonLd`, `PageMeta`, `Flag`

`ContactForm` é um caso de fronteira: o formulário em si é do site, mas ele usa `TextField` e é um bom teste de que o kit serve.

## Markdown

Entregue como **módulo opcional** em uma entrada separada do pacote, com as bibliotecas de Markdown como dependências opcionais de quem usa o módulo, para não pesar no kit base. Ver [Módulo de Markdown](Modulo-Markdown).

Do conjunto do portfólio (`MarkdownDocument`, `MarkdownCodeBlock`, `MarkdownInlineCode`, `MarkdownLink`, `MarkdownTable`, `MarkdownTableHeaderCell`, `MarkdownTaskCheckbox`, `MarkdownToken`, `TextDocument`), o módulo entrega um único componente, `Markdown`, com tabelas, títulos com âncora e blocos de código com realce. Ficam no portfólio, até alguém pedir: rebaixar o nível dos títulos, numerar tabelas e blocos de código, a caixa de tarefa personalizada e o bloqueio de imagens.

## Ícones que faltam

Nenhum. O kit tem os 23 ícones de interface do portfólio, conferidos um a um (mesmo desenho e mesmo traço, na [issue #14](https://github.com/felipe-sant/ui-kit/issues/14)). Os outros 2 do inventário do portfólio, `github` e `linkedin`, são marcas e **ficam no portfólio**, por decisão já tomada.

## Componentes que nenhum dos dois tem

Comparando com Material 3 e Apple HIG (ver [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG)), o kit não tem e pode precisar:

- `Banner`. O handoff original do portfólio previa um `Banner` e um `Badge` genéricos; o `Badge` com tons (sucesso, aviso e perigo) já está no kit.
- Botão com papel **destrutivo**.
- Checkbox, radio e switch como controles próprios.
- Select e dropdown.
- Tooltip.
- Tabs.

Nenhum deles é urgente. A regra é criar quando o primeiro uso real aparecer, e não antes.
