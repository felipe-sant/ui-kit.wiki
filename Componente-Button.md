# Button

Botão de ação.

## Quando usar

- `primary` (degradê âmbar, texto `brand-ink`): a ação principal da tela. **Uma por bloco.**
- `secondary` (borda `border-strong`): as demais ações.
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
| `type` | `"button"` \| `"submit"` \| `"reset"` | |
| `disabled` | `boolean` | Opacidade 0.5, sem trocar a cor |
| `onClick` | função | |
| `children` | conteúdo | O rótulo |

Os valores padrão não estão declarados no arquivo de tipos; confira no código antes de documentar como regra.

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

- **Hover (primário):** escurece o degradê (`brightness` 0.94 no claro, 0.82 no escuro).
- **Hover (secundário):** fundo `bg-raised`, borda `border-control`, texto `text-strong`.
- **Clique:** `scale(0.97)`.
- **Foco:** contorno de 2px em `focus-ring`.
- **Carregando:** spinner, `aria-busy`, cliques ignorados. O botão `aria-disabled` usa cursor `progress`.

## Acessibilidade

- Altura mínima `hit-min`.
- Carregando leva `aria-busy`.
- O rótulo é obrigatório e é texto.

## Conteúdo

Verbo no infinitivo mais objeto. Nunca "Clique aqui" nem "Saiba mais". Ver [Conteúdo e voz](Conteudo-e-Voz).
