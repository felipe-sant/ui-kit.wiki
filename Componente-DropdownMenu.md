# DropdownMenu

Botão que abre uma lista de ações, anunciada como menu.

## Quando usar

Reunir ações relacionadas atrás de um único botão: opções de uma conta, ações de um item.

## Quando não usar

Navegação do site e escolha de um valor de formulário. É uma lista de ações, não um campo de seleção.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória.** Nome do botão; sem ícone, também é o texto visível |
| `icon` | `IconName` | Com ele, o botão mostra só o ícone, com `label` como nome |
| `items` | lista | **Obrigatória.** Cada opção tem `id` e `label` |
| `onSelect` | função | **Obrigatória.** Recebe o `id` da opção escolhida |

Nenhum texto vem do kit. Sem `label`, `items` ou `onSelect`, ou com opção sem `id` ou `label`, a checagem de tipos acusa erro.

## Exemplo

```tsx
<DropdownMenu
    label="Ações"
    items={[
        { id: "edit", label: "Editar" },
        { id: "delete", label: "Excluir" }
    ]}
    onSelect={handleSelect}
/>
```

## Comportamento

- **Abrir:** clique, Enter ou Espaço no botão abre o menu e leva o foco à primeira opção. Acionar de novo fecha.
- **Setas para cima e para baixo** andam entre as opções, com volta nas pontas. **Home** e **End** vão à primeira e à última.
- **Escolher** uma opção (clique, Enter ou Espaço) chama `onSelect` com o `id`, fecha o menu e devolve o foco ao botão.
- **Esc** fecha o menu e devolve o foco ao botão. Dentro de um [Modal](Componente-Modal), fecha só o menu.
- **Tab para fora**, **clique fora** ou o foco saindo da página fecham o menu sem escolher nada. O Shift+Tab da primeira opção volta ao botão e o menu continua aberto, porque o foco ainda está dentro do conjunto.
- **Mouse:** com o menu aberto, apertar o botão do mouse nas opções, no painel ou no botão não tira o foco do menu, para o clique escolher a opção ou fechar o menu sem fechá-lo antes. Isso foi pensado para o Safari e o Firefox do Mac, onde clicar num botão não dá foco a ele, mas **não foi verificado nesses navegadores**; só no Chrome.
- **Rolagem:** o menu não trava a rolagem da página.
- **Lista vazia:** abre um painel sem opções, sem tratamento especial.
- Importar o kit não acessa a janela, e o menu fechado renderiza no servidor.

## Aparência

- Sem ícone, o botão é um `Button` secundário com o texto e `chevronDown` no fim; com ícone, é um `IconButton`.
- Painel abaixo do botão com fundo `bg-raised`, borda `border-subtle`, cantos `radius` e sombra `shadow-modal`; no celular cabe na largura da tela.
- Cada opção tem altura mínima de `hit-min`, hover com `bg-placeholder` só onde há ponteiro e anel `focus-ring` no foco.
- Abre com a transição curta (`dur-fast`, `ease`), que sai com movimento reduzido.

## Acessibilidade

O botão informa `aria-expanded` e `aria-haspopup="menu"`. A lista tem `role="menu"`, nomeada pelo botão, e cada opção tem `role="menuitem"`. Fechado, as opções ficam fora da tela e do alcance do Tab.
