# SkeletonSwap

Mostra só um de três conteúdos: o esqueleto enquanto carrega, o erro ou os dados.

## Quando usar

Trocar o [Skeleton](Componente-Skeleton) pelo resultado de uma carga, sem sobrepor um ao outro.

## Quando não usar

Quando precisa de título e dica em volta da troca: ponha o componente dentro de uma [Section](Componente-Section).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `status` | `loading`, `error` ou `ready` | **Obrigatória.** Os três valores são exclusivos |
| `skeleton` | conteúdo | **Obrigatória.** Mostrado enquanto carrega |
| `error` | conteúdo | **Obrigatória.** Mostrado no erro. Não há erro padrão |
| `children` | conteúdo | **Obrigatória.** Os dados |
| `loadingLabel` | `string` | Texto lido pelo leitor de tela enquanto carrega. Vazio ou só de espaços conta como ausente |

Nenhum texto vem do kit.

## Exemplo

```tsx
<SkeletonSwap
    status={status}
    loadingLabel="Carregando projetos"
    skeleton={<Skeleton shape="card" />}
    error={<p>Não foi possível carregar.</p>}
>
    <ProjectsList />
</SkeletonSwap>
```

## Comportamento

- Carregando mostra só o esqueleto; com erro, só o conteúdo de erro; com dados, só os dados.
- Voltar a carregar mostra o esqueleto de novo.
- O esqueleto que sai é removido na hora: nunca fica por cima dos dados nem no alcance do leitor de tela.
- **Aviso.** Com `loadingLabel`, uma região `role="status"` só para leitor de tela anuncia o carregamento. A falha é anunciada pelo conteúdo de erro de quem usa (por exemplo, com `role="alert"`), e a chegada dos dados não é anunciada.
- Importar o kit não acessa a janela, e o componente sai do servidor em qualquer um dos três estados.

## Aparência

Sem sobreposição: o conteúdo novo ocupa o lugar do esqueleto. Ao chegar os dados ou o erro, a entrada é um esmaecimento só de opacidade, em `dur-fast` com a curva `ease`, imediato com movimento reduzido (pedido pelo sistema ou pela página).

## Acessibilidade

Só um conteúdo existe por vez, então o leitor de tela nunca lê o esqueleto junto com os dados. O foco não é movido pelo componente.
