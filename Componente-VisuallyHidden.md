# VisuallyHidden

Texto que sai da vista, mas continua disponível para o leitor de tela.

## Quando usar

Informação que só quem usa leitor de tela precisa: um aviso de "abre em nova aba", o anúncio de um resultado, um nome para um controle sem texto visível.

## Quando não usar

Texto que todo mundo deve ler. Esconder texto importante tira a informação de quem enxerga.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `children` | `ReactNode` | **Obrigatória.** O texto escondido, vindo de quem usa o kit |
| `as` | `"span"` \| `"div"` | Sem ele, vale `"span"` |
| `role` | papel ARIA | Opcional. Com `"status"`, vira região de aviso |

O componente não tem texto próprio: todo texto vem por propriedade.

## Exemplo

```tsx
<VisuallyHidden role="status">{message}</VisuallyHidden>
```

## Aparência

Usa a classe `uk-visually-hidden`: o elemento fica com 1 pixel, recortado e sem borda, sem sair do fluxo de leitura. Não usa `display: none` nem `visibility: hidden`, que também esconderiam do leitor de tela. A mesma classe pode ser usada direto no HTML.

## Acessibilidade

O leitor de tela lê o conteúdo normalmente. Uma região com `role="status"` anuncia as mudanças de texto sem tirar o foco de onde a pessoa está.
