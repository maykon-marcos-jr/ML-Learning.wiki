---
aliases:
  - Categorização
  - Classificação
  - Classification
  - Logistic Regression
  - Regressão Logística

tags:
  - Math
---
# Funções Logísticas
---
Transformam qualquer valor de $[-\infty, +\infty]$ em um intervalo menor
- A mais comum para a Classificação Binária é a sigmoide:
    - $\huge S(x) = \dfrac{1}{1 + e^{-x}}$;
        - faz qualquer valor ficar entre 0 e 1
    - O nome Regressão  Logística vem do fato da função sigmoide ser chamada função logística e que o efeito de fazer qualquer valor mais adequado à classificação é obtido ao aplicá-la na sigmoide
    - Pode-se considerar, para um problema de classificação binária simples, que $S_\theta(x)$ menor que 0.5 representa o 0 (negativo) e maior representa a hipótese verdadeira
- O valor de saída da sigmoide é chamado de grau de confiança do modelo, já que é a probabilidade estimada para o modelo ser da classe indicada

$\huge S'(x) = \dfrac{e^{-x}}{(1 + e^{-x})^2} = \dfrac{1}{1 + e^{-x}} * (1 - \dfrac{1}{1 + e^{-x}})$
- $\huge S'(x) = S(x) * (1 - S(X)$.
## Classificação Multinomial
---
É criado um valor de saída para cada categoria
- Um vetor de K posições, 1 para cada categoria
    - A posição i contém a probabilidade de y = i
    - normalmente, a soma de probabilidades equivale a 1
    - Cada posição é a ativação de um Perceptron
- A resposta é tomada como sendo a saída de maior probabilidade
- Convenciona-se a indexar as saídas começando em 1 ao invés de 0
- Usa-se a função soft-max ao invés da sigmoide
 $$
\huge SoftMax(\theta(x)) = \huge \frac{1}{\sum\limits_{i=1}^K e^{\theta_{(i)}^T * x}} \begin{bmatrix} e^{\theta_1^T \ x} \cr e^{\theta_2^T \ x} \cr ... \cr e^{\theta_K^T \ x} \end{bmatrix}
$$
- O denominador normaliza a distribuição, garantindo que a soma do vetor seja 1
- O vetor resultante é a probabilidade da resposta de y ser cada uma das categorias
# Função de Custo
---
O calculo do erro é diferente da [Regressão](Regression.md)
- O erro medido é o quão próximo da probabilidade máxima da categoria a predição estava
    - Se a resposta era 1, quanto mais próximo de 100% menor o erro, mas se era 0, então quanto mais próximo de 0 melhor
A função mais comum para Classificação Binária é a Entropia Cruzada Binária:
$$\huge Erro(i) = - [y_i*ln(S(S_\theta(x_i))) + (1 - y_i)*ln(1 - S(S_\theta(x_i)))]$$.
    - $\huge S(x) = \frac{1}{1 + e^{-x}}$.
    - $\huge S_\theta(x) = \theta_0 * x_0 + ... \theta_N * x_N$.
- Como $y_i$ só será 0 ou 1, apenas um dos termos acrescentará ao erro:
    - E, já que a sigmoide é sempre entre 1 e 0, o logaritmo natural sempre será negativo, por isso ambos os termos são multiplicados por -1
    - Se $y_i$ = 1:
        - $(1 - y_i)$ e o segundo termo serão 0, e o 1º termo será 1
        - Quanto maior for $S_\theta(x)$, mais próximo de 1 será $S(S_\theta(x))$,
        - e mais próximo de zero será o logaritmo natural da sigmoide
        - E menor o erro
    - Se $y_i$ = 0:
        - $y_i$ será 0, sobrando só o 2º termo, que será 1
        - Quanto menor for $S_\theta(x)$, mais próximo de 0 será $S(S_\theta(x))$, especialmente para valores negativos
        - e o logaritmo natural vai aproximar-se de $-\infty$, aumentando o erro.
## Para a Classificação Multinomial, 
---
- 1{.} é a "função indicadora", em que 1{Verdade} = 1 e 1{Falso} = 0
    - Equivale a 
$$\huge Erro(\Theta) = -[\sum\limits_{i=1}^m \sum\limits_{k=1}^K 1\{y^{(i)} = k\} \ln (\dfrac{exp(\theta^{(k)T}x^{(i)})}{\sum\limits_{j=1}^K exp(\theta^{(j)T}x^{(i)})})]$$
- Somar, para cada feature, para cada possível categoria na saída, a "confiança" (probabilidade de ser k, resultado da Regressão) normalizada da probabilidade
# Interpretação Probabilística
---
Usando a [Interpretação Probabilística da Regressão](Probabilistic-Regression.md),
- y(i) será sempre igual 0 ou igual a 1, já que é categórico 
    - $\huge p(y=1 | x ; \theta) = S_\theta(x)$.
        - Quanto maior x, mais próximo de y=1
    - $\huge p(y=0 | x ; \theta) = 1 - S_\theta(x)$.
        - Quanto menor x, mais próximo de y=0
---
- $\huge L(\theta) = p(\ \vec{y} \ | X; \ \theta)$.
- $\huge L(\theta) = \prod\limits_{i=1}^N{(p(y_{(i)} | x_{(i)} ; \theta))}$.
- $\huge L(\theta) = \prod\limits_{i=1}^N{(S_\theta(x_{i}))^{y_{i}} \cdot (1 - S_\theta(x_{i}))^{1 - y_{i}})}$.
---
- $\huge l(\theta) = ln(L(\theta)) = \sum\limits_{i=1}^N{[ln(S_\theta(x_{i})^{y_{i}}) + ln ((1 - S_\theta(x_{i}))^{1 - y_{i}})]}$.
- $\huge l(\theta) = ln(L(\theta)) = \sum\limits_{i=1}^N{[y_{i}*ln(S_\theta(x_{i})) + (1 - y_{i})*ln (1 - S_\theta(x_{i}))]}$.
---
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \frac{\partial}{\partial \theta_j} \sum\limits_{i=1}^N {(y_i*ln(S_\theta(x_i)) - (1 - y_i)*ln(1 - S_\theta(x_i)))  )}$.
    - $\huge \frac{\partial}{\partial x} ln (x) = \frac{1}{x}$.
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \sum\limits_{i=1}^N {(\frac{y_i}{S_\theta(x_i)} - \frac{(1 - y_i)}{1 - S_\theta(x_i)}  )} \frac{\partial}{\partial \theta_j} S_\theta(x)$.
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \sum\limits_{i=1}^N {(\frac{y_i(1 - S_\theta(x_i)) - (1 - y_i)S_\theta(x)}{S_\theta(x_i)*(1 - S_\theta(x))})} S_\theta(x)(1 - S_\theta(x)) \frac{\partial}{\partial \theta_j} \theta^T x$.
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \sum\limits_{i=1}^N {({y_i(1 - S_\theta(x_i)) - (1 - y_i)S_\theta(x)})} x_j$.
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \sum\limits_{i=1}^N {({y_i - y_i*S_\theta(x_i) - S_\theta(x) + y_i*S_\theta(x)})} x_j$.
- $\huge \frac{\partial}{\partial \theta_j} l(\theta) = \sum\limits_{i=1}^N {({y_i - S_\theta(x) })} x_j$.
Diferente da [Regressão](Regression.md), o objetivo é maximizar a saída certa, já que isso aumenta o grau de confiança do modelo na predição certa
- $\huge \theta_j = \theta_j + \alpha*(y_i - S_\theta(x_i))x_j^{(i)}$.