# Fundamentos: tipografia

## Famílias

| Token | Família | Uso |
| --- | --- | --- |
| `heading` | Bricolage Grotesque | Títulos. Pesos de 600 a 800 declarados. Peso 700, `display` em 800, com `letter-spacing` negativo |
| `body` | IBM Plex Sans | Corpo, botões e campos. A pilha inclui a reserva `IBM Plex Sans Fallback` |
| `mono` | IBM Plex Mono | Rótulos, chips, datas e valores tabulares |

Cada família tem uma pilha de reserva: `"Bricolage Grotesque", system-ui, sans-serif` e equivalentes. As fontes são **arquivos próprios** (`woff2` na pasta de fontes do kit). Não se carrega de CDN.

### Arquivo de fontes

O `fonts.css` do pacote declara as 7 fontes incluídas (Bricolage Grotesque, IBM Plex Sans 400, 500, 600 e 700, e IBM Plex Mono 400 e 500), todas com `font-display: swap`. Ele também declara a `IBM Plex Sans Fallback`, uma fonte de reserva baseada na Arial, com tamanho e altura ajustados, nos 4 pesos da Plex Sans, para o texto não pular quando a fonte carrega.

```css
@import "@felipe-sant/ui-kit/fonts.css";
```

Licenças: as três famílias são OFL (Open Font License), cujos textos acompanham o design system.

## Escala

No arquivo de tokens do repositório os tamanhos estão em `rem` (por exemplo, `display` vale `3.5rem`). A tabela abaixo mostra o equivalente em pixels, com base de 16px.

Base de 16px, razão em torno de 1,25. Os três maiores são fluidos por `clamp()`.

| Estilo | Família | Tamanho | Linha | Peso | Espaçamento de letras | Uso |
| --- | --- | --- | --- | --- | --- | --- |
| `display` | heading | 56px (fluido 40–56) | 1,02 | 800 | -0,03em | Chamada do Início |
| `h1` | heading | 40px (fluido 30–40) | 1,1 | 700 | -0,025em | Título de página |
| `h2` | heading | 28px (fluido 24–28) | 1,2 | 700 | -0,02em | Título de seção |
| `h3` | heading | 20px | 1,3 | 700 | -0,015em | Título de card |
| `h4` | heading | 16px | 1,4 | 700 | n/a | Título menor |
| `body-lg` | body | 18px | 1,65 | 400 | n/a | Texto de abertura |
| `body` | body | 16px | 1,65 | 400 | n/a | Texto corrido, máximo de 34rem |
| `body-sm` | body | 14px | 1,5 | 400 | n/a | Texto secundário e botões |
| `caption` | body | 13px | 1,5 | 400 | n/a | Legenda |
| `label` | mono | 12px | 1,5 | 500 | 0,08em | Rótulo de seção e de campo, em caixa alta |
| `chip` | mono | 11px | 1,5 | 500 | 0,08em | Chip de tecnologia |

## Regras de uso

- Letter-spacing **negativo** nos títulos grandes (fontes grandes parecem mais soltas) e **positivo** nos rótulos em mono (caixa alta pede ar).
- Parágrafo limitado a **34rem** e com `text-wrap: pretty`, para linhas de leitura confortável sem linha final órfã.
- Caixa alta **só** em rótulo de seção e de campo, e sempre em mono.
- Tecnologia mantém a grafia oficial: `TypeScript`, não `TYPESCRIPT`.

## O que aprender daqui

A escala segue uma razão fixa, em vez de tamanhos escolhidos um a um. Isso faz o conjunto parecer uma família. Material 3 e a Apple resolvem o mesmo problema com **papéis de texto** (display, headline, title, body, label, no Material; large title, headline, body, caption, na Apple), e não com números. O kit já faz isso: `h3` e `caption` são papéis, e o tamanho é consequência. Detalhes em [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).
