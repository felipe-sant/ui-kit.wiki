# ChipsSkeleton

Fileira de chips de carregamento, todos com o mesmo desenho.

## Quando usar

Enquanto uma lista de filtros ou de opções em chip ainda está carregando.

## Quando não usar

Para outros formatos de carregamento (use o `Skeleton`) e para uma ação em curso (use o `Spinner`).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `count` | `number` | Número de chips. Padrão 3, teto 12 |
| `announceLabel` | `string` | Texto de anúncio, lido numa região de status. Vazio ou só de espaços vale como ausente |
| `className` | `string` | Acrescentada ao contêiner, mantendo a classe do kit |

Como o número é tratado: zero não mostra chip, fração é arredondada para baixo, negativo vira zero, mais de 12 mostra 12 e valor que não é número (`NaN`) vira o padrão de 3. Nada disso gera erro.

## Exemplo

```tsx
<ChipsSkeleton />
<ChipsSkeleton count={6} announceLabel="Carregando filtros" />
```

## Aparência

Reaproveita o `Skeleton` sem alterá-lo: cada chip tem altura `hit-min` e largura `space-16`, e o contêiner quebra a linha com `space-2` entre eles. O brilho é o do `Skeleton` e para com o movimento reduzido, do sistema e da página. Classe do contêiner: `uk-chips-skeleton`.

## Acessibilidade

Os chips ficam escondidos do leitor de tela (`aria-hidden`), como no `Skeleton`. Com `announceLabel`, o texto é anunciado numa região de status; sem ele, o esqueleto fica mudo.

## Regras de conteúdo

O kit não escreve texto: o anúncio vem de quem usa e, sem ele, nada é dito.
