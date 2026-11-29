# O que é um ui-kit

Esta página é a base de estudo do projeto. Se uma palavra aparecer nas outras páginas sem explicação, a explicação está aqui.

## Três coisas que se confundem

| Peça | O que é | Exemplo neste projeto |
| --- | --- | --- |
| **Tokens de design** | Os valores nomeados que definem a aparência: cores, fontes, espaços, raios, durações. São dados, não código de tela. | `bg-page`, `space-4`, `radius` |
| **Biblioteca de componentes** | Código que usa os tokens para entregar peças prontas: botão, campo, selo. | `Button`, `TextField` |
| **Design system** | O conjunto completo: tokens, componentes e as **regras** de quando e como usar cada um (conteúdo, acessibilidade, movimento). | O artefato "Design System" + esta wiki |

Um **ui-kit** é o pacote que entrega as duas primeiras peças já prontas para instalar, acompanhado da terceira como documentação. O pacote deste repositório é `@felipe-sant/ui-kit`.

## Por que tokens têm nomes de papel, e não de cor

O token se chama `text-body`, e não `cinza-escuro`. O nome diz o **papel** que o valor cumpre. Isso traz três ganhos:

1. **Tema claro e escuro sem reescrever componente.** O componente pede `text-body`. Cada tema decide qual cor isso é.
2. **Mudança em um lugar só.** Trocar o tom do texto corrido é editar uma linha de token, não caçar hex pelo código.
3. **Decisão de acessibilidade fica registrada.** O token `text-label` existe para ser a cor de rótulo que passa 4,5:1 de contraste nos dois temas. Quem usa não precisa recalcular.

Regra do projeto: estilize sempre por papel, nunca por hex.

## As camadas de um sistema de design

Do mais baixo ao mais alto nível:

1. **Valores brutos.** A escala neutra (`neutral-900` a `neutral-050`) e os âmbares da marca. Só existem para alimentar a camada seguinte.
2. **Papéis semânticos.** `bg-page`, `text-strong`, `border-control`, `danger-ink`. É o que os componentes leem.
3. **Componentes.** Combinam papéis em peças com comportamento: `Button` usa `brand-ink`, `focus-ring`, `hit-min`.
4. **Regras de uso.** "O botão primário aparece uma vez por bloco." "Erro nunca é só cor." Sem esta camada, o kit vira uma pilha de peças que cada pessoa monta de um jeito.

O Material Design 3 do Google separa esses níveis com nomes oficiais (reference, system e component tokens). A página [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG) compara o que eles fazem com o que este kit faz hoje.

## O que torna um kit reutilizável

O portfólio já usa o padrão, mas misturado com o código do próprio site. Para virar pacote, três coisas precisam ficar separadas:

- **Texto de interface não é do componente.** Quem consome entrega os rótulos. O componente não sabe nem o idioma.
- **Nenhum componente conhece o domínio.** `ProjectCard` sabe o que é um projeto, então é do portfólio. `Chip` não sabe, então é do kit.
- **Os tokens chegam por fora.** O kit precisa funcionar em qualquer projeto que defina (ou importe) os tokens, sem depender do `global.css` do portfólio.

A página [Componentes que faltam](Componentes-que-faltam) aplica o segundo critério ao inventário do portfólio.

## Vocabulário rápido

- **Variante:** versões visuais do mesmo componente (`primary`, `secondary`, `ghost`).
- **Tamanho:** `sm`, `md`, `lg`.
- **Estado:** hover, foco, ativo, desabilitado, carregando, erro.
- **Alvo de toque:** a área clicável. O mínimo aqui é `hit-min` (2,75rem, 44px).
- **Foco visível:** o contorno que aparece ao navegar por teclado (`:focus-visible`).
- **Contraste:** razão de luminosidade entre texto e fundo. A meta é WCAG 2.2 AA: 4,5:1 para texto.
