# Skeleton

Marcador de conteúdo carregando, na **forma** do conteúdo real.

## Propriedades

| Propriedade | Valores | Observação |
| --- | --- | --- |
| `shape` | `line`, `title`, `media`, `photo`, `card`, `fill` | Sem ele, vale `line` |
| `width` | `full`, `medium`, `short` | 100%, 60% e 30%. Sem ele, vale `full` |
| `announceLabel` | `string` | Opcional. Cria uma região `role="status"` só para leitor de tela, com esse texto |

### Formas

| Forma | Tamanho |
| --- | --- |
| `line` | Altura `space-4` (1rem) |
| `title` | Altura `space-8` (2rem) |
| `media` | Proporção 16:9 |
| `photo` | Proporção 1:1 |
| `card` | Altura de 6,5rem |
| `fill` | Preenche o elemento em volta (posição absoluta). Ver [Forma fill](#forma-fill) |

## Exemplo

```tsx
<Skeleton shape="title" width="medium" />
<Skeleton shape="line" width="full" />
<Skeleton shape="media" width="full" />
```

### Forma fill

A forma `fill` se posiciona em relação ao elemento em volta e acompanha os cantos dele. Por isso o elemento em volta precisa ter **posição própria** (por exemplo, `position: relative`): sem isso, o esqueleto se prende a um elemento mais distante da página. Ele também precisa ter **altura**, porque a forma `fill` não tem altura sozinha e, sem isso, não aparece.

```tsx
<div style={{ position: "relative", height: "12rem" }}>
    <Skeleton shape="fill" />
</div>
```

## Aparência

Fundo com um brilho que corre da esquerda para a direita (1,4s por ciclo). As cores base e de brilho mudam por tema e vêm dos tokens `skeleton-base` e `skeleton-sheen` (ver [Fundamentos: cor](Fundamentos-Cor)).

## Acessibilidade

- A forma é `aria-hidden="true"`.
- Com `announceLabel`, o componente cria uma região de status só para leitor de tela com o texto. Texto vazio conta como ausente: não cria a região. Sem `announceLabel`, **anuncie o carregamento em outro lugar**, por exemplo com uma região `aria-busy`.
- O brilho **para** com movimento reduzido, seja pedido pelo sistema (sem `data-motion` na página) ou pela página (`data-motion="reduced"`). Ver [Movimento e estados](Fundamentos-Movimento-e-Estados).

## Quando não usar

Nunca no mesmo bloco que um `Spinner`.
