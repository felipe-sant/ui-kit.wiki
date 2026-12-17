# Section

Bloco de página com título visível, no nível escolhido, e dica opcional.

## Quando usar

Dividir uma página em partes com nome, cada uma com o próprio título.

## Quando não usar

Agrupar itens que não precisam de título, ou como contêiner genérico de layout.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `headingId` | `string` | **Obrigatória.** Id do título, que liga o título à seção |
| `title` | `string` | **Obrigatória.** Título visível e nome da seção para o leitor de tela |
| `headingLevel` | `2`, `3`, `4`, `5` ou `6` | **Obrigatória.** Sem padrão. A checagem de tipos recusa outro valor |
| `hint` | `string` | Dica abaixo do título. Vazia ou só de espaços conta como ausente |
| `children` | conteúdo | **Obrigatória.** Conteúdo da seção |

Nenhum texto vem do kit: título e dica chegam por propriedade.

## Exemplo

```tsx
<Section headingId="projetos" title="Projetos" headingLevel={2} hint="Os mais recentes">
    <ProjectsList />
</Section>
```

## Comportamento

- O título tem o nível pedido e o id recebido, e o leitor de tela anuncia a seção como região com o título como nome.
- Duas seções na mesma página têm cada uma o próprio título como nome.
- O título pode receber foco por código (por exemplo, `document.getElementById("projetos")?.focus()`), mas não entra na ordem do Tab.
- Ficam de fora: tom do título, largura máxima por propriedade e entrada ao rolar embutida. Para a entrada, envolva o conteúdo com a [Reveal](Componente-Reveal).

## Aparência

- Contêiner com largura máxima `container-max`, centralizado, com `pad-page` dos lados.
- Seções seguidas ficam separadas por `space-12`.
- Título em `font-heading` e `text-strong`, sem margem própria, com o tamanho e a altura de linha de `h2`, `h3` ou `h4` (os níveis 5 e 6 usam os de `h4`). Palavras longas quebram linha.
- Espaço de `space-6` entre o título e o conteúdo. A dica fica logo abaixo do título, em tamanho menor.

## Acessibilidade

Elemento `section` nomeado pelo título (`aria-labelledby`). O título tem `tabindex="-1"`: recebe foco por código e fica fora do Tab. Escolha o nível sem pular níveis na página.
