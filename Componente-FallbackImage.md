# FallbackImage

Imagem que, se não carregar, mostra no lugar um bloco liso com o mesmo nome acessível.

## Quando usar

Imagens que vêm de fora ou podem falhar: fotos, capas, miniaturas.

## Quando não usar

Ícones (use `Icon`) e imagens que precisam de uma mensagem de erro própria.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `src` | `string` | Endereço da imagem. Vazio mostra a reserva direto |
| `alt` | `string` | **Obrigatória**, sem valor padrão. Vira o nome acessível da imagem e da reserva |
| `decorative` | `boolean` | Esconde a imagem e a reserva do leitor de tela |
| `placeholderClassName` | `string` | Classe extra só da reserva |

Os demais atributos de `<img>` chegam à imagem, inclusive `className` e `ref`. `alt` vazio é aceito e marca a imagem como decorativa, mas a propriedade continua obrigatória: a checagem de tipos recusa a falta dela.

## Exemplo

```tsx
<FallbackImage src={photoUrl} alt="Foto do projeto" />
<FallbackImage src={bannerUrl} alt="" decorative />
```

## Aparência

- A reserva é um bloco liso em `bg-placeholder`, com cantos `radius`, na largura da imagem e na proporção 16:9 (`ratio-media`), sem ícone nem texto.
- Não há nova tentativa automática depois de uma falha. Trocar o `src` tenta carregar de novo.
- Em cores forçadas, a reserva usa o fundo `Canvas` com borda de 1 pixel em `CanvasText`.
- Classes: `uk-fallback-image` e `uk-fallback-image__placeholder`.

## Acessibilidade

A reserva tem `role="img"` e o `alt` como nome. Com `decorative`, a imagem e a reserva ficam `aria-hidden`.
