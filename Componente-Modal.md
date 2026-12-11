# Modal

Diálogo que abre sobre a página, prende o foco e se fecha pelo teclado ou pelo clique no fundo.

## Quando usar

Uma decisão ou uma tarefa curta que precisa da atenção inteira da pessoa: confirmar, preencher poucos campos, mostrar um detalhe.

## Quando não usar

Aviso que não exige resposta (use uma mensagem na própria página) e conteúdo longo que merece uma página.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `open` | `boolean` | **Obrigatória.** Quem usa o kit controla se está aberto |
| `onClose` | função | **Obrigatória.** Chamada no Esc, no clique no fundo e no botão de fechar |
| `title` | `string` | **Obrigatória.** Título visível e nome do diálogo para o leitor de tela |
| `closeLabel` | `string` | **Obrigatória.** Rótulo do botão de fechar |
| `children` | conteúdo | **Obrigatória.** Corpo do diálogo |
| `footer` | conteúdo | Área de ações no rodapé |

Nenhum texto vem do kit: título e rótulo do botão de fechar chegam sempre por propriedade. Sem `title`, `closeLabel`, `open` ou `onClose`, a checagem de tipos acusa erro.

## Exemplo

```tsx
<Modal
    open={isOpen}
    onClose={() => setIsOpen(false)}
    title="Excluir projeto"
    closeLabel="Fechar"
    footer={<Button onClick={confirm}>Excluir</Button>}
>
    Esta ação não pode ser desfeita.
</Modal>
```

## Comportamento

- **Foco preso.** Tab e Shift+Tab só circulam dentro do diálogo; no último vai ao primeiro e vice-versa.
- **Foco inicial** no título. Ao fechar, o foco volta ao elemento que o tinha antes, se ele ainda estiver na página.
- **Esc** chama `onClose`. Com o diálogo fechado, o Esc não faz nada.
- **Clique no fundo** chama `onClose`; clique dentro da caixa não. Apertar dentro e soltar fora também não fecha (seleção de texto).
- **Resto da página fora do alcance** (inerte) enquanto aberto: sem foco, clique nem leitor de tela. Volta ao estado de antes ao fechar.
- **Rolagem da página travada** enquanto aberto.
- **Empilhamento.** Pode haver um diálogo sobre outro, ou uma [Lightbox](Componente-Lightbox) sobre ele. O Esc fecha só o de cima, e a rolagem só volta quando o último fecha.
- **Renderização no servidor.** O diálogo marcado como aberto sai fechado do servidor e só aparece depois que a página carrega no navegador. Importar o kit não acessa a janela.

## Aparência

- Fundo `overlay` cobrindo a tela, caixa centralizada.
- Caixa com largura `min(32rem, 100% - 2 * space-4)`, fundo `bg-raised`, borda `border-subtle`, cantos `radius`, sombra `shadow-modal` e espaço interno `space-6`.
- Título em `font-heading`, com o tamanho e a altura de linha do `h3`.
- Botão de fechar no canto superior direito, um `IconButton` com alvo de `hit-min`.
- No celular ocupa a largura da tela menos `space-4` de cada lado e, se passar da altura, rola por dentro.
- Abre com a transição curta (`dur-fast`, `ease`), que sai com movimento reduzido.
- Nesta versão não há tamanho largo nem subtítulo.

## Acessibilidade

`role="dialog"` com `aria-modal="true"`, nomeado pelo título. O botão de fechar é um `IconButton`, com o rótulo recebido como nome.
