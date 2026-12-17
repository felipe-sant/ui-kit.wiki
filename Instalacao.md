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
- Os tipos do pacote só são encontrados com `moduleResolution` em `bundler` ou `nodenext`.
- Com o TypeScript 7, `import "x.css"` só por efeito, com `tsc` em `nodenext` ou `bundler`, sem os tipos do Vite, dá o erro TS2882. Projetos criados pelo modelo do Vite não são afetados. A saída é declarar o módulo de CSS num arquivo de declaração: `declare module "*.css"`.

## Ordem de importação dos estilos

Os estilos essenciais são `tokens.css`, `fonts.css` e `components.css`. Além deles, `base.css` é opcional e aplica estilos globais, e `markdown.css` só é preciso com o módulo de Markdown. Sem o `base.css`, a página não usa a fonte e as cores do kit fora dos componentes: o texto próprio fica na fonte padrão do navegador e o fundo não segue o tema. Importe uma vez na raiz da aplicação, nesta ordem (tire o `base.css` e o `markdown.css` se não usar):

```ts
import "@felipe-sant/ui-kit/tokens.css"
import "@felipe-sant/ui-kit/fonts.css"
import "@felipe-sant/ui-kit/base.css"
import "@felipe-sant/ui-kit/components.css"
import "@felipe-sant/ui-kit/markdown.css"
```

Os tokens vêm primeiro porque todos os outros usam as variáveis deles. As fontes vão dentro do pacote e nada é buscado na internet.

## Componentes

```tsx
import { useState } from "react"
import { Button, ThemeToggle, type ThemeValue } from "@felipe-sant/ui-kit"

export function Header() {
    const [theme, setTheme] = useState<ThemeValue>("system")

    return (
        <header>
            <Button>Salvar</Button>
            <ThemeToggle
                value={theme}
                onChange={setTheme}
                label="Tema"
                lightLabel="Claro"
                darkLabel="Escuro"
                systemLabel="Sistema"
            />
        </header>
    )
}
```

Quase todos os componentes têm rótulos obrigatórios, como `label` e `closeLabel`, para ficarem acessíveis. As propriedades de cada um estão na página do componente (veja o menu lateral) e nos tipos que vêm no pacote. O script de tema sem piscar tem um exemplo na página do [ThemeToggle](Componente-ThemeToggle). Para o movimento, `data-motion="reduced"` reduz e `data-motion="full"` mantém o movimento normal mesmo quando o sistema pede menos.

O `ThemeToggle` e o `MotionToggle` não guardam a escolha: o valor vem de quem usa o kit, por propriedade. Para o tema valer sem piscar na página inicial, é preciso um script próprio que aplique `data-theme` antes da primeira pintura.

Os tipos vêm junto com o pacote, e os componentes podem ser renderizados no servidor.

## Markdown opcional

Quem usa o módulo de Markdown instala por conta própria os cinco pacotes dele. Sem eles, o resto do kit funciona normalmente. Mas importar o módulo sem instalá-los quebra em silêncio no Vite: a geração termina bem e a página abre em branco, com o erro só no console (`Could not resolve "react-markdown"`). Veja a página do [módulo de Markdown](Modulo-Markdown).

```bash
npm install react-markdown remark-gfm rehype-slug rehype-autolink-headings rehype-highlight
```

## Licenças

O kit usa a licença MIT. As três famílias de fonte usam a SIL Open Font License, e o texto de cada uma vai na pasta `fonts/licenses/` do pacote.

## Como a instalação é testada

Um teste do repositório gera o pacote, instala o arquivo gerado num projeto novo fora do repositório e confere: a instalação sem os pacotes do Markdown, a checagem de tipos nas configurações de módulos modernos do Node e de empacotador, a renderização no servidor, a geração com o Vite dos cinco estilos e das fontes nos dois temas, e o módulo de Markdown depois de instalar os cinco pacotes.
