---
aliases:
  - Linear Regression
  - Regressão Linear
  - Regressão
  - Regression

tags:
  - Math
---
[Standardization](Standardization.md)

# Regressão Localmente Ponderada (LWR)
---
Uma forma de representar relações mais complexas apenas com transformações lineares
- Nem todos os conjuntos de entrada-saída podem ser bem relacionados por uma reta
- Mas nem sempre é necessário aumentar o grau do polinômio

Para isso, os coeficientes $\theta$ são re-computados localmente para múltiplos pontos de previsão ("centros de massa" que curvam a reta), usando a mesma fórmula para múltiplas classes de parâmetros $\theta$.
$$\huge Erro_{(LWR)}(\theta; x0) = \displaystyle\sum_{i=0}^N{(W_{(i;\ x0)}*(y_{(i)} - \theta^T*x_{(i)})^2)}$$

Uma escolha padrão para a função de pesos é
-- $\huge W_{(i)} = exp{(- \dfrac{||x_{(i)} - x0||^2}{2 \tau^2})}$.
    - $\huge x_{(i)}$ é a entrada sendo usada para treino
    - $\huge x0$ é o "centro de massa" que curvará a reta, e a entrada testada
    - $\huge ||x_{(i)} - x0||^2 = \sum\limits_{j=1}^m{(x_{i(j)} - x0_{(j)})^2}$.
        - m é o número de features.
        - Para facilitar as contas, o vetor retornado por $W_{(i)}$ pode ser convertido para uma matriz diagonal.
    - $\huge \tau$ é chamado de **_bandwidth_**, controla o quanto o peso do exemplo de treino se altera com a evolução do ponto x
        - Se pequeno, adapta-se muito localmente, alta variância e baixo viés
        - Se grande, pouco efeito local, alto viés, baixa variância
- Varia de 0 (máximo de diferença entre $\huge x_{(i)}\ e\ x$) a 1 ($x_{i}$ próximo ao ponto x)
- Quanto maior o peso de um ponto, mais importante será o erro produzido nesse exemplo de treino e mais o modelo se alteará para refleti-lo
    - Porque pontos próximos ao "centro" são mais relevantes.

É uma Regressão **Não Paramétrica**, porque, mesmo após o treinamento, os dados de treino devem ser mantidos para definir os pesos necessário ao uso do modelo.
- Quando se quer fazer uma previsão a partir de uma entrada x0, é necessário refazer o treino com x0 como parâmetro de peso local para priorizar as entradas do conjunto de treino que mais se assemelham a ela ao decidir os pesos
# Regressão Polinomial
---
Se a hipótese linear não for uma boa representação dos dados:
- Aplica-se uma transformação não-linear nos dados de entrada
- Como elevar ao quadrado, ao cubo, tirar a raiz, logaritmo, ...

Pode-se fazer várias transformações na mesma feature e usar todas juntos
- E ainda fazê-lo para várias features, se for uma Regressão Linear Múltipla

Como é possível, em teoria, aproximar qualquer função com um polinômio
- Também é possível aproximar qualquer relação entre entradas e saídas (que exista)