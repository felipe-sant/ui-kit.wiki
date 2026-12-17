# RadioChipGroup

Grupo de opções de escolha única em forma de chip, com uma legenda.

## Quando usar

Escolher uma opção entre poucas, como idioma, tipo de assunto ou ordenação, quando os chips combinam mais com a tela que uma lista.

## Quando não usar

Quando vários valores podem valer ao mesmo tempo (use o `FilterGroup`) e quando há muitas opções (use uma lista de seleção).

## Variações

| Modo | Comportamento |
| --- | --- |
| Padrão | Sempre há uma opção marcada. Acionar a opção já marcada não muda nada nem avisa |
| `allowNone` | O grupo pode ficar sem nenhuma marcada. Clicar na opção marcada, ou apertar Espaço nela, desmarca e avisa "sem valor" |

Com `allowNone`, as setas só marcam outra opção: o desmarcar é do clique e do Espaço.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `legend` | `string` | **Obrigatória.** Legenda, lida como nome do grupo |
| `options` | lista de `{ value, label }` | **Obrigatória** |
| `value` | `value` | **Obrigatória** no padrão. Com `allowNone`, pode faltar |
| `onChange` | `(next) => void` | **Obrigatória.** No padrão recebe sempre um valor; com `allowNone`, pode receber "sem valor" (`undefined`) |
| `allowNone` | `boolean` | Permite o grupo sem opção marcada |
| `name` | `string` | Nome do grupo de opções. Sem ele, o kit gera um por grupo, e dois grupos na mesma página não interferem |
| `disabled` | `boolean` | Desliga o grupo inteiro |
| `className` | `string` | Acrescentada ao conjunto, mantendo a classe do kit |

Se o valor recebido não está entre as opções, ou falta no padrão, nenhuma opção aparece marcada: o componente não escolhe sozinho nem avisa mudança, e o Tab entra no grupo pela primeira opção.

O tipo `Option` (`{ value, label }`) é o mesmo do `FilterGroup` e também é exportado pelo pacote.

## Exemplo

```tsx
const [idioma, setIdioma] = useState("pt")

<RadioChipGroup
    legend="Idioma"
    options={[
        { value: "pt", label: "Português" },
        { value: "en", label: "Inglês" }
    ]}
    value={idioma}
    onChange={setIdioma}
/>
```

Para permitir nenhuma opção:

```tsx
const [idioma, setIdioma] = useState<string>()

<RadioChipGroup legend="Idioma" options={opcoes} allowNone value={idioma} onChange={setIdioma} />
```

## Aparência

Parente visual do `FilterGroup`: mesma altura mínima de toque, cantos, fonte e peso. A opção marcada tem borda mais grossa em `brand-variant`, fundo `bg-highlight`, texto `text-strong` e ícone de confirmação, que ocupa o espaço o tempo todo para a largura não mudar. A legenda usa `font-mono`, `font-size-label`, `text-label`, em maiúsculas. Desligado fica com opacidade 0,5, cursor de proibido e borda tracejada, também em cores forçadas. Classes: `uk-radio-chip-group`, `uk-radio-chip-group__legend`, `uk-radio-chip-group__options`, `uk-radio-chip-group__chip`, `uk-radio-chip-group__input`, `uk-radio-chip-group__check` e `uk-radio-chip-group__text`.

## Acessibilidade

- É um `fieldset` com `legend` e uma opção de escolha única nativa por chip (invisível, mas focável, cobrindo o chip).
- Tab entra e sai do grupo com um único Tab, e as setas trocam a opção marcada: é o comportamento do navegador.
- O estado marcado não é só cor: a borda mais grossa e o ícone o mostram, inclusive em cores forçadas.
- O contorno de foco aparece no chip da opção que tem foco.

## Regras de conteúdo

Nenhum texto vem do kit: a legenda e o rótulo de cada opção são obrigatórios e vêm de quem usa. O componente não se defende de texto vazio: sem rótulo, a verificação de acessibilidade acusa opção sem nome.
