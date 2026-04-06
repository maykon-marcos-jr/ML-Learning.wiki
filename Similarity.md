---
aliases:
  - Distância de Padrões
  - Distância em Padrões
  - Semelhança
  - Similaridade
---
Em Machine Learning, é a distância em termos das características (features) dos objetos analisados
- Baixa Distância = Alta Similaridade
- Alta Distância = Baixa Similaridade
# Métricas de Similaridade em Processamento Digital de Imagens
---
Não existe algoritmo "bala-de-prata", que funcione bem para qualquer tipo de dado
- Especialmente em visão computacional, por causa do número de combinações possíveis
- Cada espaço de cor usa formas diferentes de representar a luminosidade e cores
Existem métricas específicas para o espaço de cores
- Norma vetorial em RGB, HSV, CIE-Lab
- Distância Cônica no HSV
- CIE-Lab94, CIE-Lab2000, LabCMC
- Distância Estatística N-dimensional no espaço de Mahalanobis, Mahalanobis-Taguchi, Bhattacharya, ...
- Norma de Frobenius, Kullback-Leibler, ... 
## Distância Euclidiana
---
Baseada em Pitágoras
- Entre 2 coordenadas (_x_, _y_) em um plano N-dimensional:
    - $\Huge \sqrt{\displaystyle\sum_{i=1}^N{(x_i - y_i)^2}}$ .
    - Também chamada norma vetorial simples, 2-Norm e Norma L2, e representada como $||x - y||$
    - Exponenciais e raízes são custosas computacionalmente
- Coloca todas as dimensões/features na mesma escala e com o mesmo peso
    - Costuma-se aplica-se normalização (usar o mínimo como 0 e o máximo como 1 e por o resto entre [0, 1]) nas features

**Distância Escalada**:
- Dá pesos $\sigma$ diferentes às dimensões/features
    - Não é medida como uma reta, para tratar de um problema com irregularidade espacial
    - $\Huge \sqrt{\displaystyle\sum_{i=1}^N{\frac{(x_i - y_i)^2}{\sigma_i^2}}}$.

## Distância de Minkowski
---
Radicaliza a Distância Euclidiana para usar potências P e raiz P
- Entre 2 coordenadas (_x_, _y_) em um plano N-dimensional:
    - $\Huge \sqrt[P]{\displaystyle\sum_{i=1}^N {{(x_i - y_i)^P}}}$ .
- Também chamada de P-Norm

## Distância de Hamming
---
Mede a distância contando número de bits diferentes (mismatch count)
- Criada para vetores binários,
- Usada para vetores de features categóricas
    - Onde o que importa é se são iguais ou não

## Distância de Manhattan
---
Soma as diferenças escalares (absolutas) entre os valores na mesma posição dos 2 vetores
- Para vetores de tamanho N e coordenadas (_x, y_):
    - $\Huge \sum{_{i=1}^N}{|x_i - y_i|}$.
- Também chamada de _Norma L1_, _Hamming Estendido_ e _Hamming +_:
    - Serve para vetores não binários
    - Mais útil em Reconhecimento de Padrões
    - Baseada em como alguém se deslocaria em Nova York
- Ainda é bem mais rápido de calcular do que a Euclidiana

## Distância de Mahalanobis
---
Leva em consideração a distribuição dos conjuntos de dados
- Baseada na Covariância entre cada componente
    - Também chamada de distância estatística
    - Variância é o quanto cada elemento dos vetores varia em relação à média
        - $\large Var(X) = \frac{1}{N-1} (\displaystyle\sum_{i=1}^N{(x_i - E(X))^2})$; em que E(X) é a média (valor mais provável) dos valores em X
    - Covariância é o grau de independência entre os vetores comparados
        - $Cov(X, Y) = E[(X - E(X))(Y - E(Y))]$;
        - $Cov(X, Y) = E[X*Y - X*E(Y) - Y*E(X) + E(X)*E(Y)]$;
    - Ainda usa a Distância Euclidiana, mas com a covariância sendo usada de ponderador
- Mede a similaridade entre coordenadas no feature-space
    - $\huge d_{M\sigma^2}(x, y) = ||x - y||_A = \sqrt{(x - y)^T \cdot A^{-1} \cdot (x - y)}$.
    - $A_2 = \begin{bmatrix} var(x) & cov(x, y) \cr cov(x, y) & var(y) \end{bmatrix}$.
    - $A_3 = \begin{bmatrix} var(x) & cov(x, y) & cov(x, y, x) \cr cov(x, y) & var(y) & cov(y, z) \cr cov(x, z) & conv (y, z) & var(z) \end{bmatrix}$.
    - ...
- Pode ser usada:
    - De um centro de distribuição aos pontos
    - Ponto a ponto
    - Ponto em relação a múltiplos conjuntos
### Distância Polinomial de Mahalanobis
---
Gera novos espaços dimensionais a partir dos features iniciais
- $X = \{x_1, x_2\} => X_{2ª\ ordem} = \{x_1, x_2, x_1^2, x_2^2, x_1*x_2\}$
$$
\huge
d_{PM}(X, Y) = d_{M\sigma^2}(X, Y) + \displaystyle\sum_{i=1}^{L-1}{d_{M\sigma^2}(g_l^x, g_l^y)}
$$
- $g_l^x = \begin{pmatrix} x_1, & _{...}, & x_k, & x_1^2, & _{...}, & x_k^2, & x_1x_2, & x_1x_3, & _{...}\ \end{pmatrix}$.
- $g_l^y = \begin{pmatrix} y_1, & _{...}, & y_k, & y_1^2, & _{...}, & y_k^2, & y_1y_2, & y_1y_3, & _{...}\ \end{pmatrix}$.
## Similaridade Coseno
---
Considera a _Orientação_ ao invés da Magnitude
- Vetores com a mesma orientação tem similaridade = 1
- $\Huge \frac{X \cdot Y}{||X|| * ||Y||} = \frac{\displaystyle\sum_{i=1}^N {x_i * y_i}}{\sqrt{\displaystyle\sum_{i=1}^N {x_i^2}} \sqrt{\displaystyle\sum_{i=1}^N y_i^2}}$.
- Muito usada para geração de imagens
## Similaridade Jaccard
---
Mede a similaridade entre objetos, que podem ser pontos ou vetores
- Para conjuntos, é o número de elementos em comum
- $\huge J(A, B) = \frac{|A \cap B|}{|A \cup B|} = \frac{|A \cap B|}{|A| + |B| - |A \cap B|}$
# Classificações Métricas
---

## K-Nearest Neighbor
---
**Nearest Neighbor**:
Classifica um novo elemento baseado na distância entre ele e os outros elementos do conjunto pré-classificado
- Ou seja, a classe do novo elemento será igual à do elemento mais próximo a ele
- Se o número de exemplos pré-classificados for estatisticamente relevante:
    - A performance tende a ser equivalente a um Classificador de Bayes / Bayesiano
- A métrica de distância é escolhida conforme o problema 
**K-Nearest Neighbor (KNN)**:
- Usa não apenas o elemento pré-classificado mais próximo, mas sim uma votação com os K mais próximos
    - A K-lista é mais fácil de implementar se comparada a um raio cartesiano
    - Independe da dispersão de dados
- Normalmente, a classe escolhida é a mais frequente entre os K vizinhos mais próximos
    - Mas o critério de votação pode ser adaptado ao problema, ao valor de K e a como a K-lista se organiza
- 