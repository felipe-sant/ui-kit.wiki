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

No arquivo de tokens do repositório os tamanhos estão em `rem`. Os três maiores usam `clamp()`: `display` vale `clamp(2.5rem, 6vw, 3.5rem)`, `h1` vale `clamp(1.875rem, 4vw, 2.5rem)` e `h2` vale `clamp(1.5rem, 3vw, 1.75rem)`. A tabela abaixo mostra o equivalente em pixels, com base de 16px.

Base de 16px, razão em torno de 1,25. Os três maiores são fluidos por `clamp()`, só pela largura da tela: ficam no mínimo até certa largura, crescem em linha reta e param no máximo.

| Estilo | Chega ao mínimo até | Chega ao máximo a partir de |
| --- | --- | --- |
| `display` | 667px (40px) | 933px (56px) |
| `h1` | 750px (30px) | 1000px (40px) |
| `h2` | 800px (24px) | 933px (28px) |

O mínimo e o máximo são em `rem`, então acompanham o tamanho de fonte escolhido no navegador.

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
| `chip` | mono | 12px | 1,5 | 500 | 0,08em | Chip de tecnologia |

## Escala de texto

Além dos papéis de texto, o kit tem tokens soltos, para quem precisa de um peso, de um espaçamento ou de uma altura de linha sem escolher um papel:

| Token | Valor | Uso |
| --- | --- | --- |
| `font-weight-regular` | 400 | Peso de texto corrido |
| `font-weight-medium` | 500 | Peso de rótulos e controles |
| `font-weight-semibold` | 600 | Peso de botões e destaques |
| `font-weight-bold` | 700 | Peso de títulos |
| `letter-spacing-wide` | 0,1em | Espaçamento largo de rótulos em caixa alta |
| `line-height-tight` | 1,5 | Altura de linha de textos compactos |

Os papéis de texto mantêm os próprios pesos, espaçamentos e alturas de linha (por exemplo, o `label` continua com 0,08em). O peso 600 que o botão, o link de pular e a tabela do Markdown escrevem direto não mudou.

Dois valores do portfólio não entraram como token: o peso 800 solto (os títulos de destaque usam o peso do `display`) e o fundo do rodapé (só o rodapé do portfólio o usa, por isso fica lá). O que entrou tem mais de um uso no portfólio: o peso 600, o espaçamento largo e a altura de linha de 1,5.

## Regras de uso

- Letter-spacing **negativo** nos títulos grandes (fontes grandes parecem mais soltas) e **positivo** nos rótulos em mono (caixa alta pede ar).
- Parágrafo limitado a **34rem** e com `text-wrap: pretty`, para linhas de leitura confortável sem linha final órfã.
- Caixa alta **só** em rótulo de seção e de campo, e sempre em mono.
- Tecnologia mantém a grafia oficial: `TypeScript`, não `TYPESCRIPT`.

## O que aprender daqui

A escala segue uma razão fixa, em vez de tamanhos escolhidos um a um. Isso faz o conjunto parecer uma família. Material 3 e a Apple resolvem o mesmo problema com **papéis de texto** (display, headline, title, body, label, no Material; large title, headline, body, caption, na Apple), e não com números. O kit já faz isso: `h3` e `caption` são papéis, e o tamanho é consequência. Detalhes em [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).
