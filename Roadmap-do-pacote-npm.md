# Roadmap do pacote npm

Objetivo: publicar `@felipe-sant/ui-kit` no npm, com tokens e componentes reutilizáveis, e fazer o portfólio consumi-lo.

Esta página lista **decisões em aberto**. Nenhuma foi tomada aqui. Cada uma precisa de uma resposta antes de a etapa seguinte começar.

## Estado atual

- Repositório `felipe-sant/ui-kit` com configuração de agentes e regras, guia de contribuição e modelos de issue e de pull request.
- `package.json` ainda com nome `ui-kit`, versão `1.0.0` e sem código.
- Design system em artefato, com 8 componentes, tokens em JSON e CSS.
- Esta wiki.

## Decisões abertas

### Tokens

1. **Fonte de verdade.** O JSON de tokens, ou o CSS?
2. **Como o JSON vira variáveis CSS.** Um script de build (por exemplo, Style Dictionary) ou um arquivo CSS escrito à mão?
3. **Movimento nos tokens.** Entra? (Ver [Pontos a revisar](Pontos-a-revisar), item 3.)
4. **Camadas.** Só valores brutos e papéis, ou também tokens por componente?
5. **Unidades.** Tipografia em `px` ou `rem`?
6. **Contraste aumentado.** Haverá terceira variante de tema?

### Tema

7. **Mecanismo.** Só `[data-theme]`, também `prefers-color-scheme`, ou os dois?
8. **Quem controla a troca.** O kit oferece um `ThemeToggle` ou só os tokens?

### Componentes

9. **React como dependência.** `react` e `react-dom` como `peerDependencies`? Qual faixa de versões? O artefato usa React 18 e o portfólio usa React 19.
10. **Como o CSS chega ao consumidor.** Um arquivo CSS importado à parte, CSS Modules (como no portfólio) ou estilos embutidos?
11. **Prefixo das classes.** `pf-` (de "portfólio") serve para um pacote genérico? Talvez um prefixo novo.
12. **Nome do namespace e das exportações.** O design system usa `Portfolio`.
13. **`AvailabilityBadge`.** Vira `Badge` com tons?
14. **Quais componentes entram na primeira versão publicada.** Ver [Componentes que faltam](Componentes-que-faltam).

### Entrega

15. **Fontes.** O design system pede arquivos próprios, sem CDN. O pacote **inclui** os `woff2` (peso no pacote, licença OFL permite) ou o consumidor hospeda?
16. **Ferramenta de build.** Vite em modo biblioteca, tsup, Rollup?
17. **Formato.** ESM apenas, ou ESM e CommonJS?
18. **Tipos.** Gerar `.d.ts` a partir do código, e não escrever à mão como no artefato.
19. **Documentação interativa.** Storybook, uma página própria ou só esta wiki?
20. **Publicação.** Escopo `@felipe-sant` precisa existir no npm. Processo de versão (changesets, como o portfólio?).
21. **Licença.** O repositório tem `LICENSE`. Confirmar compatibilidade com as fontes (OFL).

### Migração

22. **O portfólio passa a consumir o pacote.** Em que ordem? Começar pelos 8 componentes já existentes e apagar a cópia local.
23. **Evitar divergência.** Enquanto houver duas cópias, qual vale?

## Sugestão de ordem

Só como ponto de partida para conversar, não como decisão:

1. **Estudo e documentação** (esta wiki).
2. **Tokens:** decidir 1, 2, 5 e 7. Gerar o CSS a partir do JSON.
3. **Componentes existentes:** portar os 8, com testes primeiro (a regra do projeto), sem comentários no código.
4. **Empacotar:** decisões 9, 10, 15, 16, 17 e 18. Publicar uma versão `0.x`.
5. **Migrar o portfólio** para o pacote e remover a cópia local.
6. **Componentes novos**, só quando o portfólio ou outro projeto precisar.

## Como cada etapa vira trabalho

Cada item vira uma issue, com branch e commits no padrão do repositório (ver o guia de contribuição). Código novo segue TDD e a regra de não escrever comentários no código.
