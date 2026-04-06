---
aliases:
  - Retropropagação

tags:
  - Math
---
[Neural Networks - 3Blue1Brown](https://www.3blue1brown.com/topics/neural-networks)

Para cada exemplo de treino, ou batches (Estocástico)
- Compute o [Gradiente](Gradient-Descent.md) do dataset de treino de cada camada:
    - Compute o quanto ela precisaria mudar (ativar +-)
    - Avalie como alterar o valor mínimo (bias) constante
    - Avalie os pesos que levaram ao valor de ativação dela
        - Identifique quais são mais relevantes
        - Para dar mais peso a alteração desses pesos
    - Avalie também os valores da camada anterior
        - Identifique quais teriam melhorado o resultado se ativassem-se mais
        - Salve a informação para alterar os pesos dessa camada
    - Combine o resultado de todas essas alterações para modificar pesos e bias
        - Isso é uma iteração de Backpropagation para 1 exemplo
    - Tudo isso é calculado com derivadas em relação à função de custo
- Sempre usando multiplicação de matrizes ou tensores (matrizes com + Dimensões)
