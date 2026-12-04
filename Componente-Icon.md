# Icon

Ícone SVG traçado no vocabulário do Lucide.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `name` | `IconName` | Obrigatória. Um nome fora da lista não passa na checagem de tipos |
| `size` | `IconSize` | Em pixels, de 12 a 24 (só esses inteiros passam na checagem de tipos). Sem ele, vale 16 |

## Nomes disponíveis

`search`, `close`, `chevronLeft`, `chevronRight`, `chevronDown`, `download`, `menu`, `moon`, `sun`, `spinner`, `pin`, `check`, `alert`, `mail`, `file`, `zoomIn`, `star`, `motion`, `settings`, `copy`, `arrowRight`, `arrowLeft`, `filter`.

São **23 ícones**, conferidos contra os do portfólio (mesmo desenho e mesmo traço) e mostrados em grade no catálogo. Do inventário do portfólio (25) ficam de fora `github` e `linkedin`, que são marcas e ficam no portfólio. O kit também exporta os tipos `IconName` e `IconSize`.

## Exemplo

```tsx
<Icon name="mail" size={16} />
```

## Regras

- 24×24, `stroke="currentColor"`, traço 2, pontas arredondadas.
- Herda a cor do texto.
- **Decorativo** (`aria-hidden`).
- Sozinho dentro de um controle: o controle precisa de nome acessível. Use `IconButton`.
- Setas em texto corrido são caracteres (`→`), não `Icon`.

Ver [Fundamentos: temas e ícones](Fundamentos-Temas-e-Icones).
