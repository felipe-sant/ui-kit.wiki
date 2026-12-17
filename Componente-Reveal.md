# Reveal

Faz o conteúdo entrar com uma animação curta, na primeira vez que ele aparece na tela ao rolar a página.

## Quando usar

Blocos que ficam abaixo da parte visível quando a página carrega e que ganham com uma entrada suave: listas, cartões, seções.

## Quando não usar

Conteúdo que já está visível ao carregar (ele aparece direto, sem animação), conteúdo que precisa estar sempre presente de imediato, ou animação que se repete a cada rolagem.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `children` | conteúdo | **Obrigatória.** O que entra ao rolar |
| `step` | número | Passo do atraso, de 0 a 5. Sem ele, vale 0. Abaixo de 0 vira 0 e acima de 5 vira 5 |

O atraso da entrada é o passo vezes o token `stagger`. Nenhum texto vem do kit.

## Exemplo

```tsx
<Reveal step={0}>
    <ProjectCard />
</Reveal>
<Reveal step={1}>
    <ProjectCard />
</Reveal>
```

## Comportamento

- **Só na primeira vez.** Depois de entrar, o conteúdo não volta a ficar escondido nem anima de novo, e o kit para de observar a rolagem dele.
- **Só o que está abaixo da área visível.** O conteúdo que já está visível ao carregar aparece direto e nunca fica escondido. Dentro de uma caixa com rolagem, vale a parte visível da caixa.
- **Movimento reduzido.** Pedido pelo sistema (quando a página não escolheu outro modo, sem `data-motion` na raiz) ou pela página (`data-motion="reduced"`), o conteúdo aparece direto, sem animação nem atraso. Se a preferência muda com o conteúdo escondido, ele aparece na hora.
- **Sem observação de rolagem.** Se o navegador não consegue observar a rolagem, o conteúdo aparece direto.
- **No servidor.** O conteúdo sai visível, nunca escondido. Só depois de a página carregar no navegador é que o que está abaixo da área visível fica escondido. Importar o kit não acessa a janela.
- **Foco.** Quem chega com Tab num elemento ainda escondido faz o conteúdo ficar visível.

## Aparência

Escondido, o conteúdo fica transparente e deslocado para baixo em `space-6`. A entrada anima só a opacidade e o deslocamento vertical, sempre na mesma direção, em `dur-base` (180 ms) com a curva `ease`. Esta é uma exceção explicada à regra de `dur-fast`: a duração curta vale para o movimento de controles (botões, chips, menu), e a entrada de conteúdo usa a duração média. O `dur-base` também zera com movimento reduzido.

## Acessibilidade

A Reveal não acrescenta papel nem atributo e não muda o que o leitor de tela lê: o conteúdo é lido igual antes e depois da entrada. O conteúdo escondido continua alcançável pelo teclado e se revela ao receber foco.
