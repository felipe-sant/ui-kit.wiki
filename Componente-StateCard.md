# StateCard

Cartão para os estados vazio, erro e informação, com texto, ícone e ação vindos por propriedade.

## Quando usar

Dizer que uma lista está vazia, que algo falhou ou dar uma informação de estado, com uma ação opcional.

## Quando não usar

Aviso de falha de carga com "tentar de novo" (use o `LoadError`) e cartões de domínio do site.

## Variações

| `variant` | Aparência |
| --- | --- |
| `empty` | Borda tracejada, fundo transparente |
| `error` | Fundo `danger-surface`, borda e ícone `danger-ink` |
| `info` | O neutro padrão: borda sólida `border-subtle`, fundo `bg-raised` |

O estado não é indicado só por cor: a forma da borda (vazio) e o ícone, escolhido por quem usa, ajudam a distinguir.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `variant` | `empty`, `error` ou `info` | **Obrigatória** |
| `title` | `string` | **Obrigatória.** Texto principal |
| `description` | `string` | Texto de apoio. Vazio ou só de espaços conta como ausente |
| `icon` | nome de ícone do kit | Sem padrão por estado. Outro nome dá erro de tipos |
| `action` | conteúdo | Abaixo dos textos. Por exemplo, um `Button` ou `ButtonLink` |
| `announce` | `boolean` | Só no erro. Padrão ligado (`role="alert"`); desligado, sem papel |

Nenhum texto vem do kit. O kit não tem ícone de informação: quem usa escolhe o ícone.

## Exemplo

```tsx
<StateCard
    variant="empty"
    title="Nenhum projeto ainda"
    description="Quando houver projetos, eles aparecem aqui."
    icon="file"
    action={<Button variant="secondary">Criar o primeiro</Button>}
/>
```

## Aparência

Fundo `bg-raised`, borda de `border-width`, cantos `radius`, espaço interno `pad-card`, conteúdo centralizado com `space-4` entre as partes e largura `min(100%, measure)`. Ícone de 2rem em `text-weak`. Texto principal em `body-lg` e `text-strong`, apoio em `body-sm` e `text-body`, com quebra de palavras longas. Em cores forçadas, a borda e o texto usam `CanvasText` nos três estados, e o vazio mantém o tracejado. Cabe na largura do celular, sem rolagem lateral.

## Acessibilidade

- O estado `error` é anunciado como alerta por padrão; com `announce={false}` vira conteúdo comum. `empty` e `info` nunca são alerta.
- O ícone é decorativo (`aria-hidden`).
- A ação funciona pelo teclado, porque é o `Button` ou o `ButtonLink` de quem usa; o alvo mínimo de toque (`hit-min`) vem deles.
