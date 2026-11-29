# Componentes que faltam

O design system tem **8 componentes**. O `src/components/` do portfólio tem cerca de **90 arquivos**. Esta página separa o que deveria virar parte do kit do que pertence ao site.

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

Falta também a propriedade `focusOnError` do `TextField` (ver [TextField](Componente-TextField)).

### Camadas

| Componente | O que é | Observação |
| --- | --- | --- |
| `Modal` | Diálogo em portal, com foco preso, fundo `inert`, trava de rolagem e tela cheia no celular | Já é genérico no portfólio. Depende do hook `useModalBehavior` |
| `Lightbox` | Ampliação de imagem | |
| `SettingsMenu`, `LanguageSelector` | Menus suspensos | Têm lógica de idioma; extrair só o menu |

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
| `VisuallyHidden` | Texto só para leitor de tela (no kit existe a classe `pf-visually-hidden`) |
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

`MarkdownDocument`, `MarkdownCodeBlock`, `MarkdownInlineCode`, `MarkdownLink`, `MarkdownTable`, `MarkdownTableHeaderCell`, `MarkdownTaskCheckbox`, `MarkdownToken`, `TextDocument`.

Formam um conjunto coeso para renderizar documentos. Podem virar um **pacote separado** (ou módulo opcional), porque trazem dependências próprias (renderizador de markdown e realce de código). Não devem pesar no kit base.

## Ícones que faltam

O portfólio tem 25 ícones e o kit 14. Faltam **11**:

`chevronLeft`, `chevronRight`, `pin`, `check`, `github`, `linkedin`, `file`, `zoomIn`, `star`, `motion`, `settings`.

`github` e `linkedin` são marcas, e não ícones de interface. Vale decidir se entram no kit ou ficam com o consumidor.

## Componentes que nenhum dos dois tem

Comparando com Material 3 e Apple HIG (ver [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG)), o kit não tem e pode precisar:

- `Badge` com tons (sucesso, aviso, erro) e `Banner`. O handoff original do portfólio previa os dois.
- Botão com papel **destrutivo**.
- Checkbox, radio e switch como controles próprios.
- Select e dropdown.
- Tooltip.
- Tabs.

Nenhum deles é urgente. A regra é criar quando o primeiro uso real aparecer, e não antes.
