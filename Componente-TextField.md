# TextField

Campo de texto com rótulo, dica e mensagem de erro.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória** |
| `hint` | `string` | Texto de ajuda abaixo do campo |
| `error` | `string` | Mensagem de erro |
| `multiline` | `boolean` | Vira `textarea` |
| `rows` | `number` | Linhas do `textarea`. Sem ele, vale 4 |
| `required` | `boolean` | Mostra o asterisco |
| `reserveMessageSpace` | `boolean` | Reserva a linha da mensagem para o campo não crescer |
| `focusOnError` | `boolean` | Leva o foco ao campo quando o erro aparece. Ver abaixo |
| `announceError` | `boolean` | Anuncia o erro com `role="alert"`. Sem ele, vale verdadeiro |
| `describedBy` | `string` | Ids extras que descrevem o campo, somados à mensagem |
| `labelAddon` | conteúdo | Algo ao lado do rótulo |
| `inputRef` | referência | Aponta para o campo (`input` ou `textarea`) |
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

## Reserva de espaço

Use `reserveMessageSpace` quando o campo pode exibir aviso. A linha da mensagem existe sempre, vazia até a mensagem aparecer, e a página não se desloca.
