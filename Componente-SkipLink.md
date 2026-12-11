# SkipLink

Link "pular para o conteúdo": fica escondido e aparece quando recebe o foco do teclado.

## Quando usar

Páginas com cabeçalho ou menu antes do conteúdo principal. Deve ser o primeiro item focável da página.

## Quando não usar

Páginas curtas, sem blocos repetidos antes do conteúdo.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `targetId` | `string` | **Obrigatória.** O `id` do elemento de destino, sem o `#` |
| `children` | `ReactNode` | **Obrigatória.** O texto do link, vindo de quem usa o kit |
| `inert` | `boolean` | Desliga o link, por exemplo enquanto um diálogo está aberto |

Não há texto padrão em nenhum idioma. Texto vazio ou só de espaços não é defendido pelo componente, e a checagem de acessibilidade acusa o link sem nome.

## Exemplo

```tsx
<SkipLink targetId="conteudo">Pular para o conteúdo</SkipLink>
<main id="conteudo" tabIndex={-1}>...</main>
```

## Aparência

- Sem foco, sai da vista por recorte, com as mesmas regras de `uk-visually-hidden`.
- Com foco, fica fixo no canto superior esquerdo, afastado da borda por `space-4`, com o visual do botão principal (degradê da marca e `brand-ink`), sem sublinhado e com o anel de foco do kit.
- Em cores forçadas, ganha borda de 1 pixel em `ButtonText`.
- Classe: `uk-skip-link`.

## Acessibilidade

O destino precisa existir na página. Para o foco seguir de fato até ele, dê ao destino `tabIndex={-1}`.
