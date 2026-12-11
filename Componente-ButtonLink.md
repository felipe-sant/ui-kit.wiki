# ButtonLink

Link com a aparência de um `Button`. Leva a outro lugar, em vez de executar uma ação.

## Quando usar

Navegação que merece destaque de botão: "Ver projeto", "Baixar currículo", um link externo importante.

## Quando não usar

Ação que não navega (use `Button`) e links no meio de um texto (use um link comum).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `href` | `string` | **Obrigatória** |
| `children` | `ReactNode` | **Obrigatória.** O texto do link |
| `variant` | `"primary"` \| `"secondary"` \| `"ghost"` | Sem ele, vale `"primary"` |
| `size` | `"sm"` \| `"md"` \| `"lg"` | Sem ele, vale `"md"` |
| `external` | `boolean` | Abre em nova aba, com `rel="noopener noreferrer"` |
| `externalNotice` | `string` | Aviso de nova aba, só para leitor de tela. Sem ele, nenhum aviso é criado |
| `linkComponent` | componente | Componente de link do roteador, usado no lugar do `<a>` |

Os demais atributos de um `<a>` chegam ao elemento. Não há texto padrão: o aviso de nova aba vem por `externalNotice`. O link não tem estado desabilitado.

## Exemplo

```tsx
<ButtonLink href="/projetos" variant="secondary">Ver projetos</ButtonLink>

<ButtonLink href="https://exemplo.com" external externalNotice="(abre em nova aba)">
  Site
</ButtonLink>
```

### Com o link do roteador

O componente passado em `linkComponent` precisa aceitar `href`. O `Link` do React Router usa `to`, então precisa de um adaptador:

```tsx
import { Link } from "react-router-dom"

const RouterLink = ({ href, ...props }) => <Link to={href} {...props} />

<ButtonLink href="/projetos" linkComponent={RouterLink}>Ver projetos</ButtonLink>
```

Com `external`, o `linkComponent` é ignorado e vale o `<a>` comum.

## Aparência

Usa as classes do botão (`uk-button`, `uk-button--<variação>`, `uk-button--<tamanho>`) mais `uk-button-link`, que tira o sublinhado e mantém o cursor de mão. Foco, hover e área de toque são os do `Button`. Em cores forçadas, a variação principal ganha borda de 1 pixel em `ButtonText`.

## Acessibilidade

O elemento é um link, não um botão: leitores de tela o anunciam como link e a tecla Enter o aciona. Em link externo, o aviso escondido diz que abre em nova aba.
