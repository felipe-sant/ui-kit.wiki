# AsyncSection

Seção com título que troca entre o esqueleto, o aviso de falha com "tentar de novo" e os dados.

## Quando usar

Um bloco de página que carrega dados e precisa de título, de um esqueleto enquanto carrega e de um jeito de tentar de novo quando falha.

## Quando não usar

Quando só precisa trocar esqueleto, erro e dados, sem título nem aviso de falha: use o [SkeletonSwap](Componente-SkeletonSwap). Para um aviso de falha avulso, use o [LoadError](Componente-LoadError).

## Propriedades

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `headingId`, `title`, `headingLevel`, `hint` | como na [Section](Componente-Section) | Título (nível de 2 a 6, obrigatório) e dica opcional |
| `status` | `loading`, `error` ou `ready` | **Obrigatória** |
| `skeleton` | conteúdo | **Obrigatória.** Mostrado enquanto carrega |
| `loadingLabel` | `string` | Texto lido pelo leitor de tela enquanto carrega, como no [SkeletonSwap](Componente-SkeletonSwap) |
| `errorTitle` | `string` | **Obrigatória.** Texto principal do aviso de falha |
| `errorDescription` | `string` | Texto de apoio do aviso |
| `retryLabel` | `string` | **Obrigatória.** Rótulo do botão de tentar de novo |
| `onRetry` | função | **Obrigatória.** Chamada ao acionar o botão |
| `children` | conteúdo | Os dados. Opcional |

Nenhum texto vem do kit.

## Exemplo

```tsx
<AsyncSection
    headingId="projetos"
    title="Projetos"
    headingLevel={2}
    status={status}
    skeleton={<Skeleton shape="card" />}
    loadingLabel="Carregando projetos"
    errorTitle="Não foi possível carregar os projetos"
    retryLabel="Tentar de novo"
    onRetry={reload}
>
    {projects && <ProjectsList projects={projects} />}
</AsyncSection>
```

## Comportamento

- **Carregando:** só o esqueleto, mesmo que haja dados anteriores. **Dados:** só os dados.
- **Erro sem dados:** só o aviso de falha, entre o título e o lugar do conteúdo.
- **Erro com dados anteriores:** o aviso aparece acima dos dados, que continuam visíveis e utilizáveis. Quem usa continua passando os dados anteriores em `children` quando a nova tentativa falha. Os dados não são remontados na troca de dados para erro, então o foco que estava neles não se perde.
- **Foco depois de tentar de novo:** ao acionar o botão (clique, Enter ou Espaço), o kit chama `onRetry`. Quando o estado volta a `loading`, o foco vai ao título da seção; se a nova tentativa falha, vai ao aviso. Se o estado vai direto de erro para dados, sem passar por carregando (por exemplo, com cache), o foco também vai ao título. Uma falha que ninguém pediu, depois de uma tentativa que deu certo, não move o foco. O foco nunca fica perdido no corpo da página.
- **Primeira falha:** o aviso é anunciado como alerta e não tira o foco de onde está.
- Importar o kit não acessa a janela, e o componente sai do servidor nos três estados.

## Aparência

É a [Section](Componente-Section) com o [LoadError](Componente-LoadError) entre o título e o conteúdo, na largura do contêiner e com `space-6` abaixo. O visual do aviso é o do LoadError, sem mudança. A troca do esqueleto segue o [SkeletonSwap](Componente-SkeletonSwap).

## Acessibilidade

- A seção é uma região nomeada pelo título, como na Section.
- A falha é anunciada como alerta; o carregamento, pelo `loadingLabel`; a chegada dos dados não é anunciada.
- O botão de tentar de novo é o botão do LoadError: alcançável com Tab e acionável com Enter ou Espaço.
