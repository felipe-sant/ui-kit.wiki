# Icon

Ícone SVG traçado no vocabulário do Lucide.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `name` | `IconName` | Obrigatória |
| `size` | `number` | Em pixels. Faixa recomendada: 12 a 20 |

## Nomes disponíveis

`search`, `close`, `chevronDown`, `download`, `menu`, `moon`, `sun`, `arrowLeft`, `arrowRight`, `alert`, `spinner`, `mail`, `filter`, `copy`.

A versão do kit traz um **subconjunto** do inventário do portfólio (14 de 25).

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
