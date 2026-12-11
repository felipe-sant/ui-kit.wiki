# Lightbox

Camada que mostra imagens ampliadas sobre a página, uma por vez, com anterior, próxima e contador.

## Quando usar

Ampliar uma imagem, ou uma galeria, a partir de uma miniatura.

## Quando não usar

Para conteúdo que não é imagem (use o [Modal](Componente-Modal)). A miniatura que abre a ampliação não faz parte do componente: quem usa o kit a cria.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `open` | `boolean` | **Obrigatória** |
| `onClose` | função | **Obrigatória.** Chamada no Esc, no clique fora e no botão de fechar |
| `images` | lista | **Obrigatória.** Cada imagem tem `src`, `alt` (obrigatório, pode ser vazio) e `caption` (opcional) |
| `index` | `number` | **Obrigatória.** Imagem atual, a partir de zero |
| `onIndexChange` | função | **Obrigatória.** Recebe o novo número quando se pede anterior ou próxima |
| `label` | `string` | **Obrigatória.** Nome da ampliação para o leitor de tela |
| `closeLabel` | `string` | **Obrigatória.** Rótulo do botão de fechar |
| `previousLabel` | `string` | **Obrigatória.** Rótulo do botão de anterior |
| `nextLabel` | `string` | **Obrigatória.** Rótulo do botão de próxima |
| `counterLabel` | função | **Obrigatória.** Recebe a posição atual (a partir de 1) e o total e devolve o texto, por exemplo "2 de 5" |

Nenhum texto vem do kit. O `alt` vazio é aceito, para imagem decorativa, mas nunca é preenchido por padrão.

## Exemplo

```tsx
<Lightbox
    open={isOpen}
    onClose={() => setIsOpen(false)}
    images={photos}
    index={current}
    onIndexChange={setCurrent}
    label="Galeria de fotos"
    closeLabel="Fechar"
    previousLabel="Foto anterior"
    nextLabel="Próxima foto"
    counterLabel={(position, total) => `${position} de ${total}`}
/>
```

## Comportamento

- **Navegação circular.** Da última imagem, a próxima vai para a primeira; da primeira, a anterior vai para a última. Com mais de uma imagem, os botões nunca ficam indisponíveis.
- **Setas esquerda e direita** do teclado trocam de imagem, só com a ampliação aberta.
- **Uma imagem só:** sem botões, sem contador, e as setas não fazem nada.
- **Lista vazia** se comporta como fechada: não mostra nada, não trava a rolagem e não mexe no foco.
- **Índice fora da lista:** mostra a imagem válida mais próxima (a primeira ou a última).
- **Aviso da troca:** o leitor de tela é avisado, sem interromper, com o contador e a legenda da nova imagem.
- **Camada.** Mesmo comportamento do [Modal](Componente-Modal): foco preso e inicial no primeiro elemento focável, Esc, clique no fundo, resto da página inerte, rolagem travada, devolução do foco, empilhamento (o Esc fecha só a de cima) e abertura só depois que a página carrega no navegador.
- **Imagem que não carrega:** a ampliação não mostra reserva. Para ter um bloco de reserva, use o [FallbackImage](Componente-FallbackImage) na miniatura.
- **Aberta sobre um diálogo:** as setas só trocam a imagem quando a ampliação é a camada de cima.

## Aparência

- Fundo `overlay` com a imagem centralizada, inteira e sem corte (`object-fit: contain`), com no máximo 90% da altura da tela e sem passar da largura.
- Fechar, anterior e próxima são `IconButton` sobre o fundo `bg-raised`, com alvo de `hit-min`.
- Contador e legenda embaixo, em `text-body` sobre `bg-raised`.
- Abre com a transição curta (`dur-fast`, `ease`), que sai com movimento reduzido.

## Acessibilidade

A ampliação é anunciada com o nome recebido em `label`, e a imagem atual leva o `alt` dela. Tudo é alcançável por Tab e acionável por Enter ou Espaço.
