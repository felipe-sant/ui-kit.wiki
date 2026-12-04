# Badge

Selo de estado, com três tons: sucesso, aviso e perigo. No portfólio ele se chamava `AvailabilityBadge` e só tinha o tom de sucesso; no kit virou um `Badge` genérico.

## Aparência

- Fundo `<tom>-surface`, texto `<tom>-ink`, conforme o tom.
- Um ponto circular antes do texto (o único círculo permitido pelo sistema), escondido do leitor de tela.
- Texto em `font-size-body-sm`, peso 500.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | Obrigatória. Ex.: "Disponível para novos projetos" |
| `tone` | `"success"` \| `"warning"` \| `"danger"` | Opcional. Sem ele, vale `success` |

Um tom fora dos três, ou um `Badge` sem `label`, não passa na checagem de tipos.

## Exemplo

```tsx
<Badge label="Disponível para novos projetos" />
<Badge tone="warning" label="Em revisão" />
<Badge tone="danger" label="Indisponível" />
```

## Acessibilidade

O selo **sempre** leva um texto escrito. O ponto sozinho não comunica nada para quem não distingue cor, e por isso é `aria-hidden`.

### Alto contraste

No modo de alto contraste do sistema, o ponto usa a cor do sistema (`CanvasText`) e continua visível nas três variações. No alto contraste os pontos são iguais; o texto diferencia.
