# Componentes

Versão 1.0.0 do design system: **28 componentes**, estilizados por um CSS único sobre os tokens. Todas as classes têm o prefixo `uk-`.

| Componente | Para que serve | Página |
| --- | --- | --- |
| `Button` | Ação, em três variantes e três tamanhos | [Button](Componente-Button) |
| `IconButton` | Botão quadrado só de ícone | [IconButton](Componente-IconButton) |
| `Icon` | Ícone SVG decorativo | [Icon](Componente-Icon) |
| `Chip` | Etiqueta de tecnologia ou categoria | [Chip](Componente-Chip) |
| `Badge` | Selo de estado, em três tons | [Badge](Componente-Badge) |
| `Spinner` | Ação em curso | [Spinner](Componente-Spinner) |
| `Skeleton` | Conteúdo carregando | [Skeleton](Componente-Skeleton) |
| `TextField` | Campo de texto com rótulo, dica e erro | [TextField](Componente-TextField) |
| `Modal` | Diálogo com foco preso, Esc e clique no fundo | [Modal](Componente-Modal) |
| `Lightbox` | Ampliação de imagens, com anterior, próxima e contador | [Lightbox](Componente-Lightbox) |
| `DropdownMenu` | Botão que abre uma lista de ações | [DropdownMenu](Componente-DropdownMenu) |
| `VisuallyHidden` | Texto só para leitor de tela | [VisuallyHidden](Componente-VisuallyHidden) |
| `SkipLink` | Link "pular para o conteúdo", visível só com foco | [SkipLink](Componente-SkipLink) |
| `ButtonLink` | Link com a aparência de um botão | [ButtonLink](Componente-ButtonLink) |
| `CopyButton` | Botão que copia um texto e mostra o resultado | [CopyButton](Componente-CopyButton) |
| `FallbackImage` | Imagem com bloco de reserva se não carregar | [FallbackImage](Componente-FallbackImage) |
| `FilterGroup` | Grupo de botões de filtro, vários ativos ao mesmo tempo | [FilterGroup](Componente-FilterGroup) |
| `RadioChipGroup` | Opções de escolha única em forma de chip | [RadioChipGroup](Componente-RadioChipGroup) |
| `ChipsSkeleton` | Fileira de chips de carregamento | [ChipsSkeleton](Componente-ChipsSkeleton) |
| `LoadError` | Aviso de falha com "tentar de novo" | [LoadError](Componente-LoadError) |
| `SearchInput` | Campo de busca com botão de limpar | [SearchInput](Componente-SearchInput) |
| `ThemeToggle` | Escolha do tema: claro, escuro ou sistema | [ThemeToggle](Componente-ThemeToggle) |
| `MotionToggle` | Botão que liga e desliga o movimento reduzido | [MotionToggle](Componente-MotionToggle) |
| `Reveal` | Entrada do conteúdo ao rolar, na primeira vez | [Reveal](Componente-Reveal) |
| `Section` | Bloco de página com título e dica | [Section](Componente-Section) |
| `SkeletonSwap` | Troca entre esqueleto, erro e dados | [SkeletonSwap](Componente-SkeletonSwap) |
| `StateCard` | Cartão dos estados vazio, erro e informação | [StateCard](Componente-StateCard) |
| `AsyncSection` | Seção com título que troca entre esqueleto, aviso de falha e dados | [AsyncSection](Componente-AsyncSection) |

O portfólio tem cerca de 90 componentes. A lista do que ainda não está aqui, e o que é reutilizável de verdade, está em [Componentes que faltam](Componentes-que-faltam).

## Regras gerais

1. **Use estes componentes antes de criar um equivalente.**
2. **O texto vem de quem consome.** Nenhum componente carrega texto fixo.
3. **Ícone sozinho exige `label`.**
4. **Só um botão primário por bloco.** É o único com degradê.
5. **Estilização por papel de token**, nunca por hex.

## Como a página de cada componente é organizada

Cada página segue o mesmo roteiro, inspirado em como Material 3 e Apple HIG documentam componentes:

1. **Quando usar** e quando **não** usar.
2. **Variações** (variantes, tamanhos, estados).
3. **Propriedades** com tipo e valor padrão.
4. **Acessibilidade.**
5. **Regras de conteúdo.**

## Origem

Os componentes do design system foram **recriados à mão** a partir do repositório do portfólio. Isso importa: existe uma versão no portfólio e outra no kit, e elas podem divergir. Já há diferenças de propósito, como o `AvailabilityBadge` que virou `Badge` com tons. O [Roadmap](Roadmap-do-pacote-npm) trata de como o portfólio passa a consumir o pacote.
