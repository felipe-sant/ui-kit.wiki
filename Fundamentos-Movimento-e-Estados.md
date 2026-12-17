# Fundamentos: movimento e estados

## Movimento

Curto e discreto. Sem bounce, sem entrada em escala e sem parallax.

| Valor | Onde aparece |
| --- | --- |
| Easing `cubic-bezier(0.2, 0, 0.2, 1)` | Padrão do sistema (`--ease`) |
| 120ms | Cor, borda, fundo e escala de clique nos componentes (`--dur-fast`) |
| 180ms | Transições de duração média (`--dur-base`) |
| 320ms | Transições lentas (`--dur-slow`) |
| 150ms | Troca de página (`--dur-page`) |
| 60ms | Atraso entre itens que entram em sequência (`--stagger`) |
| 700ms | Uma volta do spinner (`--dur-spin`) |
| 1,4s | Um ciclo do brilho do skeleton (`--dur-shimmer`) |
| `scale(0.97)` | Efeito de clique no botão (`--press-scale`) |

Todos esses valores são tokens no `tokens.css`. A duração do letreiro (22s) não é token do kit: fica no portfólio.

```css
.cartao {
    transition: background-color var(--dur-fast) var(--ease);
}

.cartao:active {
    transform: scale(var(--press-scale));
}

.lista-item {
    animation-delay: calc(var(--stagger) * var(--indice));
}
```

### Movimento reduzido

O movimento reduzido tem duas vias, no mesmo modelo do tema:

- Com `data-motion="reduced"` na raiz da página, o movimento é reduzido, mesmo que o sistema não peça.
- Sem o atributo `data-motion`, vale a preferência do sistema (`prefers-reduced-motion`).
- Com o atributo em outro valor (por exemplo `"full"`), a escolha da página manda: as animações continuam mesmo que o sistema peça menos movimento.

O [MotionToggle](Componente-MotionToggle) é o controle que escreve esse atributo. O atributo é contrato do kit. Quando o movimento é reduzido, o giro do `Spinner` e o brilho do `Skeleton` param, e `Button` e `IconButton` perdem as transições e o encolher ao clicar.

#### Valores reduzidos nos tokens

O próprio `tokens.css` troca os valores quando o movimento é reduzido, pelas duas vias acima:

| Token | Normal | Reduzido |
| --- | --- | --- |
| `--dur-fast`, `--dur-base`, `--dur-slow`, `--dur-page`, `--dur-shimmer`, `--dur-spin`, `--stagger` | 120ms, 180ms, 320ms, 150ms, 1,4s, 700ms, 60ms | `0ms` |
| `--press-scale` | `0.97` | `1` |
| `--ease` | `cubic-bezier(0.2, 0, 0.2, 1)` | não muda |

Quem usa os tokens de duração, de atraso e de escala ganha o movimento reduzido sem escrever regra própria.

```html
<html data-motion="reduced">
```

## Estados

| Estado | Tratamento |
| --- | --- |
| Foco | `:focus-visible`: contorno com a espessura de `border-width-active` (2px) em `focus-ring`, afastamento de `focus-offset` (2px). Vale para todo controle |
| Hover em card | `translateY(-3px)` |
| Hover em botão primário | Troca para o degradê vertical de `brand-hover-start` a `brand-hover-end`, com texto em `brand-ink` |
| Hover em botão secundário | Fundo `bg-raised` e texto `text-strong`; a borda segue em `border-control`, igual ao repouso |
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
