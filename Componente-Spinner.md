# Spinner

Arco giratório para ação em curso, dentro de um botão ou ao lado de um texto.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `size` | `number` | Em pixels |
| `label` | `string` | Opcional. Com ele o spinner vira `role="status"` e anuncia o texto |

## Exemplo

```tsx
<Spinner size={16} label="Enviando mensagem" />
```

## Acessibilidade

- **Sem `label`:** decorativo, `aria-hidden`.
- **Com `label`:** `role="status"`, e o texto é lido pelo leitor de tela.

## Movimento

Uma volta a cada 700ms, linear.

## Quando não usar

**Nunca no mesmo bloco que um `Skeleton`.** Skeleton é para conteúdo que vai aparecer. Spinner é para uma ação.
