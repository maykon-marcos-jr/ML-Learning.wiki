---
aliases:
  - Gradient
  - Gradient Descent
  - Gradiente
  - Gradiente Descendente

tags:
  - Math
---
O Gradiente Descendente é um algoritmo de otimização que realiza o ajuste de parâmetros de forma iterativa com o objetivo de encontrar os pesos $\theta$ que minimizam a função de interesse.
- Ou seja, a função que melhor correlaciona os dados de entrada e os de saída

O método inicia preenchendo $\theta$ com valores aleatórios
- e melhora gradualmente a cada iteração
- dando um pequeno passo de cada vez até que o algoritmo convirja para um mínimo.
    - O tamanho dos passos é definido pelo hiperparâmetro [[Learning-Rate]].
# Cálculo do Gradiente Descendente
---
Exige o cálculo da taxa de variação da função de custo $J(\theta)$ em relação a $\theta$.
- Ou seja, a derivada parcial de $J(\theta)$ em relação a $\theta$.
- Para J = Mean Squared Error:
    - $\huge J(\theta) = \frac{1}{2m} \sum\limits_{i=1}^m {( \theta*x^{(i)} - y^{(i)} )^2}$.
        - m = tamanho do lote (pode ser de 1 até o tamanho do conjunto)
    - $\huge \nabla{\theta_j} = J'(\theta_j) = \frac{1}{m} * \sum\limits_{i = 1}^m \left (\theta*x^{(i)} - y^{(i)} \right) x_j^{(i)}$.
        - A derivada parcial é sempre em relação a 1 variável, então cada $\theta_j$, $0 \leq j \leq N$, tem seu próprio valor de derivada parcial dependendo de $x_j$.
    - O gradiente para cada peso é calculado a partir da derivada parcial da função do custo naquela variável e peso
		- Ou seja, na taxa de variação do custo causada por esse peso naquele ponto
## Gradiente Descendente em Lote (Batch)
---
Atualiza os pesos do modelo só após acumular o erro médio de um lote
- Geralmente, Lotes refere-se a usar todo o conjunto como lote
- Enquanto Mini-lotes/batches é sobre dividir em subconjuntos.

Na descida do gradiente do lote, cada iteração realiza a atualização:
- $\huge \theta_j = \theta_j - \alpha * \nabla{\theta_j}$.
    - $\large \nabla{\theta_j}$ = Derivada da função de custo no ponto $x_j$.
    - $\alpha$ = [Taxa de Aprendizado](Learning-Rate.md).
    - $\theta_j$ o peso de posição _j_ na matrix de pesos $\theta$.
        - j varia de 0 a N, com N sendo o número de features
## Gradiente Descendente Estocástico
---
Atualiza os pesos a cada instância/entrada do conjunto de teste
- Inicia e seleciona uma instância aleatória do conjunto restante 
- Permite realizar o treinamento em grandes conjuntos de dados que não cabem na memória
    - out-of-core learning
- visto que apenas uma instância precisa estar na memória a cada iteração.
No out-of-core learning:
- o algoritmo carrega parte dos dados
- realiza o treinamento nesses dados
- repete o processo até que o treinamento tenha sido realizado em todo o conjunto.

Devido a sua aleatoriedade, esse algoritmo é menos regular do que o GD em Lote
- em vez de diminuir suavemente até o mínimo
- a função custo irá oscilar e diminuir na média.
- Dessa forma, os valores obtidos serão bons, mas não ótimos.
# Regularização
---
Lida com [over-fitting](Bias-Variance-Trade-Off.md) adicionando um **Termo de Regularização** à função de custo
- Ela penaliza pesos grandes, priorizando equilíbrios com pesos menores
    - Ou seja, favorece a solução mais simples
- Busca compensar a dificuldade em generalizar a partir dos dados sem reduzir o modelo, o que é útil para relações complexas
- Normalmente usada para criar modelos econômicos mesmo com muitos features (muitos features na verdade aumentam a proporção a [overfitting](Bias-Variance-Trade-Off.md))
## Regularização L1 (Lasso Regression / Tikhonov)
---
Adiciona um termo composto pelo somatório dos módulos dos pesos à função de custo
- $\huge \frac{\lambda}{2N} \sum\limits_{j=1}^N{ | \theta_j | }$.
    - $\lambda$ é a força do termo de regularização
    - N é o tamanho do conjunto de treino
- Ao gradiente de cada peso $\theta_j$, adiciona-se só $|\lambda\theta_j$|.
    - O coeficiente $\alpha$ ainda multiplica o termo de regularização
- Beneficia soluções com pesos menores
    - Gera fronteiras de solução menos abruptas
    - Faz com que os pesos tenham uma taxa constante de redução e tendam a 0
    - Ou seja, elimina features de menor importância
## Regularização L2 (Ridge Regression / Weight Decay)
---
Adiciona um termo composto pelo somatório dos quadrados dos pesos à função de custo
- $\huge \frac{\lambda}{2N} \sum\limits_{j=1}^N{(\theta_j^2)}$.
    - $\lambda$ é a força do termo de regularização
    - N é o tamanho do conjunto de treino
- Ao gradiente de cada peso $\theta_j$, adiciona-se só $(\lambda\theta_j)^2$.
- Beneficia soluções com pesos menores
    - Gera fronteiras de solução menos abruptas
    - A taxa de redução dos pesos decai quadraticamente quando tornam-se menores que 1, evitando que cheguem a 0 e features sejam descartados