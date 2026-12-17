# ThemeToggle

Controle de tema com três opções de escolha única: claro, escuro e sistema.

## Quando usar

Deixar a pessoa escolher o tema da página. O kit aplica a escolha na raiz da página; guardar a escolha é com quem usa o kit.

## Quando não usar

Para alternar movimento reduzido, use o [MotionToggle](Componente-MotionToggle). Para trocar o tema só por código, sem controle na tela, escreva o atributo `data-theme` na raiz direto: o contrato está em [Temas e ícones](Fundamentos-Temas-e-Icones).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `value` | `"light" \| "dark" \| "system"` | **Obrigatória.** Escolha atual. O tipo é exportado como `ThemeValue` |
| `onChange` | função | **Obrigatória.** Recebe o novo valor, depois de ele ser aplicado na raiz |
| `label` | `string` | **Obrigatória.** Nome do grupo para o leitor de tela |
| `lightLabel` | `string` | **Obrigatória.** Nome da opção clara |
| `darkLabel` | `string` | **Obrigatória.** Nome da opção escura |
| `systemLabel` | `string` | **Obrigatória.** Nome da opção do sistema |
| `variant` | `"icon" \| "labeled"` | `"icon"` (padrão) mostra só o ícone; `"labeled"` mostra ícone e nome |

Nenhum texto vem do kit. Sem uma propriedade obrigatória, ou com um valor fora da lista, a checagem de tipos acusa erro.

## Exemplo

```tsx
import { useEffect, useState } from "react"
import { ThemeToggle, type ThemeValue } from "@felipe-sant/ui-kit"

const STORAGE_KEY = "tema"

const readSavedTheme = (): ThemeValue => {
    const saved = window.localStorage.getItem(STORAGE_KEY)
    return saved === "light" || saved === "dark" ? saved : "system"
}

function ThemeControl() {
    const [theme, setTheme] = useState<ThemeValue>("system")

    useEffect(() => {
        setTheme(readSavedTheme())
    }, [])

    const handleChange = (next: ThemeValue) => {
        setTheme(next)
        window.localStorage.setItem(STORAGE_KEY, next)
    }

    return (
        <ThemeToggle
            value={theme}
            onChange={handleChange}
            label="Tema"
            lightLabel="Claro"
            darkLabel="Escuro"
            systemLabel="Sistema"
        />
    )
}
```

O kit não lê nem grava nada em armazenamento. No exemplo, o valor começa em `"system"` (o mesmo que o servidor desenha) e passa para o valor guardado depois que a página aparece, para a primeira renderização no navegador ser igual à do servidor.

### Sem piscar o tema errado

O controle só escreve na raiz quando a pessoa escolhe e quando o `value` recebido muda depois de ele aparecer. Ao aparecer, ele não escreve nada. Por isso a página pode aplicar o tema antes de pintar, com um script pequeno no `<head>`, e o controle não desfaz o que o script fez. O script abaixo é um exemplo (não faz parte do kit) e lê a mesma chave do exemplo acima; escolher sistema não põe atributo nenhum:

```html
<script>
    (function () {
        try {
            var theme = window.localStorage.getItem("tema")
            if (theme === "light" || theme === "dark") {
                document.documentElement.setAttribute("data-theme", theme)
            }
            var motion = window.localStorage.getItem("movimento")
            if (motion === "reduced" || motion === "full") {
                document.documentElement.setAttribute("data-motion", motion)
            }
        } catch (error) {}
    })()
</script>
```

A segunda metade do script serve ao [MotionToggle](Componente-MotionToggle), que guarda a escolha com a chave `movimento`.

### O que fica com quem usa o kit

Atualizar a cor da barra do navegador (`<meta name="theme-color">`) e sincronizar a escolha entre abas (evento `storage`) ficam fora do kit. Faça isso dentro do `onChange` e de um ouvinte do `storage` na própria página.

## Comportamento

- **Escolha única:** exatamente uma opção fica selecionada, a do `value`.
- **Clique** em uma opção, ou **Enter** e **Espaço** com o foco nela, escolhe a opção: o kit aplica na raiz e chama `onChange` uma vez.
- **Teclado:** o grupo é uma única parada do Tab (a opção selecionada). **Setas para a direita e para baixo** vão à opção seguinte e a escolhem; **para a esquerda e para cima**, à anterior; há volta nas pontas. **Home** e **End** vão à primeira e à última e as escolhem.
- Escolher a opção que já está selecionada não chama `onChange` nem mexe na raiz.
- **Claro** e **escuro** põem `data-theme="light"` ou `data-theme="dark"` na raiz. **Sistema** tira o atributo, e vale a preferência do sistema.
- Com sistema selecionado, a troca de preferência do sistema não muda a seleção nem escreve na raiz: a página já mostra o tema do sistema. O controle não indica qual tema o sistema está usando.
- Importar o kit não acessa a janela ou o documento, e o controle renderiza no servidor.

## Aparência

- Só ícone: três botões de `hit-min` lado a lado, separados por `space-2`, com `sun`, `moon` e `settings` (sistema). Com ícone e nome: o mesmo molde do botão discreto, com `font-size-body-sm`, e no celular o grupo ocupa a largura toda e quebra linha se não couber.
- Selecionado: borda de `border-width-active` em `text-strong`, fundo `bg-highlight` e texto `text-strong`. Não selecionado: borda de `border-width` em `border-control` e fundo transparente. A espessura da borda é o segundo sinal, além da cor.
- Hover (só onde há ponteiro): `bg-raised`; o selecionado mantém o próprio fundo.
- Foco: anel `focus-ring`. Desabilitado: opacidade reduzida e borda tracejada.
- As trocas de cor usam `dur-fast` e saem com movimento reduzido.
- Alto contraste: borda `ButtonText`; o selecionado usa borda `Highlight` mais grossa.

## Acessibilidade

O grupo tem `role="radiogroup"`, nomeado por `label`, e cada opção tem `role="radio"` com `aria-checked`. No formato só ícone, o nome da opção é o `aria-label`. O estado não depende só de cor nem de ícone.
