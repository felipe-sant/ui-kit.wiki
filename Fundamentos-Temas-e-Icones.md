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

Quem controla a troca (um `ThemeToggle` no kit, ou o consumidor) ainda é uma decisão aberta, descrita no [Roadmap](Roadmap-do-pacote-npm). Ver também [Desenvolvimento](Desenvolvimento).

## Ícones

SVG inline, traçado no vocabulário do **Lucide**.

| Atributo | Valor |
| --- | --- |
| `viewBox` | `0 0 24 24` |
| `fill` | `none` |
| `stroke` | `currentColor` |
| Extremidades | Arredondadas |
| Traço | 2 |
| Tamanho | 12 a 20px |

- O ícone **herda a cor do texto** (`currentColor`).
- É **decorativo** (`aria-hidden`). Quando for o único conteúdo de um controle, o controle precisa de nome acessível (`IconButton` exige `label`).
- Setas dentro de texto são **caracteres** (`→ ← ↗ ↓ ▾`), não ícones.
- Sem emoji.

### Nomes disponíveis no kit (14)

`search`, `close`, `chevronDown`, `download`, `menu`, `moon`, `sun`, `arrowLeft`, `arrowRight`, `alert`, `spinner`, `mail`, `filter`, `copy`.

O portfólio tem **25**. Os 11 que faltam estão em [Componentes que faltam](Componentes-que-faltam).
