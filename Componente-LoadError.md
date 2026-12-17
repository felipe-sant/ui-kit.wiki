# LoadError

Aviso de falha com título, descrição opcional e botão de "tentar de novo".

## Quando usar

Quando uma carga falhou e a pessoa pode pedir nova tentativa.

## Quando não usar

Para estados vazios ou informativos (use o `StateCard`) e para erro de um campo de formulário (use o `TextField`).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `title` | `string` | **Obrigatória.** O que falhou |
| `description` | `string` | Detalhe. Vazio ou só de espaços conta como ausente |
| `retryLabel` | `string` | **Obrigatória.** Texto do botão de nova tentativa |
| `onRetry` | `() => void` | **Obrigatória.** Chamada uma vez por acionamento do botão |
| `announce` | `boolean` | Padrão ligado: o aviso tem `role="alert"`. Desligado, fica sem papel |
| `id` | `string` | Identificador do contêiner |
| `ref` | referência de `div` | Aponta para o contêiner, para levar o foco até ele por código |
| `className` | `string` | Acrescentada ao contêiner, mantendo a classe do kit |

O contêiner tem `tabIndex={-1}`: recebe foco por código, mas fica fora da ordem do Tab.

## Exemplo

```tsx
<LoadError
    title="Não foi possível carregar os projetos"
    description="Verifique a conexão e tente novamente."
    retryLabel="Tentar de novo"
    onRetry={carregarDeNovo}
/>
```

## Aparência

Fundo `danger-surface`, borda de `border-width` em `danger-ink`, cantos `radius` e espaço interno `space-5`. O ícone de alerta (24 px, em `danger-ink`) fica ao lado do texto, que é uma coluna com título (`font-heading`, `text-strong`), descrição (`text-body`) e o `Button` secundário médio. Abaixo de 40rem, o ícone passa para cima do texto e o botão ocupa a largura toda. Em cores forçadas, a borda usa `CanvasText`. Classes: `uk-load-error`, `uk-load-error__icon`, `uk-load-error__text`, `uk-load-error__title`, `uk-load-error__description` e `uk-load-error__retry`.

## Acessibilidade

- Por padrão o aviso é anunciado ao aparecer (`role="alert"`); use `announce={false}` quando ele já estiver na página desde o início.
- O botão é o `Button` do kit: funciona com Enter e Espaço e tem alvo mínimo de toque.
- O ícone é decorativo (`aria-hidden`).
- O estado não depende só de cor: o ícone e o texto dizem o que houve.

## Regras de conteúdo

Nenhum texto vem do kit: título, descrição e texto do botão vêm de quem usa. O componente não se defende de texto do botão vazio: a verificação de acessibilidade acusa botão sem nome.
