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
| `disabled` | `boolean` | Com ele, o clique não chama a ação |
| `onClick` | função | |
| `type` | `"button"` \| `"submit"` \| `"reset"` | Sem ele, vale `"button"` |

Os demais atributos de um botão HTML (referência, classe extra, `aria-pressed`, `aria-expanded`, `aria-controls`) chegam ao botão. Um `IconButton` sem `label`, ou com conteúdo interno, não passa na checagem de tipos.

## Exemplo

```tsx
<IconButton icon="close" label="Fechar" onClick={handleClose} />
```

## Aparência

- Largura e altura de `hit-min` (2,75rem).
- Cor `text-strong`. Hover com fundo `bg-highlight`.
- Clique com `scale(0.97)`. Com movimento reduzido, não encolhe e as transições saem.
- Foco com contorno de 2px em `focus-ring`.

## Acessibilidade

O `label` é o único nome do controle. Sem ele, o botão seria mudo para leitor de tela, e por isso a propriedade é obrigatória. O ícone dentro tem 20 pixels e é `aria-hidden`.
