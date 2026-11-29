# IconButton

Botão quadrado só de ícone, com alvo de toque `hit-min`.

## Quando usar

Ação conhecida e repetida, onde o ícone basta: fechar, buscar, alternar tema.

## Quando não usar

Ação rara ou ambígua. Nesses casos use `Button` com rótulo escrito.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `icon` | `IconName` | Obrigatória |
| `label` | `string` | **Obrigatória.** Vira o `aria-label` |
| `disabled` | `boolean` | |
| `onClick` | função | |

## Exemplo

```tsx
<IconButton icon="close" label="Fechar" onClick={handleClose} />
```

## Aparência

- Largura e altura de `hit-min` (2,75rem).
- Cor `text-strong`. Hover com fundo `bg-highlight`.
- Clique com `scale(0.97)`.
- Foco com contorno de 2px em `focus-ring`.

## Acessibilidade

O `label` é o único nome do controle. Sem ele, o botão seria mudo para leitor de tela, e por isso a propriedade é obrigatória. O ícone dentro é `aria-hidden`.
