# @felipe-sant/ui-kit

Wiki do projeto que vai virar o pacote npm `@felipe-sant/ui-kit`: um ui-kit reutilizável, nascido do design system do portfólio.

Esta wiki tem dois propósitos:

1. **Documentar** o design system como ele existe hoje (versão 1.0.0).
2. **Ensinar.** O projeto também é um estudo de como se constrói um ui-kit, comparando com Material 3 (Google) e Apple HIG.

## Por onde começar

| Se você quer | Leia |
| --- | --- |
| Entender os conceitos | [O que é um ui-kit](O-que-e-um-ui-kit) |
| Ver como o design system é | Fundamentos, abaixo |
| Usar um componente | [Componentes](Componentes) |
| Saber o que ainda falta | [Componentes que faltam](Componentes-que-faltam) |
| Entender por que as coisas são assim | [Aprendendo com Material 3 e Apple HIG](Aprendendo-com-Material-3-e-Apple-HIG) |
| Trabalhar no repositório | [Desenvolvimento](Desenvolvimento) |
| Saber o que vem a seguir | [Roadmap do pacote npm](Roadmap-do-pacote-npm) |

## Fundamentos

- [Cor](Fundamentos-Cor)
- [Tipografia](Fundamentos-Tipografia)
- [Espaço, forma e elevação](Fundamentos-Espaco-Forma-e-Elevacao)
- [Movimento e estados](Fundamentos-Movimento-e-Estados)
- [Temas e ícones](Fundamentos-Temas-e-Icones)
- [Conteúdo e voz](Conteudo-e-Voz)
- [Acessibilidade](Acessibilidade)

## Em uma página

- **Caráter:** quente, sóbrio, desenhado com linha e com um único acento âmbar.
- **Cor:** neutros quentes, sem branco puro. Um acento (âmbar). O degradê vertical é cor de ação.
- **Tipografia:** Bricolage Grotesque nos títulos, IBM Plex Sans no corpo, IBM Plex Mono nos rótulos.
- **Forma:** um único raio (0.3rem). Linha, não sombra.
- **Temas:** claro e escuro, definidos por papéis, não por hex.
- **Acessibilidade:** WCAG 2.2 AA, foco visível, alvo mínimo de 44px.
- **Código:** os tokens já são gerados em CSS e há um catálogo visual (mesclados na `main`). Ver [Desenvolvimento](Desenvolvimento).
- **Componentes (v1.0.0):** Button, IconButton, Icon, Chip, Badge, Spinner, Skeleton, TextField (no kit, mesclados na `main` pelo pull request #12 da issue #9).

## Origem e limites

- O design system vem do portfólio de Luiz Felipe dos Santos e foi recriado à mão a partir do repositório `portfolio-frontend`. O registro de decisões do portfólio (`D01` a `D74`) explica boa parte das escolhas.
- As comparações com Material 3 e Apple HIG têm **limites de fonte** descritos na própria página. Leia a seção de método antes de citar qualquer número.
- Não se confunda: esta wiki **descreve**. Os itens que parecem inconsistentes estão em [Pontos a revisar](Pontos-a-revisar), e nenhum foi alterado.

## Páginas

Lista completa na barra lateral.
