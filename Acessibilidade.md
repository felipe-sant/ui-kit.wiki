# Acessibilidade

**Meta: WCAG 2.2 nível AA.** Acessibilidade é requisito do kit, não acabamento.

## Contraste

- Texto: **4,5:1** nos dois temas.
- Controles de formulário e componentes de interface: **3:1** (WCAG 1.4.11). Por isso o campo de texto usa `border-control` e nunca `border-subtle`.
- `text-label` e `text-weak` foram **escurecidos** de propósito para passar. **Não clareie.** No tema escuro `text-label` tem 4,66:1 sobre `bg-raised`.
- O âmbar puro não serve como texto sobre fundo claro. Link usa `text-link`.

## Foco

- Foco visível em todo `:focus-visible`: contorno de **2px** em `focus-ring`, afastamento de **2px**.
- Em faixa escura o contorno usa `brand-variant`.
- Não se remove o contorno sem substituto.

## Alvo de toque

`hit-min` (2,75rem, 44px) é a altura mínima de qualquer controle.

## Não depender só de cor

Sucesso, aviso e erro sempre vêm com palavra ou ícone. O erro de campo tem ícone, texto e `role="alert"`.

## Regras por componente

| Componente | Regra |
| --- | --- |
| `IconButton` | `label` obrigatório, vira `aria-label` |
| `Button` com `loading` | `aria-busy` e cliques ignorados |
| `Skeleton` | `aria-hidden="true"`. Com `announceLabel`, uma região de status só para leitor de tela anuncia o carregamento |
| `Spinner` | Sem `label` é decorativo (`aria-hidden`). Com `label` vira `role="status"` e anuncia o texto |
| `Icon` | Decorativo (`aria-hidden`) |
| `TextField` | Erro com `role="alert"` e `aria-invalid`. O asterisco de obrigatório é CSS e fica fora do nome acessível |
| `Badge` | Sempre com texto escrito; o ponto é `aria-hidden` |

## Alto contraste

No modo de alto contraste do sistema (`forced-colors`), o navegador troca as cores da página pelas do sistema. O kit trata dois casos: o ponto do `Badge`, que usa `CanvasText` e fica igual nas três variações (o texto diferencia), e a borda de erro do `TextField`, que fica com 2px na cor `Highlight`, com o espaço interno compensado. Os outros componentes e estados ainda não foram tratados nesse modo. A verificação visual desse modo é manual.

## Movimento

Respeitar `prefers-reduced-motion`, ou o atributo `data-motion="reduced"` na raiz da página, que manda. O giro do spinner e o brilho do skeleton param, e botões perdem as transições e o encolher ao clicar.

## O que o código não prova

Teste automático cobre contraste calculado e atributos. Não cobre leitura por leitor de tela, ordem de foco real nem aparência. Isso precisa de verificação manual a cada componente novo.

Ver também: [Fundamentos: movimento e estados](Fundamentos-Movimento-e-Estados).
