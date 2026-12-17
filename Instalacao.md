# Instalação

O kit é publicado no npm como `@felipe-sant/ui-kit`. A primeira pré-versão é a `1.1.0-rc.1`, e a versão estável ainda não saiu. Por isso a instalação usa a etiqueta `next`.

```bash
npm install @felipe-sant/ui-kit@next
```

## Requisitos

- React 19 e React DOM 19.
- Node `^22.22.2 || >=24.15.0`.
- Projeto com módulos modernos (`import`). Não há suporte a `require`.
- Um empacotador que entenda CSS importado de pacotes, como o Vite.

## Ordem de importação dos estilos

São cinco arquivos, importados uma vez na raiz da aplicação, nesta ordem:

```ts
import "@felipe-sant/ui-kit/tokens.css"
import "@felipe-sant/ui-kit/fonts.css"
import "@felipe-sant/ui-kit/base.css"
import "@felipe-sant/ui-kit/components.css"
import "@felipe-sant/ui-kit/markdown.css"
```

Os tokens vêm primeiro porque todos os outros usam as variáveis deles. O `markdown.css` só é preciso para o módulo opcional de Markdown. As fontes vão dentro do pacote e nada é buscado na internet.

## Componentes

```tsx
import { Button, TextField } from "@felipe-sant/ui-kit"
```

Os tipos vêm junto com o pacote, e os componentes podem ser renderizados no servidor.

## Markdown opcional

Quem usa o módulo de Markdown instala por conta própria os cinco pacotes dele. Sem eles, o resto do kit funciona normalmente. Veja a página do [módulo de Markdown](Modulo-Markdown).

```bash
npm install react-markdown remark-gfm rehype-slug rehype-autolink-headings rehype-highlight
```

## Licenças

O kit usa a licença MIT. As três famílias de fonte usam a SIL Open Font License, e o texto de cada uma vai na pasta `fonts/licenses/` do pacote.

## Como a instalação é testada

Um teste do repositório gera o pacote, instala o arquivo gerado num projeto novo fora do repositório e confere: a instalação sem os pacotes do Markdown, a checagem de tipos nas configurações de módulos modernos do Node e de empacotador, a renderização no servidor, a geração com o Vite dos cinco estilos e das fontes nos dois temas, e o módulo de Markdown depois de instalar os cinco pacotes.
