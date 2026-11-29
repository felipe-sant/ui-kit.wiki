# Desenvolvimento

Como o repositório está organizado e como trabalhar nele.

> **Estado:** o que está descrito aqui vem dos pull requests [#5](https://github.com/felipe-sant/ui-kit/pull/5) (tokens) e [#6](https://github.com/felipe-sant/ui-kit/pull/6) (catálogo), já mesclados na `main`.

## Requisitos

- **Node 22.22.2 ou mais novo** (ou 24.15 em diante). O Node 22 roda arquivos `.ts` direto, sem compilar, e o `jsdom` dos testes exige essa versão. O `package.json` declara esse mínimo em `engines`, como mínimo de desenvolvimento.
- `npm install`.

## Comandos

| Comando | O que faz |
| --- | --- |
| `npm test` | Roda todos os testes automáticos |
| `npm run typecheck` | Confere os tipos com o TypeScript |
| `npm run build:tokens` | Gera `dist/tokens.css` a partir de `tokens/tokens.json` |
| `npm run catalog` | Gera a página de catálogo em `dist/catalog/` |

A pasta `dist/` é gerada e fica fora do git.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `tokens/` | `tokens.json`, a **fonte de verdade** do design |
| `src/tokens/` | Gerador do CSS dos tokens e os tipos dele |
| `src/catalog/` | Gerador da página de catálogo, o script de tema e o CSS da página |
| `scripts/` | Os comandos (`build:tokens` e `catalog`) |
| `fonts/` | Os arquivos `woff2` das fontes e as licenças OFL |

Cada pasta de código tem uma subpasta `test/` com os testes, com o nome do arquivo testado e o sufixo `.test`.

## Do JSON ao CSS

O `tokens.json` guarda cada token com nome, valor e uso. O comando `build:tokens` transforma isso em variáveis CSS:

```css
:root {
    --bg-page: #fbf9f5;
    --font-size-h4: 1rem;
}

:root[data-theme="dark"] {
    --bg-page: #191919;
}

@media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
        --bg-page: #191919;
    }
}
```

### Regras da geração

- **Tema claro** é o padrão e fica em `:root`.
- **Tema escuro** vale quando o atributo `data-theme="dark"` está na raiz **ou**, sem atributo, quando o sistema prefere escuro.
- **`data-theme="light"` vence** a preferência do sistema.
- O bloco escuro só repete os tokens que **mudam** de valor entre os temas.
- Token de cor ou de sombra **sem valor em um dos temas**, ou com **nome repetido**, faz o comando falhar com mensagem clara.

### Nomes das variáveis

| Tipo | Padrão | Exemplo |
| --- | --- | --- |
| Cor, espaço, raio, sombra | `--<nome do token>` | `--bg-page`, `--space-4`, `--radius` |
| Família de fonte | `--font-<família>` | `--font-heading`, `--font-body`, `--font-mono` |
| Estilo de texto | `--font-size-<estilo>`, `--line-height-<estilo>`, `--font-weight-<estilo>`, `--letter-spacing-<estilo>` | `--font-size-h1` |

Os tamanhos de texto estão em **rem**.

## O catálogo

`npm run catalog` gera uma página que mostra:

- as **cores**, agrupadas por papel, com o valor nos dois temas e a descrição de uso;
- a **tipografia**, com as fontes reais;
- o **espaço**, o **raio** e a **sombra**.

Abra `dist/catalog/index.html` direto no navegador, sem servidor. No topo há três botões: **Automático** (segue o sistema), **Claro** e **Escuro**. A escolha fica lembrada e é aplicada logo ao abrir.

A página é gerada dos mesmos tokens do pacote, então ela sempre mostra o que o pacote entrega. O texto vindo dos tokens é escapado antes de entrar na página.

### Por que não Storybook

O Storybook foi testado e descartado. Para mostrar uma página de tokens ele trazia muitas dependências novas no `node_modules`, e travou no modo de desenvolvimento com o Vite 8. Quando os componentes React existirem, vale reavaliar.

## TypeScript sem compilar

O código roda direto no Node, que apaga os tipos ao carregar. Por isso:

- Os imports terminam em `.ts`.
- O `tsconfig` usa `erasableSyntaxOnly`, que só aceita TypeScript que o Node consegue rodar. Isso proíbe `enum`, `namespace` e propriedades no construtor.
- Tipos ficam em arquivos próprios e são importados com `import type`.

Os imports internos usam o apelido nativo do Node: `#src/...` e `#tokens/...`. O `@/` só funciona com um empacotador.

## Testes

- Rodam com o executor nativo do Node (`node:test`).
- Nomes de grupo e de caso em português, descrevendo o comportamento.
- A **página do catálogo** é testada de duas formas: o script de tema roda de verdade dentro do `jsdom`, e o **axe** verifica a acessibilidade. O teste de acessibilidade falha para botão sem nome e imagem sem texto alternativo (provado).
- O texto malicioso é testado em todos os campos de todas as seções.

### Provar que um teste presta

Teste que nunca falhou pode não estar testando nada. A técnica usada aqui é a **mutação**: quebrar o código de propósito, um ponto por vez, e conferir se algum teste falha. Nos testes do catálogo as quebras feitas foram todas pegas.

## Dependências

Todas são de desenvolvimento, e nenhuma vai para quem instala o pacote.

| Pacote | Para quê |
| --- | --- |
| `typescript` | Checar tipos |
| `@types/node`, `@types/jsdom` | Tipos |
| `jsdom` | Um DOM de teste, para rodar o script da página |
| `axe-core` | Verificação automática de acessibilidade (licença MPL-2.0, sem problema porque não é distribuído) |
| `@felipe-sant/claude-kit` | Agentes, regras e skills do projeto |

Antes de adicionar qualquer dependência, o projeto exige conferir se está mantida, se não tem aviso de segurança, se é compatível e se vale o peso. O `jsdom` é o mais pesado; hoje o `node_modules` tem cerca de 61 MB.

## Convenções do repositório

- Sem comentários no código.
- Um símbolo exportado por arquivo, com `export default` no final.
- Identificadores em inglês.
- Commits no padrão `Tipo :ícone: [#issue] descrição`, em português e no imperativo.
- Teste primeiro, e a suíte inteira passando antes de cada commit.

## O que o pacote publica

Só `dist/tokens.css`, a pasta `fonts/` (fontes e licenças) e a licença do projeto. O pacote está marcado como privado, então o npm recusa a publicação. Um teste confere a lista exata do que seria publicado; se um arquivo entrar ou sair, ele falha até a lista ser atualizada de propósito.
