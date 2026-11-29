# Roadmap do pacote npm

Objetivo: publicar `@felipe-sant/ui-kit` no npm, com tokens e componentes reutilizáveis, e fazer o portfólio consumi-lo.

## Estado atual

| Peça | Situação |
| --- | --- |
| Tokens em arquivo único e geração do CSS | Pronto, mesclado no [PR #5](https://github.com/felipe-sant/ui-kit/pull/5) |
| Catálogo visual dos tokens | Pronto, mesclado no [PR #6](https://github.com/felipe-sant/ui-kit/pull/6) |
| Componentes (os 8 do design system) | Não portados |
| Pacote publicável | Não. Já tem lista de arquivos e proteção contra publicação acidental ([issue #4](https://github.com/felipe-sant/ui-kit/issues/4)), mas ainda não tem build |

Ver [Desenvolvimento](Desenvolvimento) para como trabalhar no repositório.

## Decisões tomadas

| Tema | Decisão | Onde |
| --- | --- | --- |
| Fonte de verdade dos tokens | O arquivo JSON de tokens | #5 |
| Como o JSON vira CSS | Script próprio pequeno, sem dependência nova | #5 |
| Unidade dos tamanhos de texto | `rem` | #5 |
| Mecanismo de tema | `data-theme` e `prefers-color-scheme`. O atributo manda; sem ele vale a preferência do sistema | #5 |
| Linguagem | TypeScript, rodando direto no Node 22, sem etapa de compilação | #5 |
| Testes | Executor nativo do Node, em pastas `test/` | #5 |
| Documentação interativa | Página estática gerada dos tokens. O Storybook foi descartado | #6 |
| Acessibilidade nos testes de página | axe-core com jsdom, aceito apesar da dependência nova | #6 |
| Fontes no repositório | Os `woff2` e as licenças ficam em `fonts/` | #6 |

## Decisões abertas

Nenhuma foi tomada aqui. Cada uma precisa de resposta antes da etapa seguinte.

### Tokens

- **Movimento nos tokens.** Entra no arquivo de tokens? Hoje as durações vivem só no CSS dos componentes. Ver [Pontos a revisar](Pontos-a-revisar).
- **Camadas.** Só valores brutos e papéis, ou também tokens por componente?
- **Contraste aumentado.** Haverá terceira variante de tema?
- **Títulos fluidos.** O design system diz que `display`, `h1` e `h2` são fluidos por `clamp()`, mas o arquivo só traz o tamanho máximo. Qual é a fórmula?
- **Esquema de cores do navegador.** Declarar `color-scheme` no tema escuro para as barras de rolagem e controles nativos.

### Tema

- **Quem controla a troca.** O kit oferece um `ThemeToggle` ou só os tokens? Hoje só o catálogo tem um seletor, que é dele.

### Componentes

- **React como dependência.** `react` e `react-dom` como `peerDependencies`, com qual faixa de versões? O portfólio usa React 19. Hoje o repositório não tem React.
- **Como o CSS chega ao consumidor.** Um arquivo CSS importado à parte, CSS Modules (como no portfólio) ou estilos embutidos?
- **Prefixo das classes.** `pf-` serve para um pacote genérico?
- **Nome do namespace e das exportações.** O design system usa `Portfolio`.
- **`AvailabilityBadge`.** Vira um `Badge` com tons?
- **Quais componentes entram na primeira versão.** Ver [Componentes que faltam](Componentes-que-faltam).
- **A regra de acessibilidade nos componentes.** O axe com jsdom dá conta de componentes React, ou precisa de um navegador de verdade?

### Entrega

- **Lista de arquivos, proteção contra publicação e Node mínimo (resolvido, [issue #4](https://github.com/felipe-sant/ui-kit/issues/4)).** O pacote publica só os estilos dos tokens, as fontes com suas licenças e a licença do projeto. Está marcado como privado, com licença MIT e Node mínimo `^22.22.2 || >=24.15.0` (mínimo de desenvolvimento). Um teste confere a lista exata. Ao publicar de verdade, remover `private` e rever a lista.
- **Fontes no pacote (resolvido).** O pacote inclui os `woff2` e as licenças.
- **Ferramenta de build.** Vite em modo biblioteca, tsup, Rollup? O Vite chegou a ser instalado para o Storybook e foi removido.
- **Formato.** Só ESM, ou ESM e CommonJS?
- **Tipos.** Gerar os arquivos `.d.ts` a partir do código.
- **Publicação.** O escopo `@felipe-sant` precisa existir no npm. Processo de versão (changesets, como o portfólio?).
- **Licença.** Confirmar a compatibilidade com as fontes (OFL).

### Migração

- **O portfólio passa a consumir o pacote.** Em que ordem? Começar pelos 8 componentes já existentes e apagar a cópia local.
- **Evitar divergência** enquanto houver duas cópias.

## Sugestão de ordem

Só como ponto de partida para conversar:

1. ~~Estudo e documentação (esta wiki).~~
2. ~~Tokens: fonte de verdade e geração do CSS.~~ (mesclado)
3. ~~Catálogo visual dos tokens.~~ (mesclado)
4. ~~Preparar o pacote (issue #4): lista de arquivos, `private`, Node mínimo.~~ (pronto)
5. **Portar os 8 componentes**, com testes primeiro e acessibilidade verificada. Decidir React, CSS e prefixo.
6. **Empacotar:** build, tipos, formato. Publicar uma versão `0.x`.
7. **Migrar o portfólio** para o pacote e remover a cópia local.
8. **Componentes novos**, só quando houver o primeiro uso real.

## Pedidos ao claude-kit

O ui-kit é um **pacote publicado**, e o kit de agentes ainda não sabe disso. Foram abertas duas issues no repositório do claude-kit:

- [#190](https://github.com/felipe-sant/claude-kit/issues/190): identificar o tipo do repositório (aplicação, pacote publicado e outros).
- [#191](https://github.com/felipe-sant/claude-kit/issues/191): regras específicas para pacotes publicados (conteúdo publicado, dependências de pares, publicação acidental, versionamento, tipos e licença de arquivos de terceiros).
