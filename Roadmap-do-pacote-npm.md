# Roadmap do pacote npm

Objetivo: publicar `@felipe-sant/ui-kit` no npm, com tokens e componentes reutilizáveis, e fazer o portfólio consumi-lo.

## Estado atual

| Peça | Situação |
| --- | --- |
| Tokens em arquivo único e geração do CSS | Pronto, mesclado no [PR #5](https://github.com/felipe-sant/ui-kit/pull/5) |
| Catálogo visual dos tokens | Pronto, mesclado no [PR #6](https://github.com/felipe-sant/ui-kit/pull/6) |
| Componentes (os 8 do design system) | Pronto, mesclado no [PR #12](https://github.com/felipe-sant/ui-kit/pull/12) ([issue #9](https://github.com/felipe-sant/ui-kit/issues/9)): `Badge` (no lugar do `AvailabilityBadge`), `Button`, `Chip`, `Icon`, `IconButton`, `Skeleton`, `Spinner` e `TextField`, com 23 ícones, estilos em `components.css` e testes. Dois ajustes de tokens e quatro tokens novos entram junto |
| Base para componentes React | Pronto, mesclado no [PR #11](https://github.com/felipe-sant/ui-kit/pull/11) ([issue #8](https://github.com/felipe-sant/ui-kit/issues/8)): React 19 como dependência de pares, build, dois arquivos de estilo (depois ficaram quatro, na [issue #13](https://github.com/felipe-sant/ui-kit/issues/13)), prefixo `uk-` e testes de componente com acessibilidade |
| Pacote publicável | Quase. Tem lista de arquivos, build, os componentes, guia de uso e histórico de mudanças, e o manifesto da pré-versão `1.1.0-rc.1` (publicação só com a etiqueta `next`, [issue #20](https://github.com/felipe-sant/ui-kit/issues/20)); falta o dono publicar. Ver as decisões ainda abertas em Entrega: escopo `@felipe-sant` no npm, processo de versão e confirmação da licença |

Ver [Desenvolvimento](Desenvolvimento) para como trabalhar no repositório.

## Decisões tomadas

| Tema | Decisão | Onde |
| --- | --- | --- |
| Fonte de verdade dos tokens | O arquivo JSON de tokens | #5 |
| Como o JSON vira CSS | Script próprio pequeno, sem dependência nova | #5 |
| Unidade dos tamanhos de texto | `rem` | #5 |
| Mecanismo de tema | `data-theme` e `prefers-color-scheme`. O atributo manda; sem ele vale a preferência do sistema | #5 |
| Linguagem | TypeScript, rodando direto no Node 22, sem etapa de compilação, exceto nos componentes (`.tsx`), que passam pelo Vite | #5, #8 |
| Testes | Executor nativo do Node, em pastas `test/`; testes de componente com Vitest e jsdom | #5, #8 |
| Documentação interativa | Página estática gerada dos tokens. O Storybook foi descartado | #6 |
| Acessibilidade nos testes de página | axe-core com jsdom, aceito apesar da dependência nova | #6 |
| Fontes no repositório | Os `woff2` e as licenças ficam em `fonts/` | #6 |
| React como dependência | `react` e `react-dom` em `peerDependencies`, faixa `^19`, e nunca dentro do que o pacote entrega | #8 |
| Como o CSS chega ao consumidor | Dois arquivos importados à parte, `tokens.css` e `components.css`. Sem CSS Modules nem estilo embutido. Depois ficaram quatro arquivos: `fonts.css` e `base.css` (opcional) entraram na #13 | #8, #13 |
| Prefixo das classes | `uk-` | #8 |
| Ferramenta de build, formato e tipos | Vite em modo biblioteca, só ESM, tipos gerados pelo `tsc` com reescrita das extensões `.ts` | #8 |
| Acessibilidade em componentes | axe com jsdom e Testing Library. Não confere contraste nem tamanho de alvo, porque o jsdom não faz layout | #8 |
| Entrada do pacote | `main`, `types` e `exports` apontam para a biblioteca gerada. A entrada pública (vazia na #8) passa a exportar os 8 componentes e os tipos `IconName` e `IconSize` (mesclado na #9) | #8, #9 |
| Movimento reduzido | Duas vias: o atributo `data-motion="reduced"` na raiz, que manda, ou, sem o atributo, a preferência do sistema. Mesmo modelo do tema | #9 |
| `AvailabilityBadge` | Vira `Badge`, com os tons `success`, `warning` e `danger` | #9 |
| Ícones de marca | `github` e `linkedin` ficam fora do kit (23 ícones) | #9 |
| Peso das dependências | `node_modules` de cerca de 61 MB para cerca de 149 MB | #8 |

## Decisões abertas

As marcadas como resolvidas foram fechadas pela issue #4 ou pela #8. As demais ainda precisam de resposta antes da etapa seguinte.

### Tokens

- **Movimento nos tokens.** Entra no arquivo de tokens? Hoje as durações vivem só no CSS dos componentes. Ver [Pontos a revisar](Pontos-a-revisar).
- **Camadas.** Só valores brutos e papéis, ou também tokens por componente?
- **Contraste aumentado.** Haverá terceira variante de tema?
- **Títulos fluidos (resolvido, #59).** O arquivo de tokens traz `display`, `h1` e `h2` em `clamp()`, com os valores do portfólio: `clamp(2.5rem, 6vw, 3.5rem)`, `clamp(1.875rem, 4vw, 2.5rem)` e `clamp(1.5rem, 3vw, 1.75rem)`. Ver [Tipografia](Fundamentos-Tipografia).
- **Esquema de cores do navegador.** Declarar `color-scheme` no tema escuro para as barras de rolagem e controles nativos.

### Tema

- **Quem controla a troca (resolvido, #47).** O kit oferece o [ThemeToggle](Componente-ThemeToggle) e o [MotionToggle](Componente-MotionToggle). O kit aplica `data-theme` e `data-motion` na raiz; guardar a escolha é de quem usa o kit.

### Componentes

- **React como dependência (resolvido, #8).** `peerDependencies` com `^19`.
- **Como o CSS chega ao consumidor (resolvido, #8).** Um arquivo CSS importado à parte para os tokens e outro para os componentes. Depois ficou em quatro arquivos, com `fonts.css` e `base.css` (opcional), na [issue #13](https://github.com/felipe-sant/ui-kit/issues/13).
- **Prefixo das classes (resolvido, #8).** `uk-`.
- **Nome do namespace e das exportações.** O design system usa `Portfolio`.
- **`AvailabilityBadge` (resolvido, #9).** Virou `Badge` com tons.
- **Quais componentes entram na primeira versão (resolvido, #9).** Os 8 do design system. O que mais pode entrar está em [Componentes que faltam](Componentes-que-faltam).
- **A regra de acessibilidade nos componentes (resolvido, #8).** O axe com jsdom cobre a estrutura e os nomes acessíveis, mas não contraste nem tamanho de alvo. Isso fica com a revisão visual até haver navegador real.

### Entrega

- **Lista de arquivos, proteção contra publicação e Node mínimo (resolvido, [issue #4](https://github.com/felipe-sant/ui-kit/issues/4)).** O pacote publica só os estilos dos tokens, as fontes com suas licenças e a licença do projeto. Não está mais marcado como privado: o manifesto fixa a etiqueta `next` e o acesso público, e a publicação de verdade é feita só pelo dono. Tem licença MIT e Node mínimo `^22.22.2 || >=24.15.0` (mínimo de desenvolvimento). Um teste confere a lista exata. A lista passou a incluir o guia de uso e o histórico de mudanças.
- **Fontes no pacote (resolvido).** O pacote inclui os `woff2` e as licenças.
- **Ferramenta de build, formato e tipos (resolvido, #8).** Vite em modo biblioteca, só ESM, e `.d.ts` gerados pelo `tsc`.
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
5. **Preparar o kit para componentes React (issue #8):** React 19, build, estilos, prefixo `uk-` e testes. (mesclado)
6. **Portar os 8 componentes (issue #9)**, com testes primeiro e acessibilidade verificada. (mesclado)
7. **Publicar** a pré-versão `1.1.0-rc.1` com a etiqueta `next` (issue #20): manifesto pronto; a publicação é do dono.
8. **Migrar o portfólio** para o pacote e remover a cópia local.
9. **Componentes novos**, só quando houver o primeiro uso real.

## Pedidos ao claude-kit

O ui-kit é um **pacote publicado**, e o kit de agentes ainda não sabe disso. Foram abertas duas issues no repositório do claude-kit:

- [#190](https://github.com/felipe-sant/claude-kit/issues/190): identificar o tipo do repositório (aplicação, pacote publicado e outros).
- [#191](https://github.com/felipe-sant/claude-kit/issues/191): regras específicas para pacotes publicados (conteúdo publicado, dependências de pares, publicação acidental, versionamento, tipos e licença de arquivos de terceiros).
