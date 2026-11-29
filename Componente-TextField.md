# TextField

Campo de texto com rótulo, dica e mensagem de erro.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória** |
| `hint` | `string` | Texto de ajuda abaixo do campo |
| `error` | `string` | Mensagem de erro |
| `multiline` | `boolean` | Vira `textarea` |
| `rows` | `number` | Linhas do `textarea` |
| `required` | `boolean` | Mostra o asterisco |
| `reserveMessageSpace` | `boolean` | Reserva a linha da mensagem para o campo não crescer |
| `type`, `name`, `value`, `defaultValue`, `placeholder`, `maxLength`, `disabled`, `onChange`, `onBlur` | | Repassados ao campo |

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

- O erro tem `role="alert"` e o campo recebe `aria-invalid`.
- O asterisco de obrigatório é desenhado por CSS e fica **fora** do nome acessível.
- Foco com contorno de 2px em `focus-ring`.

## O que esta versão não tem

O portfólio tem a propriedade `focusOnError`, que leva o foco ao primeiro campo inválido no envio. O kit **não traz**. Quem consome precisa fazer isso por conta própria até a propriedade ser portada. A regra do portfólio: só no primeiro campo inválido do envio, **nunca** na validação por `blur`, que prenderia o foco.

## Reserva de espaço

Use `reserveMessageSpace` quando o campo pode exibir aviso. A linha da mensagem existe sempre, vazia até a mensagem aparecer, e a página não se desloca.
