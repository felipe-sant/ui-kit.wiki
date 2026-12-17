# Fundamentos: temas e ícones

## Temas

Dois temas, **claro** e **escuro**, ambos definidos nos tokens de cor.

- No CSS, o claro é `:root` e o escuro é `[data-theme="dark"]`.
- Estilize **sempre por papel** (`bg-page`, `text-body`), nunca por hex.
- Os valores de marca (âmbar) são iguais nos dois temas.
- O escuro é quente, não cinza-azulado: `bg-page` é `#191919`.

Alguns tokens são específicos de tema além da cor: `brand-hover-start` e `brand-hover-end` (o degradê do hover do botão principal) e `skeleton-base` e `skeleton-sheen` (as cores do `Skeleton`).

### Como o CSS gerado aplica o tema

- O tema claro fica em `:root`.
- `data-theme="dark"` na raiz ativa o escuro.
- Sem o atributo, o escuro vale quando o sistema prefere escuro.
- `data-theme="light"` vence a preferência do sistema.
- O tema claro declara `color-scheme: light` e o escuro declara `color-scheme: dark`, pelas mesmas vias (atributo ou preferência do sistema). Assim, barras de rolagem e controles nativos acompanham o tema.

### Faixa escura

Um bloco marcado com `data-surface="band"` usa `brand-variant` no anel de foco (`--focus-ring`), nos dois temas, para o foco continuar visível sobre a faixa escura. Fora dele, o anel segue a cor de cada tema. O fundo da faixa é `surface-chrome`: no claro vale o mesmo que o fundo da página, e no escuro vale `#141210`.

```html
<footer data-surface="band">
    <a href="/contato">Contato</a>
</footer>
```

### Código e degradê da marca

As cores de código são tokens de cor com valor nos dois temas: `code-bg`, `code-text`, `code-comment`, `code-keyword`, `code-string`, `code-number`, `code-function` e `code-type`. Cada cor de texto passa de 4,5:1 sobre `code-bg`. O degradê da marca é o token `brand-gradient` (vertical, de `brand-primary` a `brand-variant`), igual nos dois temas.

```css
pre {
    background-color: var(--code-bg);
    color: var(--code-text);
}

.destaque {
    background-image: var(--brand-gradient);
}
```

### Como importar

| Arquivo | O que traz | Obrigatório |
| --- | --- | --- |
| `@felipe-sant/ui-kit/tokens.css` | Tokens, temas, movimento reduzido e faixa escura | Sim |
| `@felipe-sant/ui-kit/fonts.css` | Declaração das 7 fontes incluídas e da reserva da IBM Plex Sans | Recomendado: sem ele a fonte cai na genérica |
| `@felipe-sant/ui-kit/components.css` | Estilo dos componentes | Se usar os componentes |
| `@felipe-sant/ui-kit/base.css` | Reset, corpo, títulos de 1 a 4 e foco visível | Opcional |

```css
@import "@felipe-sant/ui-kit/tokens.css";
@import "@felipe-sant/ui-kit/fonts.css";
@import "@felipe-sant/ui-kit/base.css";
@import "@felipe-sant/ui-kit/components.css";
```

O `base.css` é opcional: tokens, fontes e componentes não dependem dele. Ele usa só tokens e não inclui estilo de link, de parágrafo, rolagem nem o corte global de animações, porque os tokens de duração a zero já cobrem os componentes do kit.

Quem controla a troca é o [ThemeToggle](Componente-ThemeToggle), que aplica o atributo `data-theme` na raiz; guardar a escolha, e aplicá-la antes de pintar, fica com quem usa o kit (a página do componente traz um exemplo). Ver também [Desenvolvimento](Desenvolvimento).

## Ícones

SVG inline, traçado no vocabulário do **Lucide**.

| Atributo | Valor |
| --- | --- |
| `viewBox` | `0 0 24 24` |
| `fill` | `none` |
| `stroke` | `currentColor` |
| Extremidades | Arredondadas |
| Traço | 2 |
| Tamanho | 12 a 24px |

- O ícone **herda a cor do texto** (`currentColor`).
- É **decorativo** (`aria-hidden`). Quando for o único conteúdo de um controle, o controle precisa de nome acessível (`IconButton` exige `label`).
- Setas dentro de texto são **caracteres** (`→ ← ↗ ↓ ▾`), não ícones.
- Sem emoji.

### Nomes disponíveis no kit (23)

`search`, `close`, `chevronLeft`, `chevronRight`, `chevronDown`, `download`, `menu`, `moon`, `sun`, `spinner`, `pin`, `check`, `alert`, `mail`, `file`, `zoomIn`, `star`, `motion`, `settings`, `copy`, `arrowRight`, `arrowLeft`, `filter`.

O portfólio tem **25**. Os 2 que ficam de fora, `github` e `linkedin`, são marcas e ficam no portfólio (ver [Componentes que faltam](Componentes-que-faltam)).
