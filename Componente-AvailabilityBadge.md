# AvailabilityBadge

Selo de estado positivo.

## Aparência

- Fundo `success-surface`, texto `success-ink`.
- Um ponto circular antes do texto (o único círculo permitido pelo sistema).
- Texto em 14px, peso 500.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `label` | `string` | Obrigatória. Ex.: "Disponível para novos projetos" |

## Exemplo

```tsx
<AvailabilityBadge label="Disponível para novos projetos" />
```

## Quando não usar

Não use para erro ou aviso. Esses usam `danger-*` e `warning-*`.

## Acessibilidade

O selo **sempre** leva um texto escrito. O ponto verde sozinho não comunica nada para quem não distingue cor.

## Observação para o pacote

O nome fala de "disponibilidade", mas o componente é um selo de sucesso genérico. Antes de publicar, vale decidir se ele vira `Badge` com tons (`success`, `warning`, `danger`) ou continua específico. O próprio portfólio previa um `Badge` e um `Banner` genéricos no handoff original. A decisão está no [Roadmap](Roadmap-do-pacote-npm).
