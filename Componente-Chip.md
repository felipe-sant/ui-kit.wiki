# Chip

Etiqueta de tecnologia ou categoria.

## Aparência

- Fonte mono, 11px.
- Borda de 1px em `border-subtle`, raio `radius`.
- Texto em `text-body`, fundo transparente.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `children` | conteúdo | O texto, com a grafia oficial (`TypeScript`) |

## Exemplo

```tsx
<Chip>TypeScript</Chip>
```

## Quando não usar

**O `Chip` não é clicável.** Para filtro use um controle próprio. O portfólio tem `FilterGroup` e `RadioChipGroup` para isso, e eles ainda não estão no kit.

## Acessibilidade

É texto estático. Não há estado de foco porque não há interação.
