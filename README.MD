# ImcApp

**Calculadora de IMC com histórico da sessão.** Projeto final da disciplina de desenvolvimento mobile da Universidade Guarulhos (UNG).

React Native · TypeScript · Expo SDK 48 · React Navigation

## Usar o aplicativo

1. Na tela de cálculo, informe a altura em **centímetros** e o peso em **quilogramas**.
2. Calcule para ver o índice e a faixa exibida pelo aplicativo.
3. Abra **Histórico** para rever os cálculos e suas datas. Faça uma nova medição para comparar as entradas.

Por exemplo, ao informar `175` e `70`, a função converte a altura para 1,75 m e calcula `70 / (1,75 × 1,75)`, aproximadamente **22,86**.

O histórico fica na memória do aplicativo. Ao reiniciar a sessão, a lista começa vazia. O projeto tem finalidade acadêmica.

## Executar no celular ou emulador

O projeto está arquivado e usa Expo SDK 48. Use um ambiente compatível com essa versão, em Android ou iOS. O alvo web não faz parte da entrega.

```sh
npm ci
npx expo start
```

Com um emulador configurado, escolha o destino no terminal do Expo. Em um aparelho físico, use um cliente compatível com o SDK do projeto.

## Caminho dos dados

| Arquivo | Função |
| --- | --- |
| [App.tsx](App.tsx) | Configura a navegação entre as telas |
| [Main.tsx](src/Main.tsx) | Coleta os valores e apresenta o resultado |
| [Calculate.ts](src/Calculate.ts) | Converte a altura, calcula o índice e define a faixa |
| [Context.tsx](src/Context.tsx) | Compartilha a lista de resultados em memória |
| [History.tsx](src/History.tsx) | Exibe as medições com datas em português |

Projeto de [Erick Thomaz](https://github.com/ErickFThomaz).
