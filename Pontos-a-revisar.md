# Pontos a revisar

Inconsistências encontradas ao ler o design system. Os itens marcados como resolvidos foram fechados; nos demais **nada foi alterado** e são registros para decidir.

## 1. Texto corrido e texto secundário iguais no tema claro (resolvido)

`text-body` e `text-weak` valem `#4a4643` no tema claro. No escuro são diferentes (`#c9c4bc` e `#a8a39b`).

Efeito: no claro, o texto secundário não se distingue do corrido pela cor. O README do design system diz que `text-weak` foi **escurecido para passar contraste**, o que pode explicar o valor, mas então o papel deixa de existir no tema claro.

Resolvido na [issue #9](https://github.com/felipe-sant/ui-kit/issues/9): `text-weak` no tema claro passou a `#565250`, um degrau abaixo de `text-body`. A decisão é do usuário e a alteração está na branch da #9, em revisão. Até o pull request ser mesclado, o valor que vale na `main` continua `#4a4643`.

## 2. Borda sutil e borda forte iguais no tema escuro (resolvido)

`border-subtle` e `border-strong` valem `#3a3a38` no tema escuro. No claro são `#dad5cc` e `#c4beb4`.

Efeito: no escuro o botão secundário (`border-strong`) tinha a mesma borda de um divisor (`border-subtle`). O papel "controle secundário" sumia.

Desde a [issue #24](https://github.com/felipe-sant/ui-kit/issues/24), o botão secundário usa `border-control` (3:1 sobre o fundo da página nos dois temas), e `border-strong` ficou como borda decorativa.

Resolvido na [issue #9](https://github.com/felipe-sant/ui-kit/issues/9): `border-strong` no escuro passou a `#69655f`, com 3:1 sobre o fundo da página. A alteração está na branch da #9, em revisão; até o merge, a `main` mantém `#3a3a38`.

## 3. Tokens de movimento não estão no arquivo de tokens

O README cita easing, 120ms, 180ms e 320ms. O arquivo de tokens não tem seção de movimento. O CSS dos componentes só define 120ms (`--dur-fast`), 700ms (spinner) e 1,4s (shimmer). As durações de 180ms e 320ms **não aparecem** nos arquivos lidos.

## 4. Nomes de fonte diferentes entre tokens e CSS (resolvido)

O arquivo de tokens chama as famílias de `heading`, `body` e `mono`, e o CSS dos componentes lê `--font-body` e `--font-mono`. A geração do CSS ([PR #5](https://github.com/felipe-sant/ui-kit/pull/5)) produz `--font-heading`, `--font-body` e `--font-mono`, e foi conferido que todas as variáveis que o CSS dos componentes lê existem no resultado.

## 5. Tamanhos de fonte em `px` nos tokens e em `rem` no CSS (resolvido)

Os tamanhos de texto do arquivo de tokens do repositório estão em `rem`. A decisão ficou registrada no [Roadmap](Roadmap-do-pacote-npm). Para a comparação com o Dynamic Type da Apple, ver [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).

## 6. Escala de espaço com saltos

Não existem `space-7`, `space-9` nem `space-11`. Pode ser intencional. Falta o registro do motivo.

## 7. Dois mecanismos de tema (resolvido no pacote)

O design system usa `[data-theme="dark"]` e o portfólio, segundo o registro de decisões (D22), trocava o tema só por `prefers-color-scheme`. O CSS gerado suporta os dois: o atributo manda, e sem ele vale a preferência do sistema.

## 8. Componente `AvailabilityBadge` com nome específico (resolvido)

No kit virou o `Badge`, com os tons de sucesso, aviso e perigo. Ver [Badge](Componente-Badge).

## 9. Componentes recriados à mão

Cada README de componente diz "recriado à mão a partir do repositório do portfólio". Existem duas cópias do mesmo componente. Sem um plano de migração, elas vão divergir. Ver [Roadmap](Roadmap-do-pacote-npm).

## 10. O artefato do design system não é um arquivo no repositório

Hoje o design system vive num artefato do claude.ai. Esta wiki é a primeira cópia no GitHub. Enquanto o pacote não existir, a fonte de verdade dos tokens está fora do repositório.

## 11. O catálogo confirma os itens 1 e 2 (resolvido)

No [catálogo visual](Desenvolvimento), as amostras de `text-body` e `text-weak` apareciam idênticas no tema claro, e as de `border-subtle` e `border-strong` no escuro. Os itens 1 e 2 foram resolvidos com os valores aprovados na issue #9, então o catálogo passa a mostrá-los diferentes quando a #9 for mesclada.

## 12. Contraste do botão pressionado no catálogo

O botão de tema pressionado usa a borda `brand-variant` sobre o fundo do cabeçalho do tema claro, com 2,27:1 de contraste, abaixo dos 3:1 pedidos para indicadores de estado (WCAG 1.4.11). O estado também aparece pela borda grossa e pela cor do texto. É uma decisão do designer, porque o uso está documentado no token.

## 13. Fontes declaradas em dois lugares

O arquivo de tokens lista as fontes em `type.fonts`, que nenhum código lê. O CSS do catálogo repete os `@font-face` à mão. Ou os `@font-face` passam a ser gerados dos tokens, ou `type.fonts` sai do JSON.

## 14. Nome do token sem validação de formato

A geração do CSS aceita qualquer texto como nome de token. Como a fonte é o próprio repositório o risco é baixo, mas validar o formato (letras minúsculas, números e hífen) fecharia a possibilidade de CSS inválido ou malicioso.

## 15. `color-scheme` ausente

O CSS gerado não declara `color-scheme`, então barras de rolagem e controles nativos ficam claros no tema escuro.

