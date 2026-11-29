# Fundamentos: movimento e estados

## Movimento

Curto e discreto. Sem bounce, sem entrada em escala e sem parallax.

| Valor | Onde aparece |
| --- | --- |
| Easing `cubic-bezier(0.2, 0, 0.2, 1)` | Padrão do sistema (`--ease`) |
| 120ms | Cor, borda, fundo e escala de clique nos componentes (`--dur-fast`) |
| 180ms e 320ms | Citados no README do design system como durações do sistema |
| 700ms | Uma volta do spinner (`--dur-spin`) |
| 1,4s | Um ciclo do brilho do skeleton (`--dur-shimmer`) |
| `scale(0.97)` | Efeito de clique no botão (`--press-scale`) |

**Atenção:** o arquivo de tokens (`tokens.json`) ainda **não tem seção de movimento**. As durações e o easing existem só no CSS dos componentes e no texto do README. Isso entra no [Roadmap](Roadmap-do-pacote-npm) como decisão aberta.

### Movimento reduzido

Respeitar `prefers-reduced-motion` e **zerar as durações**. O shimmer do skeleton para com movimento reduzido.

## Estados

| Estado | Tratamento |
| --- | --- |
| Foco | `:focus-visible`: contorno de 2px em `focus-ring`, afastamento de 2px. Vale para todo controle |
| Hover em card | `translateY(-3px)` |
| Hover em botão primário | Escurece o degradê com `filter: brightness()`: 0.94 no claro e 0.82 no escuro |
| Hover em botão secundário | Fundo `bg-raised`, borda `border-control` e texto `text-strong` |
| Hover em `IconButton` | Fundo `bg-highlight` |
| Clique | `scale(0.97)` |
| Desabilitado | `opacity: 0.5`, **sem trocar a cor** |
| Carregando uma ação | Spinner dentro do botão, com `aria-busy`; cliques são ignorados |
| Carregando conteúdo | Skeleton com brilho, na **forma** do conteúdo |
| Erro de campo | Borda e mensagem em `danger-ink`, com ícone, `role="alert"` e `aria-invalid` |

Hover só se aplica onde existe ponteiro (`@media (hover: hover)`), para o toque não deixar o botão "preso" em hover.

### Skeleton ou spinner, nunca os dois

- **Skeleton** é para conteúdo que vai aparecer.
- **Spinner** é para uma ação em curso.
- Os dois **nunca** aparecem no mesmo bloco.

## O que aprender daqui

Os sistemas maduros tratam estados como camadas padronizadas. O Material 3 usa *state layers*, com opacidades fixas por estado, sobrepostas à cor do componente. Este kit escolhe regras por componente (escurecer o degradê, trocar a borda). A comparação está em [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).
