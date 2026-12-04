# TextField

Campo de texto com rótulo, dica e mensagem de erro.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória** |
| `hint` | `string` | Texto de ajuda abaixo do campo |
| `error` | `string` | Mensagem de erro |
| `multiline` | `boolean` | Vira `textarea` |
| `rows` | `number` | Linhas do `textarea`. Sem ele, vale 4. O mínimo é 1. Ver [Decisões de comportamento](#decisões-de-comportamento) |
| `required` | `boolean` | Mostra o asterisco e avisa o leitor de tela. **Não liga a validação do navegador**. Ver [Decisões de comportamento](#decisões-de-comportamento) |
| `reserveMessageSpace` | `boolean` | Reserva a linha da mensagem para o campo não crescer |
| `focusOnError` | `boolean` | Leva o foco ao campo quando o erro aparece. Ver abaixo |
| `announceError` | `boolean` | Anuncia o erro com `role="alert"`. Sem ele, vale verdadeiro |
| `describedBy` | `string` | Ids extras que descrevem o campo, somados à mensagem |
| `labelAddon` | conteúdo | Algo ao lado do rótulo |
| `inputRef` | referência (objeto ou função) | Aponta para o campo (`input` ou `textarea`). Ver [Decisões de comportamento](#decisões-de-comportamento) |
| `type`, `name`, `value`, `defaultValue`, `placeholder`, `maxLength`, `autoComplete`, `inputMode`, `disabled`, `onChange`, `onBlur` | | Repassados ao campo. `type` vale `"text"` por padrão |

## Exemplo

```tsx
<TextField
  label="E-mail"
  type="email"
  name="email"
  required
  hint="Respondo em até dois dias úteis"
  error={emailError}
  reserveMessageSpace
/>
```

## Aparência

- Rótulo em mono caixa alta, `text-label`.
- Borda de 1px em **`border-control`**, nunca `border-subtle` (precisa de 3:1 de contraste).
- Fundo `bg-page`, texto `text-strong`, altura mínima `hit-min`.
- Erro: borda e mensagem em `danger-ink`, com ícone.
- Erro no alto contraste: a borda passa a 2px (`border-width-active`) na cor de destaque do sistema (`Highlight`). O espaço interno diminui na mesma medida, então o campo não muda de tamanho nem o texto pula quando o erro aparece ou some.
- Desabilitado: opacidade 0.5.

## Acessibilidade

- O erro tem `role="alert"` (a menos que `announceError` seja falso) e o campo recebe `aria-invalid`.
- Dica e erro descrevem o campo (`aria-describedby`). Com erro, a dica não aparece. Dica ou erro vazios contam como ausentes.
- O asterisco de obrigatório é desenhado por CSS e fica **fora** do nome acessível.
- Foco com contorno de 2px em `focus-ring`.

## Foco no erro

`focusOnError` vem **desligado**. Ligado, o foco vai ao campo **só quando o erro passa de vazio para preenchido**. O foco **não** muda quando:

- o campo já nasce com erro;
- o texto do erro troca de um para outro, mesmo depois de ter focado o primeiro;
- a opção é ligada com um erro que já estava presente;
- o erro fica vazio;
- o mesmo erro é renderizado de novo.

A regra do portfólio continua valendo: use no primeiro campo inválido do envio, **nunca** na validação por `blur`, que prenderia o foco.

## Decisões de comportamento

Três pontos que surpreendiam quem usa o componente, e o que ficou decidido para cada um (issue #26):

- **Número de linhas (corrigido).** O navegador trata zero linhas como 2, o que enganava. Agora `rows` tem mínimo de 1: zero e números negativos viram 1. Decimais usam só a parte inteira (2,5 vira 2), sem arredondar para cima. Por isso 0,5 vira 1: a parte inteira é 0 e o mínimo de 1 se aplica. Um valor que não é número de verdade, ou é infinito, volta ao padrão de 4. O padrão de 4 linhas não mudou, e o campo de uma linha continua sem `rows`.
- **Referência ao campo (corrigido).** `inputRef` aceita os dois formatos do React: um objeto (`useRef`, `createRef`) ou uma função. A função recebe o `input` ou a `textarea` quando o campo aparece (e a nova `textarea` se o campo trocar para várias linhas) e é avisada com `null` quando ele sai da tela. Se ela devolver uma função de limpeza, essa função roda no lugar desse aviso. O foco no erro funciona com os dois formatos.
- **Campo obrigatório (mantido de propósito).** `required` mostra o asterisco e marca o campo como obrigatório para o leitor de tela (`aria-required`), mas **não** coloca o atributo `required` do navegador. Por isso o navegador não bloqueia o envio nem mostra a mensagem própria dele. Foi decidido assim: validar o formulário e mostrar o `error` é responsabilidade de quem usa o kit.

## Reserva de espaço

Use `reserveMessageSpace` quando o campo pode exibir aviso. A linha da mensagem existe sempre, vazia até a mensagem aparecer, e a página não se desloca.
