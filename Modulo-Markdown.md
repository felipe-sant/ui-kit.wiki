# Módulo de Markdown

Módulo opcional que mostra texto em Markdown com tabelas, títulos com âncora e blocos de código com realce. Ele vem em uma entrada separada do pacote: quem usa o kit só para botões e campos **não instala nem carrega** as bibliotecas de Markdown, e o `dist/index.js` do kit não cita nada do módulo.

## Instalação

As cinco bibliotecas são dependências opcionais do kit. Quem quer o módulo as instala por conta própria:

```bash
npm install react-markdown remark-gfm rehype-slug rehype-autolink-headings rehype-highlight
```

Sem elas, o resto do kit funciona normalmente. Só a entrada `@felipe-sant/ui-kit/markdown` precisa delas.

## Importação

```tsx
import { Markdown } from "@felipe-sant/ui-kit/markdown"
import "@felipe-sant/ui-kit/markdown.css"
```

O arquivo `markdown.css` é separado do `components.css`, para o módulo continuar opcional. Ele usa só os tokens do kit, então o tema claro e o escuro valem sem nenhuma regra própria.

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `content` | `string` | Obrigatória. O texto em Markdown. Texto vazio mostra o documento vazio, sem erro |
| `tableLabel` | `string` | Opcional. Rótulo lido pelo leitor de tela para cada tabela |
| `codeLabel` | `string` | Opcional. Rótulo lido pelo leitor de tela para cada bloco de código |

Esta entrega não aceita plugins nem componentes de fora, porque isso permitiria contornar a lista de endereços permitidos.

## Exemplo

```tsx
<Markdown
    content={"# Como instalar\n\n| Nome | Idade |\n| --- | --- |\n| Ana | 30 |"}
    tableLabel="Tabela de pessoas"
    codeLabel="Exemplo de código"
/>
```

## Endereços aceitos

| | Links | Imagens |
| --- | :---: | :---: |
| `http` e `https` | sim | sim |
| `mailto` | sim | não |
| Endereço relativo (`./guia`, `../a`, `guia.md`, `/docs/a`) | sim | sim |
| Âncora da própria página (`#instalacao`) | sim | não se aplica |
| Qualquer outro formato (`javascript:`, `data:`, `vbscript:`, `ftp:`) | não | não |
| Endereço de outro site sem protocolo (`//host/x`) ou que começa com barra invertida (`\host`) | não | não |
| Endereço vazio | não | não |

O que acontece com o endereço descartado:

- O **link** vira texto comum, sem levar a lugar nenhum.
- A **imagem** não aparece.

A barra codificada (`%5C` para a invertida e `%2F` para a normal) conta como a barra comum: `%5Chost` e `/%2Fhost` também são descartados. Exceção decidida pela PO: `\/host` chega do Markdown como `/host`, e é aceito como endereço relativo do próprio site.

A conferência não diferencia maiúsculas de minúsculas, ignora espaços e caracteres invisíveis no começo e vale também para o que vem escrito com códigos de caractere do Markdown (como `&#106;avascript:`).

HTML escrito no meio do texto **não é mostrado**: as marcações somem e o texto que estava dentro delas fica (`Antes <b>negrito</b> depois` mostra "Antes negrito depois").

O conteúdo de `script`, `style`, `iframe`, `object`, `embed`, `noscript`, `template`, `textarea` e parecidos some por inteiro (`Antes <script>alert(1)</script> depois` mostra "Antes depois"). Se a marcação não fecha, some tudo dali até o fim do parágrafo (`antes <script>alert(1) depois` mostra só "antes").

No texto alternativo de uma imagem (`![texto](./x.png)`), a marcação também some, junto com o conteúdo de `script`, `style` e parecidos, e os espaços são normalizados. Um `>` entre aspas dentro da abertura da marcação (`<script data-x=">">`) não a encerra.

Limitações conhecidas do HTML no texto: dentro de `style` e `iframe`, o que vem depois de uma linha em branco pode aparecer como parágrafo; `<b>` ou `<div>` em bloco próprio podem esconder o texto de dentro; e `</script foo>` pode esconder o texto seguinte. Nada disso deixa sair código executável. Use Markdown (negrito, listas) em vez de HTML.

O kit **não suporta notas de rodapé**: `[^1]` e `[^1]: nota` aparecem como texto comum, sem seção de notas. Tabelas, tachado e lista de tarefas do GitHub continuam funcionando.

Texto escapado de propósito no texto alternativo da imagem (`&lt;b&gt;`, `\<b>`, `x <y and z> w`) pode perder conteúdo, porque a limpeza lê o que parece marcação. Textos alternativos com mais de 2000 caracteres perdem os sinais `<` e `>` em vez de passar pela limpeza por marcação. Nesses textos longos, o conteúdo de `script` e `style` continua como texto.

Entrada longa e malformada (milhares de `<a ` sem fechar) pode deixar a leitura do Markdown mais lenta por causa do autolink do GFM; o conteúdo deve vir de quem edita o site, não de visitante anônimo. Se o conteúdo passar a vir de visitante anônimo, esta regra volta para revisão.

## Tabelas

Tabelas no formato do GitHub, com cabeçalho e alinhamento de colunas (`:---`, `:---:`, `---:`). Cada tabela fica dentro de um contêiner que rola de lado quando é mais larga que o documento, então a página nunca ganha rolagem lateral, no celular também. O cabeçalho usa o fundo `bg-raised` e peso 600; as linhas e células usam a borda `border-subtle`.

## Títulos com âncora

Título que já contém um link não é envolvido pela âncora, para não ter link dentro de link: ele mantém o `id`, então endereços como `#veja-docs` continuam funcionando, e o link do texto fica como está. Se o link do título for descartado por ter endereço não permitido, o título perde a âncora e fica só com o `id`.

Cada título ganha uma âncora criada a partir do texto, como no GitHub: "Como instalar" vira `#como-instalar`, e os acentos são mantidos. Títulos com o mesmo texto ganham âncoras diferentes (`#uso` e `#uso-1`). O próprio título é o link, sem ícone, na cor `text-strong`. O sublinhado aparece só no hover e no foco do teclado.

## Blocos de código

Bloco com a linguagem informada (por exemplo, ` ```ts `) aparece com realce de cores, usando o conjunto comum de linguagens do highlight.js. Bloco sem linguagem, ou com linguagem que o módulo não conhece, aparece como texto simples dentro do bloco, sem erro.

As cores do realce usam os tokens `code-*`, definidos nos dois temas:

| Parte do código | Token | Estilo |
| --- | --- | --- |
| Texto, pontuação, operadores e variáveis | `code-text` | normal |
| Comentário e `meta` | `code-comment` | itálico |
| Palavra-chave e literal | `code-keyword` | negrito |
| Função ou objeto global embutido (`built_in`, como `parseInt` e `print`) | `code-keyword` | normal |
| Texto entre aspas, expressão regular e `meta-string` | `code-string` | normal |
| Número, símbolo e marcador de lista | `code-number` | normal |
| Função, título e seção | `code-function` | normal |
| Tipo, tipo primitivo (`string`, `number`), classe e atributo de HTML ou JSON | `code-type` | normal |
| Parâmetros de função e, em JavaScript e TypeScript, parâmetros e campos de método de classe | `code-text` | normal |

O bloco usa `code-bg` e a borda `border-subtle`. No celular (largura de até 40rem), o código usa `font-size-caption` e rola de lado dentro do próprio bloco, sem quebrar linha.

Ponto de corte padrão: **40rem** é o ponto de corte do celular neste kit. Os próximos componentes que mudarem de layout no celular devem usar o mesmo valor, porque ainda não existe token de ponto de corte. Esse padrão foi pedido pela designer (Helena), para ser registrado aqui na wiki e seguido pelos próximos componentes.

## Acessibilidade

- A tabela e o bloco de código rolam de lado, então ambos recebem foco pelo teclado (`tabindex="0"`) e mostram o anel de foco do kit.
- Com `tableLabel` ou `codeLabel`, o contêiner da tabela ou o bloco vira uma região (`role="region"`) com esse rótulo. Sem a propriedade, não há rótulo nem texto padrão.
- No modo de alto contraste do sistema, as células da tabela e o bloco de código ficam com a borda do kit na cor `CanvasText`. O contêiner da tabela não ganha borda própria, para não aparecer borda dupla.

## Dependências opcionais

Resultado do roteiro de dependência nova (conferido em 2026-12-05): as cinco bibliotecas são mantidas, sem avisos de segurança abertos, compatíveis com React 19, TypeScript 7 e Vite 8, e entram só como dependências opcionais (`peerDependencies` com `optional`), nunca obrigatórias. O detalhe, com o peso do realce, está na especificação da tarefa. Se este resumo divergir dela, a especificação prevalece.
