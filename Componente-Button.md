# Button

Botão de ação.

## Quando usar

- `primary` (degradê âmbar, texto `brand-ink`): a ação principal da tela. **Uma por bloco.**
- `secondary` (borda `border-control`): as demais ações.
- `ghost`: ação de baixa ênfase.

## Quando não usar

- Não use `primary` como fundo de bloco.
- Para navegar, o portfólio tem `ButtonLink` (ainda não está no kit).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `variant` | `"primary"` \| `"secondary"` \| `"ghost"` | |
| `size` | `"sm"` \| `"md"` \| `"lg"` | |
| `loading` | `boolean` | Mostra o spinner, aplica `aria-busy` e ignora cliques |
| `fullWidth` | `boolean` | Largura de 100% |
| `icon` | `IconName` | Ícone ao lado do rótulo |
| `iconPosition` | `"start"` \| `"end"` | |
| `type` | `"button"` \| `"submit"` \| `"reset"` | Sem ele, vale `"button"` |
| `disabled` | `boolean` | Opacidade 0.5, sem trocar a cor |
| `onClick` | função | |
| `children` | conteúdo | O rótulo. Obrigatório: um `Button` sem texto não passa na checagem de tipos |

Valores padrão: `variant` `"primary"`, `size` `"md"`, `loading` e `fullWidth` falsos, `iconPosition` `"start"`. Os demais atributos de um botão HTML (referência, `aria-*` e outros) também chegam ao botão.

## Exemplo

```tsx
<Button variant="primary" icon="arrowRight" iconPosition="end">
  Ver projetos
</Button>
```

## Tamanhos

| Tamanho | Padding | Fonte | Altura mínima |
| --- | --- | --- | --- |
| `sm` | `space-2` × `space-4` | 14px | `hit-min` |
| `md` | `space-3` × `space-5` | 16px | `hit-min` |
| `lg` | `space-3` × `space-6` | 16px | `space-12` (3rem) |

`ghost` não tem padding lateral.

## Estados

- **Hover (primário):** troca para um degradê vertical (180 graus) próprio, feito dos tokens `brand-hover-start` e `brand-hover-end`, com o texto em `brand-ink`. Não usa mais filtro de brilho.
- **Hover (secundário):** fundo `bg-raised` e texto `text-strong`. A borda não muda: é `border-control` no repouso e no hover.
- **Clique:** `scale(0.97)`. Com movimento reduzido, não encolhe e as transições saem (ver [Movimento e estados](Fundamentos-Movimento-e-Estados)).
- **Foco:** contorno de 2px em `focus-ring`.
- **Carregando:** o spinner ocupa o lugar do ícone (ou a posição dele, se não houver ícone), com `aria-busy` e `aria-disabled`. Cliques são ignorados e o botão continua recebendo foco. O cursor é `progress`.

## Acessibilidade

- Altura mínima `hit-min`.
- Carregando leva `aria-busy` e `aria-disabled`, e o botão não perde o foco.
- O ícone fica fora do nome acessível.
- O rótulo é obrigatório e é texto.

## Conteúdo

Verbo no infinitivo mais objeto. Nunca "Clique aqui" nem "Saiba mais". Ver [Conteúdo e voz](Conteudo-e-Voz).
