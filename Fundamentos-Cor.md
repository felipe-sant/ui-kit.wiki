# Fundamentos: cor

Todos os valores vêm do arquivo de tokens do design system (versão 1.0.0). Os componentes leem só os **papéis**, nunca o hex.

## Princípios

- **Sem branco puro.** O claro parte de `neutral-050` (`#fbf9f5`) e o escuro de `bg-page` (`#191919`). Os dois são neutros **quentes**, não cinza-azulados. O branco puro foi rejeitado por cansar a vista.
- **Um único acento: o âmbar.** Três tons: `brand-primary` (`#ffcc00`), `brand-variant` (`#f19100`) e `brand-deep` (`#8a5a00`). Os valores **não mudam** entre temas.
- **O degradê é cor de ação.** `linear-gradient(180deg, brand-primary, brand-variant)`, sempre vertical, igual nos dois temas, com texto em `brand-ink`. No hover do botão primário o degradê é o mesmo, vertical, com os tokens `brand-hover-start` e `brand-hover-end` (abaixo). Aparece no botão primário e no selo de destaque. Não é fundo de bloco. A única exceção horizontal é uma linha de 2px no topo do rodapé.
- **Cor nunca está sozinha.** Sucesso, aviso e erro sempre vêm com palavra ou ícone.

## Papéis semânticos

### Fundo

| Token | Claro | Escuro | Uso |
| --- | --- | --- | --- |
| `bg-page` | `#fbf9f5` | `#191919` | Fundo da página |
| `bg-raised` | `#f3f0ea` | `#242422` | Cards, item em hover, rodapé no claro |
| `bg-placeholder` | `#eae6df` | `#2e2e2e` | Placeholder de imagem, com borda de 1px |
| `skeleton-base` | `#eae6df` | `#242422` | Fundo do `Skeleton` enquanto carrega |
| `skeleton-sheen` | `#f3f0ea` | `#302f2c` | Brilho que passa sobre o `Skeleton` |
| `bg-highlight` | `#fff6db` | `#3a2e10` | Destaque suave de âmbar, hover do botão de ícone |

### Borda

| Token | Claro | Escuro | Uso |
| --- | --- | --- | --- |
| `border-subtle` | `#dad5cc` | `#3a3a38` | Borda em repouso e divisor. Nunca em controle de formulário |
| `border-strong` | `#c4beb4` | `#69655f` | Borda decorativa, que não serve para marcar o limite de controles. No escuro já se distingue de `border-subtle` |
| `border-control` | `#7c7770` | `#6e6a64` | Borda dos controles: campo de texto e botão secundário. Tem 3:1 sobre `bg-page` (WCAG 1.4.11) |

### Texto

| Token | Claro | Escuro | Uso |
| --- | --- | --- | --- |
| `text-strong` | `#202020` | `#f2eee7` | Títulos e texto forte |
| `text-body` | `#4a4643` | `#c9c4bc` | Texto corrido |
| `text-weak` | `#565250` | `#a8a39b` | Texto secundário, um degrau abaixo de `text-body` |
| `text-label` | `#635f5a` | `#918c84` | Rótulos e metadados em mono |
| `text-link` | `#8a5a00` | `#ffcc00` | Link em texto corrido |

O âmbar puro não passa contraste como texto sobre fundo claro. Por isso o link é `brand-deep` no claro e `brand-primary` no escuro.

### Retorno de estado

| Tom | Superfície (claro / escuro) | Texto (claro / escuro) |
| --- | --- | --- |
| `success` | `#e8f0e3` / `#1e2a19` | `#3d6b2c` / `#7fbd63` |
| `warning` | `#fcefd9` / `#33270f` | `#8a5a00` / `#e0a83d` |
| `danger` | `#f7e3de` / `#3a1e17` | `#a23b22` / `#e28564` |

Cada tom tem duas cores: uma superfície suave e uma tinta saturada. Erro de campo usa `danger-ink` na borda e na mensagem, com ícone e texto.

### Outros

- `focus-ring`: `#8a5a00` no claro, `#f19100` no escuro. Contorno de foco de 2px.
- `surface-chrome` e `border-chrome`: fundo e borda de cabeçalho e rodapé. No escuro ficam um degrau abaixo da página (`#141210` e `#2c2925`).
- `overlay`: fundo escurecido atrás de modal.
- `brand-ink` (`#202020`): texto sobre qualquer fundo âmbar.
- `brand-hover-start` (`#f0c000` claro, `#d1a700` escuro) e `brand-hover-end` (`#e38800` claro, `#c67700` escuro): início e fim do degradê vertical do hover do botão primário, com texto em `brand-ink`.

## Escala neutra

Valores fixos, iguais nos dois temas. Alimentam os papéis acima.

`neutral-900` `#202020` · `800` `#332f2b` · `700` `#4a4643` · `600` `#635f5a` · `500` `#7c7770` · `400` `#a19b92` · `300` `#c4beb4` · `200` `#dad5cc` · `150` `#eae6df` · `100` `#f3f0ea` · `050` `#fbf9f5`

Faixas escuras de propósito (marquee, rodapé) usam `neutral-900` nos dois temas, com no máximo uma faixa de marquee por página.

## Por que existem pares surface/ink

O mesmo desenho aparece nos sistemas maduros: Material 3 chama de `primary` e `on-primary`. Aqui o par é `*-surface` e `*-ink`. A ideia é a mesma: quem escolhe o fundo já leva junto a cor de texto que passa contraste sobre ele, e ninguém precisa calcular. Veja [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).

Itens a revisar nesta paleta estão em [Pontos a revisar](Pontos-a-revisar).
