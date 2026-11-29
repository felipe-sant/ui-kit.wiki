# Pontos a revisar

Inconsistências encontradas ao ler o design system. **Nada foi alterado.** São registros para decidir.

## 1. Texto corrido e texto secundário iguais no tema claro

`text-body` e `text-weak` valem `#4a4643` no tema claro. No escuro são diferentes (`#c9c4bc` e `#a8a39b`).

Efeito: no claro, o texto secundário não se distingue do corrido pela cor. O README do design system diz que `text-weak` foi **escurecido para passar contraste**, o que pode explicar o valor, mas então o papel deixa de existir no tema claro.

Pergunta: é intencional? Se sim, vale documentar. Se não, qual tom intermediário passa 4,5:1?

## 2. Borda sutil e borda forte iguais no tema escuro

`border-subtle` e `border-strong` valem `#3a3a38` no tema escuro. No claro são `#dad5cc` e `#c4beb4`.

Efeito: no escuro o botão secundário (`border-strong`) tem a mesma borda de um divisor (`border-subtle`). O papel "controle secundário" some.

## 3. Tokens de movimento não estão no arquivo de tokens

O README cita easing, 120ms, 180ms e 320ms. O arquivo de tokens não tem seção de movimento. O CSS dos componentes só define 120ms (`--dur-fast`), 700ms (spinner) e 1,4s (shimmer). As durações de 180ms e 320ms **não aparecem** nos arquivos lidos.

## 4. Nomes de fonte diferentes entre tokens e CSS

O arquivo de tokens chama as famílias de `heading`, `body` e `mono`. O CSS dos componentes lê `--font-body` e `--font-mono`. O mapeamento entre os dois não está nos arquivos lidos. Para o pacote, é preciso um passo que gere as variáveis CSS a partir do JSON (ver [Roadmap](Roadmap-do-pacote-npm)).

## 5. Tamanhos de fonte em `px` nos tokens e em `rem` no CSS

Os tokens de tipografia estão em `px`. O CSS dos componentes usa `rem`. Ver a comparação com o Dynamic Type da Apple em [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG).

## 6. Escala de espaço com saltos

Não existem `space-7`, `space-9` nem `space-11`. Pode ser intencional. Falta o registro do motivo.

## 7. Dois mecanismos de tema

O design system usa `[data-theme="dark"]`. O portfólio, segundo o registro de decisões (D22), trocava o tema só por `prefers-color-scheme`. O pacote precisa suportar os dois ou escolher.

## 8. Componente `AvailabilityBadge` com nome específico

É um selo de sucesso. Ver [AvailabilityBadge](Componente-AvailabilityBadge).

## 9. Componentes recriados à mão

Cada README de componente diz "recriado à mão a partir do repositório do portfólio". Existem duas cópias do mesmo componente. Sem um plano de migração, elas vão divergir. Ver [Roadmap](Roadmap-do-pacote-npm).

## 10. O artefato do design system não é um arquivo no repositório

Hoje o design system vive num artefato do claude.ai. Esta wiki é a primeira cópia no GitHub. Enquanto o pacote não existir, a fonte de verdade dos tokens está fora do repositório.
