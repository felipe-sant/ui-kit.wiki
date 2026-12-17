# MotionToggle

Botão de dois estados que liga e desliga o movimento reduzido da página.

## Quando usar

Deixar a pessoa pedir menos movimento, além do que o sistema já pede. O kit aplica a escolha na raiz da página; guardar a escolha é com quem usa o kit.

## Quando não usar

Para trocar o tema, use o [ThemeToggle](Componente-ThemeToggle). Para o contrato do movimento reduzido, ver [Movimento e estados](Fundamentos-Movimento-e-Estados).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `value` | `"reduced" \| "full" \| "system"` | **Obrigatória.** Escolha atual: reduzido, normal ou sem escolha. O tipo é exportado como `MotionValue` |
| `onChange` | função | **Obrigatória.** Recebe o novo valor, depois de ele ser aplicado na raiz |
| `label` | `string` | **Obrigatória.** Nome do botão (texto visível no formato com texto). Não muda com o estado |
| `variant` | `"icon" \| "labeled"` | `"icon"` (padrão) mostra só o ícone; `"labeled"` mostra ícone e nome |

Nenhum texto vem do kit. Sem uma propriedade obrigatória, ou com um valor fora da lista, a checagem de tipos acusa erro.

## Exemplo

```tsx
import { useEffect, useState } from "react"
import { MotionToggle, type MotionValue } from "@felipe-sant/ui-kit"

const STORAGE_KEY = "movimento"

const readSavedMotion = (): MotionValue => {
    const saved = window.localStorage.getItem(STORAGE_KEY)
    return saved === "reduced" || saved === "full" ? saved : "system"
}

function MotionControl() {
    const [motion, setMotion] = useState<MotionValue>("system")

    useEffect(() => {
        setMotion(readSavedMotion())
    }, [])

    const handleChange = (next: MotionValue) => {
        setMotion(next)
        window.localStorage.setItem(STORAGE_KEY, next)
    }

    return <MotionToggle value={motion} onChange={handleChange} label="Reduzir movimento" />
}
```

O kit não lê nem grava nada em armazenamento. Para a página aplicar a escolha antes de pintar, use o script de exemplo da página do [ThemeToggle](Componente-ThemeToggle), que já cuida do movimento.

## Comportamento

- **Pressionado** quando o `value` é `"reduced"`, ou quando é `"system"` e o sistema pede movimento reduzido. O estado acompanha a troca de preferência do sistema, sem escrever na raiz.
- **Acionar quando não pressionado** escolhe `"reduced"` e põe `data-motion="reduced"` na raiz.
- **Acionar quando pressionado** volta à preferência do sistema (`"system"`, que tira o atributo). Se o próprio sistema pede movimento reduzido, tirar o atributo não mudaria nada e o botão ficaria preso; por isso nesse caso o kit escolhe `"full"` e põe `data-motion="full"`, que vence o sistema.
- Clique, **Enter** e **Espaço** acionam o botão e chamam `onChange` uma vez.
- Ao aparecer, o controle não escreve na raiz. Escreve só quando a pessoa aciona e quando o `value` recebido muda depois.
- Sem a consulta de preferência no navegador, vale movimento normal.
- Importar o kit não acessa a janela ou o documento, e o botão renderiza no servidor.

## Aparência

- Só ícone: botão de `hit-min` com o ícone `motion`. Com ícone e nome: o molde do botão discreto, com `font-size-body-sm`. O ícone e o nome ficam sempre iguais; só o estado pressionado muda. O nome deve descrever a ação, por exemplo "Reduzir movimento".
- Pressionado: borda de `border-width-active` em `text-strong`, fundo `bg-highlight` e texto `text-strong`. Não pressionado: borda de `border-width` em `border-control` e fundo transparente. A espessura da borda é o segundo sinal, além da cor.
- Hover (só onde há ponteiro): `bg-raised`; o pressionado mantém o próprio fundo.
- Foco: anel `focus-ring`. Desabilitado: opacidade reduzida e borda tracejada.
- As trocas de cor usam `dur-fast` e saem com movimento reduzido.
- Alto contraste: borda `ButtonText`; o pressionado usa borda `Highlight` mais grossa.

## Acessibilidade

É um botão com `aria-pressed`, nomeado por `label`. No formato só ícone, o nome é o `aria-label`. O estado não depende só de cor nem de ícone.
