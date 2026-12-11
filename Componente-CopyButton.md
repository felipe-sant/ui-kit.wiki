# CopyButton

Botão que copia um texto para a área de transferência e mostra o resultado.

## Quando usar

Copiar e-mail, código, endereço ou qualquer texto curto que a pessoa vá colar em outro lugar.

## Quando não usar

Quando a cópia não é o foco da ação, ou o texto é longo demais para caber no botão.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `text` | `string` | **Obrigatória.** O texto copiado |
| `children` | `ReactNode` | **Obrigatória.** O rótulo inicial |
| `successLabel` | `string` | **Obrigatória.** Rótulo quando a cópia dá certo |
| `failureLabel` | `string` | **Obrigatória.** Rótulo quando o navegador recusa a cópia |
| `variant`, `size` e demais atributos de `Button` | | Sem `variant`, vale `"secondary"`. Não aceita `icon`, `iconPosition` nem `loading` |

Os três textos vêm de quem usa o kit: não há texto padrão em nenhum idioma.

## Exemplo

```tsx
<CopyButton text="oi@exemplo.com" successLabel="Copiado" failureLabel="Não foi possível copiar">
  Copiar e-mail
</CopyButton>
```

## Aparência

| Estado | Ícone | Texto |
| --- | --- | --- |
| Normal | `copy` | Rótulo inicial |
| Sucesso | `check` | `successLabel`, em `success-ink` |
| Falha | `alert` | `failureLabel`, em `danger-ink` |

O resultado dura **2,2 segundos** e o botão volta ao normal. Os três textos ficam empilhados no mesmo lugar, então a largura do botão não muda. Classes: `uk-copy-button--success`, `uk-copy-button--failure`, `uk-copy-button__labels` e `uk-copy-button__label`.

## Acessibilidade

O resultado nunca é indicado só por cor: o ícone e o texto também mudam. O leitor de tela lê só o texto do estado atual (os outros ficam `aria-hidden`), e o resultado é anunciado numa região de status escondida. A área de transferência só é acessada no clique, nunca ao carregar a página.

Limite conhecido: um segundo clique logo em seguida pode não ser anunciado de novo, porque o texto da região não muda.
