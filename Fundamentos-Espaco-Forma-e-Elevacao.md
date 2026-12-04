# Fundamentos: espaço, forma e elevação

## Espaço

Passo de `space-1` a `space-16`, em `rem`. Os valores de `space-1` a `space-6` crescem de 0.25rem em 0.25rem.

| Token | Valor | Uso |
| --- | --- | --- |
| `space-1` | 0,25rem | Passo base |
| `space-2` | 0,5rem | Entre ícone e texto |
| `space-3` | 0,75rem | Padding vertical de controle |
| `space-4` | 1rem | Espaço padrão entre elementos |
| `space-5` | 1,25rem | Padding horizontal de controle |
| `space-6` | 1,5rem | Entre blocos relacionados |
| `space-8` | 2rem | Entre grupos |
| `space-10` | 2,5rem | Entre seções pequenas |
| `space-12` | 3rem | Entre seções |
| `space-16` | 4rem | Entre blocos de página |
| `hit-min` | 2,75rem | **Alvo mínimo de toque** (44px) |

### Layout

| Token | Valor | Uso |
| --- | --- | --- |
| `container-max` | 73,75rem | Largura máxima do conteúdo |
| `header-height` | 4rem | Altura do cabeçalho |
| `measure` | 34rem | Medida de leitura do texto corrido |
| `pad-page` | `clamp(1.25rem, 4vw, 3rem)` | Espaço lateral da página |
| `pad-card` | `clamp(1.25rem, 3vw, 2.125rem)` | Espaço interno de cartão |
| `pad-control-y` | `space-3` | Espaço vertical de controle |
| `pad-control-x` | `space-5` | Espaço horizontal de controle |
| `border-width` | 1px | Borda padrão |
| `border-width-active` | 2px | Borda de item ativo e espessura do anel de foco |
| `focus-offset` | 2px | Afastamento do anel de foco |
| `ratio-media` | `16 / 9` | Proporção de imagem e vídeo |

```css
.pagina {
    max-width: var(--container-max);
    padding-inline: var(--pad-page);
}

.imagem {
    aspect-ratio: var(--ratio-media);
    border: var(--border-width) solid var(--border-subtle);
}
```

A escala não tem `space-7`, `space-9` nem `space-11`. Os tokens não dizem se isso foi intencional; se for, vale registrar o motivo.

`hit-min` é a regra de toque. Todo controle (`Button`, `IconButton`, `TextField`) tem pelo menos essa altura. A Apple usa 44pt pelo mesmo motivo: o dedo é impreciso.

## Forma

Existe **um único raio**: `radius` = 0.3rem. Ele vale para botões, campos, cards, imagens, chips e modais.

- Círculo só em indicador de status (o ponto do `Badge`).
- `radius-pill` (999px) existe mas está **reservado, sem uso**. Usá-lo exige rever a decisão D11 do portfólio.

Por que um raio só? Variar o raio por componente é uma das formas mais rápidas de um kit parecer incoerente. O Material 3 vai pelo outro caminho (uma escala de cantos, de 0 a totalmente arredondado) e a comparação está em [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).

## Elevação: linha, não sombra

O sistema separa camadas com **borda**, não com sombra.

| Situação | Tratamento |
| --- | --- |
| Repouso | 1px em `border-subtle` |
| Controle secundário | 1px em `border-control` |
| Campo de texto | 1px em `border-control` |
| Ativo ou selecionado | 2px em `brand-variant` |
| Não é conteúdo real | Tracejado |
| Modal | `shadow-modal`, a **única sombra** do sistema |

Card não tem sombra. Para dar ritmo à página, alterna-se bloco claro e faixa escura, em vez de trocar a cor do card.

### Imagem

- Imagem de projeto é sempre **16:9**.
- Placeholder é `bg-placeholder` com borda de 1px, **sem** ícone nem texto.

### Sombra do modal

`shadow-modal`: `0 12px 32px rgba(32, 32, 32, 0.18)` no claro e `0 12px 32px rgba(0, 0, 0, 0.4)` no escuro. Atrás dele, o token `overlay` escurece a página.
