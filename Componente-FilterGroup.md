# FilterGroup

Grupo de botões de filtro que ligam e desligam, com vários ativos ao mesmo tempo.

## Quando usar

Filtrar uma lista por categorias em que a pessoa pode combinar vários filtros ou não escolher nenhum.

## Quando não usar

Quando só uma opção pode valer por vez (use o `RadioChipGroup`) e quando a lista de opções muda o resultado só depois de confirmar num formulário.

## Variações

| Estado | Aparência |
| --- | --- |
| Inativo | Borda `border-control`, fundo transparente, texto `text-body` |
| Ativo | Borda mais grossa (`border-width-active`) em `brand-variant`, fundo `bg-highlight`, texto `text-strong` e ícone de confirmação visível |

O ícone de confirmação ocupa o espaço o tempo todo (invisível nos inativos), então o botão tem a mesma largura ativo ou não e o rótulo não se mexe. O estado ativo nunca é indicado só por cor: a borda mais grossa e o ícone também o mostram, inclusive no modo de cores forçadas.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória.** Nome do grupo, lido pelo leitor de tela |
| `options` | lista de `{ value, label }` | **Obrigatória.** `value` é texto e `label` é o rótulo do botão |
| `value` | lista de `value` | **Obrigatória.** Os filtros ativos. Pode ser vazia |
| `onChange` | `(next) => void` | **Obrigatória.** Recebe a nova lista de ativos |

Quem usa o componente guarda os filtros ativos. A nova lista vem sempre **na ordem das opções**. Um valor ativo que não está entre as opções não aparece e é descartado da próxima lista avisada. Com a lista de opções vazia, o grupo não aparece.

O tipo `Option` (`{ value, label }`) também é exportado pelo pacote.

## Exemplo

```tsx
const [ativos, setAtivos] = useState<string[]>([])

<FilterGroup
    label="Filtrar por área"
    options={[
        { value: "web", label: "Web" },
        { value: "api", label: "API" }
    ]}
    value={ativos}
    onChange={setAtivos}
/>
```

## Aparência

Contêiner flexível que quebra a linha, com `space-2` entre os botões e sem rolagem lateral. Cada botão tem altura mínima `hit-min`, cantos `radius`, fonte `font-body`, tamanho `font-size-body-sm`, peso 500 e espaço interno `space-2` e `space-4`. A passagem do ponteiro só vale em telas com ponteiro (fundo `bg-raised`). As cores mudam com a duração rápida e a transição some com o movimento reduzido. Classes: `uk-filter-group`, `uk-filter-group__button` e `uk-filter-group__check`.

## Acessibilidade

- É um grupo com nome (`role="group"` e `aria-label`) com botões nativos, e cada um diz se está ativo com `aria-pressed`.
- Funciona só com o teclado: Tab entre os botões e Enter ou Espaço para ligar e desligar.
- O ícone é decorativo (`aria-hidden`).
- O contorno de foco é o do kit.

## Regras de conteúdo

Nenhum texto vem do kit: o nome do grupo e o rótulo de cada opção são obrigatórios e vêm de quem usa. O componente não se defende de texto vazio: sem rótulo, a verificação de acessibilidade acusa botão sem nome.
