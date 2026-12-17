# Desenvolvimento

Como o repositório está organizado e como trabalhar nele.

> **Estado:** o que está descrito aqui vem dos pull requests [#5](https://github.com/felipe-sant/ui-kit/pull/5) (tokens) e [#6](https://github.com/felipe-sant/ui-kit/pull/6) (catálogo), já mesclados na `main`, e das issues [#8](https://github.com/felipe-sant/ui-kit/issues/8) (base para componentes React) e [#9](https://github.com/felipe-sant/ui-kit/issues/9) (os 8 componentes do design system), também já mesclados na `main` (pull requests #11 e #12).

## Requisitos

- **Node 22.22.2 ou mais novo** (ou 24.15 em diante). O Node 22 roda arquivos `.ts` direto, sem compilar, e o `jsdom` dos testes exige essa versão. O `package.json` declara esse mínimo em `engines`, como mínimo de desenvolvimento.
- `npm install`.

## Comandos

| Comando | O que faz |
| --- | --- |
| `npm test` | Roda todos os testes automáticos |
| `npm run typecheck` | Confere os tipos com o TypeScript |
| `npm run build` | Gera a biblioteca, os tipos e os quatro arquivos de estilo em `dist/` (`tokens.css`, `fonts.css`, `base.css` e `components.css`) |
| `npm run build:tokens` | Gera só `dist/tokens.css` a partir de `tokens/tokens.json` |
| `npm run catalog` | Gera a página de catálogo em `dist/catalog/` |

A pasta `dist/` é gerada e fica fora do git. O `build` não apaga o que outros comandos já geraram ali (tokens e catálogo).

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `tokens/` | `tokens.json`, a **fonte de verdade** do design |
| `src/tokens/` | Gerador do CSS dos tokens e os tipos dele |
| `src/catalog/` | Gerador da página de catálogo, o script de tema e o CSS da página |
| `src/build/` | Configuração do build da biblioteca e geração dos tipos |
| `src/styles/` | O `components.css`, o `base.css` e a checagem do prefixo `uk-` |
| `src/testing/` | Apoio aos testes de componente: o componente de exemplo, o `runAxe` (verificação de acessibilidade) e a configuração do Vitest. Nada disso é publicado |
| `scripts/` | Os comandos (`build`, `build:tokens` e `catalog`) |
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
- o **espaço**, o **raio** e a **sombra**;
- os **23 ícones** do kit, em grade, com o nome de cada um e em 24 pixels;
- uma seção de **componentes interativos** (`VisuallyHidden`, `SkipLink`, `ButtonLink`, `CopyButton` e `FallbackImage`): a página vem pronta do servidor e um script a ativa no navegador, então o botão que copia, por exemplo, responde ao clique de verdade. Há uma amostra de sucesso e uma de falha da cópia.

Abra `dist/catalog/index.html` direto no navegador, sem servidor. No topo há três botões: **Automático** (segue o sistema), **Claro** e **Escuro**. A escolha fica lembrada e é aplicada logo ao abrir.

A página é gerada dos mesmos tokens do pacote, então ela sempre mostra o que o pacote entrega. O texto vindo dos tokens é escapado antes de entrar na página.

### Por que não Storybook

O Storybook foi testado e descartado. Para mostrar uma página de tokens ele trazia muitas dependências novas no `node_modules`, e travou no modo de desenvolvimento com o Vite 8. Quando os componentes React existirem, vale reavaliar.

## TypeScript sem compilar (só fora dos componentes)

O código que não é componente roda direto no Node, que apaga os tipos ao carregar. Por isso:

- Os imports terminam em `.ts`.
- O `tsconfig` usa `erasableSyntaxOnly`, que só aceita TypeScript que o Node consegue rodar. Isso proíbe `enum`, `namespace` e propriedades no construtor.
- Tipos ficam em arquivos próprios e são importados com `import type`.

Os imports internos usam o apelido nativo do Node: `#src/...` e `#tokens/...`. O `@/` só funciona com um empacotador.

Essa regra **deixa de valer para componentes**: arquivos `.tsx` precisam ser transformados, então são testados e empacotados pelo Vite, não pelo Node.

## Build da biblioteca

`npm run build` usa o Vite em modo biblioteca e entrega, em `dist/`:

- `index.js`, só em formato **ESM** (sem CommonJS);
- `index.d.ts`, os **tipos**, gerados pelo `tsc`. Como o código usa imports com `.ts`, o build reescreve essas extensões nos tipos gerados para o consumidor conseguir ler;
- `tokens.css`, `fonts.css`, `base.css` (opcional) e `components.css`, arquivos de estilo que o consumidor importa à parte. Não há CSS Modules nem estilo embutido no código.

React e React DOM **nunca entram** no que é gerado. Eles são `peerDependencies` (React 19), ou seja, quem instala o pacote precisa ter o próprio React.

Todas as classes dos componentes começam com **`uk-`**, e um teste acusa, nos arquivos CSS, qual classe está sem o prefixo. O `components.css` traz o estilo dos 8 componentes (mesclado na #9), todo sobre os tokens. O movimento reduzido tem duas vias: o atributo `data-motion="reduced"` na raiz da página, que manda, ou, sem o atributo, a preferência do sistema.

A entrada pública (`index.js`) exporta os 8 componentes (`Badge`, `Button`, `Chip`, `Icon`, `IconButton`, `Skeleton`, `Spinner` e `TextField`) e os tipos `IconName` e `IconSize`, mesclados na #9. Antes disso estava vazia. O componente de exemplo vive só nos testes e não é publicado.

Os tipos são gerados também para os componentes, em subpastas de `dist/`, e a geração apaga os tipos antigos que sobraram na pasta antes de gerar os novos. O teste do build instala o pacote a partir do `npm pack` num projeto de teste e confere que ele exporta exatamente esses 8 nomes, com tipos.

## Testes

Há dois executores, e `npm test` roda os dois:

- **Executor nativo do Node** (`node:test`) para os testes de gerador, de script e de build.
- **Vitest com jsdom** para os testes de componente (`.tsx`), com o **Testing Library** para usar o componente como o usuário usa.

- Nomes de grupo e de caso em português, descrevendo o comportamento.
- A **página do catálogo** é testada de duas formas: o script de tema roda de verdade dentro do `jsdom`, e o **axe** verifica a acessibilidade. O teste de acessibilidade falha para botão sem nome e imagem sem texto alternativo (provado).
- O texto malicioso é testado em todos os campos de todas as seções.

### Acessibilidade nos componentes: jsdom e seu limite

Os componentes são testados com o **axe em jsdom**, e não em um navegador de verdade. O jsdom é rápido e não precisa de nada além do Node, mas **não faz layout**. Por isso o axe nele **não confere contraste de cor nem tamanho de alvo de toque**. Essas duas conferências continuam dependendo de revisão visual (QA e design) ou, no futuro, de um navegador real.

### Provar que um teste presta

Teste que nunca falhou pode não estar testando nada. A técnica usada aqui é a **mutação**: quebrar o código de propósito, um ponto por vez, e conferir se algum teste falha. Nos testes do catálogo as quebras feitas foram todas pegas.

## Renderização no servidor

O kit funciona em páginas montadas no servidor e geradas antes da publicação (como as do portfólio): nenhum arquivo do kit usa a janela nem o documento do navegador ao ser carregado, e nenhum componente os usa ao ser desenhado. Dois testes automáticos garantem isso, no executor nativo do Node, que roda sem navegador:

- **Carregamento.** O teste procura sozinho todos os arquivos do código do kit, inclusive os de pastas novas e as duas entradas (a principal e a do Markdown), e carrega cada um num processo sem janela. Ficam de fora o que não vai para o pacote (testes, ferramentas de teste, catálogo e build). Se um arquivo usar a janela ou o documento, o teste falha dizendo qual arquivo.
- **Desenho.** O teste descobre os componentes pelo que cada entrada oferece e desenha cada um como texto no servidor. Ele só confere que o componente desenha sem erro e sem sair vazio. O texto exato continua nos testes de cada componente.

**Componente novo precisa de amostra.** Cada componente oferecido pelo kit tem uma amostra com as propriedades mínimas para ser desenhado. Componente novo sem amostra faz o teste falhar, dizendo o nome, e o conferidor de tipos também acusa a falta. O mesmo vale para amostra de um componente que o kit não oferece mais.

**Exceção: `Modal` e `Lightbox`.** Os dois só aparecem depois que a página carrega no navegador, então saem vazios no servidor, mesmo marcados como abertos. O teste confere que eles saem vazios. Qualquer outro componente que saia vazio faz o teste falhar.

## Verificação automática (CI)

A cada pull request, e a cada envio na `main`, o GitHub roda sozinho as mesmas conferências que se faziam à mão. Roda sempre, qualquer que seja o arquivo alterado, sem segredos e só com permissão de leitura.

O que roda, nesta ordem, no Node 22 (sempre a versão mais nova da linha 22):

1. Instalação das dependências pelo arquivo de travamento, sem atualizar nada (`npm ci`). Se o arquivo não bater com a lista de dependências, a verificação falha aqui.
2. Checagem de tipos.
3. Geração do pacote.
4. Testes de lógica.
5. Testes de componentes.
6. Geração do catálogo.

Para repetir tudo na própria máquina: `npm ci && npm run typecheck && npm run build && npm test && npm run catalog`.

Para ver uma falha: abra a aba de verificações do pull request, entre na verificação `verificacao` e olhe o passo marcado em vermelho. Um envio novo no mesmo pull request cancela a verificação anterior, que já está desatualizada. Na `main` nenhuma é cancelada. Se passar de 15 minutos, ela é interrompida como reprovada.

Lint e formatador ficam de fora: o projeto ainda não tem nenhum, e a escolha é do dono. A verificação também não roda em outras versões do Node, não publica o pacote e não mede cobertura.

### Bloquear a mesclagem quando a verificação falha

Sozinha, a verificação só mostra o resultado no pull request. O bloqueio só vale depois de um passo do dono do repositório:

1. Em Settings, abra Rules e depois Rulesets.
2. Abra o ruleset "protect default" e confirme que ele aponta para a branch `main`.
3. Marque "Require status checks to pass".
4. Adicione a verificação `verificacao`. Ela só aparece na lista depois de ter rodado ao menos uma vez.
5. Salve.

Renomear a verificação no fluxo desliga a exigência até ela ser marcada de novo.

## Dependências

O que vai para quem instala o pacote é só a exigência de React 19 (`peerDependencies`). Todo o resto é de desenvolvimento.

| Pacote | Para quê |
| --- | --- |
| `typescript` | Checar tipos e gerar os tipos da biblioteca |
| `vite` | Build da biblioteca |
| `vitest` | Testes de componente |
| `react`, `react-dom`, `@types/react`, `@types/react-dom` | React 19 para desenvolver e testar (o consumidor traz o dele) |
| `@testing-library/react`, `@testing-library/dom` | Testar componentes pelo que o usuário vê |
| `@types/node`, `@types/jsdom` | Tipos |
| `jsdom` | Um DOM de teste, para rodar o script da página |
| `axe-core` | Verificação automática de acessibilidade (licença MPL-2.0, sem problema porque não é distribuído) |
| `@felipe-sant/claude-kit` | Agentes, regras e skills do projeto |

Antes de adicionar qualquer dependência, o projeto exige conferir se está mantida, se não tem aviso de segurança, se é compatível e se vale o peso. O `jsdom` é o mais pesado; com a base de componentes, o `node_modules` passou de cerca de 61 MB para cerca de 149 MB.

## Convenções do repositório

- Sem comentários no código.
- Um símbolo exportado por arquivo, com `export default` no final.
- Identificadores em inglês.
- Commits no padrão `Tipo :ícone: [#issue] descrição`, em português e no imperativo.
- Teste primeiro, e a suíte inteira passando antes de cada commit.
- Cada lote de componentes atualiza as páginas da wiki correspondentes antes de ser dado como concluído.

## O que o pacote publica

`dist/index.js`, os tipos (`dist/index.d.ts` e os dos componentes), `dist/components.css`, `dist/tokens.css`, `dist/fonts.css`, `dist/base.css`, a pasta `fonts/` (fontes e licenças) e a licença do projeto. O catálogo (`dist/catalog/`) **não** vai no pacote. O `package.json` aponta `main`, `types` e `exports` para a biblioteca gerada, e expõe `tokens.css`, `fonts.css`, `base.css` e `components.css` como caminhos públicos.

O pacote não está mais marcado como privado: o manifesto fixa a etiqueta `next` e o acesso público, e a publicação de verdade é feita só pelo dono. Além dos arquivos acima, vão o guia de uso (`README.md`) e o histórico de mudanças (`CHANGELOG.md`). Um teste roda o build e confere a lista exata do que seria publicado; se um arquivo entrar ou sair, ele falha até a lista ser atualizada de propósito.
