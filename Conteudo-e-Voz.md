# Conteúdo e voz

Um design system diz como as coisas **parecem** e também como **falam**. Estas regras vêm do design system do portfólio.

> O kit não escreve texto de interface. O texto vem de quem consome. Estas regras valem para quem usa o kit e para os exemplos da documentação.

## Idioma e tom

- Português do Brasil, primeira pessoa do singular, direto e sem autopromoção.
- Trate o visitante por **você**.
- Sem emoji, sem superlativo, sem jargão de vaga. Um diferencial aparece como **fato**.

## Títulos

- Substantivos curtos, sem verbo e sem ponto final: "Projetos", "Sobre mim".
- A única frase completa em corpo grande é a chamada, também sem ponto: "Desenvolvedor full stack em TypeScript".

## Botões e links

- Botão: **verbo no infinitivo + objeto**. "Ver projetos", "Enviar mensagem", "Baixar CV". Nunca "Clique aqui" nem "Saiba mais".
- Link de continuação: rótulo curto e seta. "Ver todos →".
- Voltar nomeia o destino: "← Voltar para Projetos".

## Metadados

- Separados por `·`.
- Datas em `MM/AAAA`. Período fechado: `06/2024 — 05/2026`. Período aberto: `desde 06/2026`.
- "Atual" é **badge**, não valor de campo.

## Caixa

- Caixa normal nas frases.
- Caixa alta **só** em rótulo de seção e de campo, em `mono` com letter-spacing positivo.
- Tecnologia mantém a grafia oficial (`TypeScript`).

## Estados vazios e erros

Dizem **o que aconteceu** e **oferecem a saída**. Exemplo: o `LoadError` do portfólio recebe uma descrição e um botão de tentar de novo.

## Como isso vira regra de componente

Cada regra de voz aparece em algum componente:

| Regra | Componente |
| --- | --- |
| Rótulo vem de quem consome | `Button`, `AvailabilityBadge`, `IconButton` (`label`) |
| Rótulo de campo em caixa alta mono | `TextField` |
| Erro com mensagem escrita | `TextField` (`error`) |
| Selo sempre com texto | `AvailabilityBadge` |
