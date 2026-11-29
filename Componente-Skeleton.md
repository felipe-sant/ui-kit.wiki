# Skeleton

Marcador de conteúdo carregando, na **forma** do conteúdo real.

## Propriedades

| Propriedade | Valores | Observação |
| --- | --- | --- |
| `shape` | `line`, `title`, `media`, `photo`, `card` | |
| `width` | `full`, `medium`, `short` | 100%, 60% e 30% |

### Formas

| Forma | Tamanho |
| --- | --- |
| `line` | Altura `space-4` (1rem) |
| `title` | Altura `space-8` (2rem) |
| `media` | Proporção 16:9 |
| `photo` | Proporção 1:1 |
| `card` | Altura de 6,5rem |

## Exemplo

```tsx
<Skeleton shape="title" width="medium" />
<Skeleton shape="line" width="full" />
<Skeleton shape="media" width="full" />
```

## Aparência

Fundo com um brilho que corre da esquerda para a direita (1,4s por ciclo). As cores base e de brilho mudam por tema (`--skeleton-base` e `--skeleton-sheen`).

## Acessibilidade

- É `aria-hidden="true"`. **Anuncie o carregamento em outro lugar**, por exemplo com um `Spinner` com `label` ou uma região `aria-busy`.
- O brilho **para** com movimento reduzido.

## Quando não usar

Nunca no mesmo bloco que um `Spinner`.
