# Chip

Etiqueta de tecnologia ou categoria.

## Aparência

- Fonte mono por padrão, 11px. Com `font="body"`, usa a fonte do corpo.
- Borda de 1px em `border-subtle`, raio `radius`.
- Texto em `text-body`, fundo transparente.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `children` | conteúdo | O texto, com a grafia oficial (`TypeScript`) |
| `font` | `"mono"` \| `"body"` | Opcional. Sem ele, vale `"mono"` |

## Exemplo

```tsx
<Chip>TypeScript</Chip>
<Chip font="body">Acessibilidade</Chip>
```

## Quando não usar

**O `Chip` não é clicável.** Para filtro use o [FilterGroup](Componente-FilterGroup) (vários ativos) ou o [RadioChipGroup](Componente-RadioChipGroup) (uma opção por vez).

## Acessibilidade

É texto estático. Não há estado de foco porque não há interação.
