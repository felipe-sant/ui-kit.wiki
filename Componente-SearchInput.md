# SearchInput

Campo de busca com lupa e botão de limpar.

## Quando usar

Filtrar ou procurar numa lista digitando um texto.

## Quando não usar

Campos de texto comuns com rótulo visível, dica e erro (use o `TextField`).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | **Obrigatória.** Rótulo lido só pelo leitor de tela |
| `clearLabel` | `string` | **Obrigatória.** Nome do botão de limpar, lido pelo leitor de tela |
| `value` | `string` | **Obrigatória.** O texto digitado, guardado por quem usa |
| `onChange` | `(next: string) => void` | **Obrigatória.** Recebe o texto a cada mudança, exatamente como veio, e `""` ao limpar |
| `onClear` | `() => void` | Avisa a limpeza |
| `placeholder` | `string` | Texto de exemplo dentro do campo |
| `maxLength` | `number` | Limite de caracteres |
| `name`, `id` | `string` | Repassados ao campo. Sem `id`, o kit gera um |

## Botão de limpar

O botão só aparece quando o campo tem texto de verdade. Um texto só com espaços (espaço, tabulação, quebra de linha) conta como vazio: o botão não aparece e os espaços ficam no campo como digitados. Ao limpar, o campo fica vazio, `onChange("")` e `onClear` são chamados e o foco volta para o campo. O botão aparece e some sem mudar a largura do campo nem deslocar o texto.

A tecla Esc segue o comportamento nativo do navegador: o kit não a captura.

## Exemplo

```tsx
const [busca, setBusca] = useState("")

<SearchInput
    label="Buscar projetos"
    clearLabel="Limpar busca"
    placeholder="Buscar projetos"
    value={busca}
    onChange={setBusca}
/>
```

## Aparência

O controle tem a aparência do campo do `TextField` (fundo `bg-page`, borda `border-control`, altura mínima `hit-min`) e ocupa a largura disponível. A lupa (16 px, em `text-weak`) fica à esquerda e o botão de limpar (o `IconButton` com `close`, de 2,75rem) fica à direita, ambos fora do fluxo, com o espaço interno fixo reservado dos dois lados. O botão nativo de limpar do navegador fica escondido. Em cores forçadas, a lupa usa `CanvasText`. Classes: `uk-search-input`, `uk-search-input__control`, `uk-search-input__icon` e `uk-search-input__clear`.

## Acessibilidade

- É um campo de busca (`type="search"`) com o rótulo ligado por um texto só para leitor de tela.
- A ordem do Tab é o campo e, se existir, o botão de limpar.
- A lupa é decorativa (`aria-hidden`) e o contorno de foco é o do kit.

## Regras de conteúdo

Nenhum texto vem do kit: o rótulo, o nome do botão de limpar e o texto de exemplo vêm de quem usa. O componente não se defende de texto vazio: sem rótulo ou sem nome do botão, a verificação de acessibilidade acusa a falta de nome.
