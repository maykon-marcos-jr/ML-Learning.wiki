---
aliases:
  - Bias
  - Overfitting
  - Over-fitting
  - Trade-off entre Viés e Variância
  - Underfitting
  - Under-fitting
  - Variance
---
Bias/Viés
- Porção do erro de generalização esperado independente da quantidade de dados
- Causado por pequenas distorções independentes entre os dados, que não sejam perfeitamente representados pelas features

Variância
- Porção do erro de generalização causada pelo ajuste a padrões específicos dos dados de treino não presentes em outros dados
# Bias-Variance-Trade-off
---
_**Otimização**_
- Ajustar um modelo para obter o melhor desempenho possível
- em termos de erros de predição para o conjunto de dados de treinamento.

_**Generalização**_
- Desempenho de um modelo treinado quando exposto a dados inéditos
    - Não há como controlar a generalização.
- Pode-se apenas ajustar (Otimizar) o modelo baseado nos dados de treinamento.

Subajuste (under-fitting):
- O modelo não é capaz de emular a relação entre os dados, não adaptando-se o bastante
- Embora ele siga a tendência geral, não respeita as nuances.
- Via de regra, um desequilíbrio entre a complexidade dos dados e do modelo, em favor dos dados.

Sobreajuste (overfitting):
- Observado quando um modelo se adapta excessivamente aos dados de treinamento
    - perdendo a capacidade de generalização para dados inéditos.
- Pode ser tanto falta de dados representativos como complexidade excessiva do modelo
    - Ou seja, desequilíbrio de complexidade nos dados e complexidade no modelo, em favor do modelo.
- De 10 features em diante, a propensão a overfitting aumenta, já que o modelo é obrigatoriamente complexo
# Teoria do Aprendizado Estatístico
---
Encontra explicações estatísticas para o empirismo do aprendizado de máquina
- Permite correlacionar a performance no conjunto treino (junto a outras métricas) com o erro esperado de generalização.
- Chamada também de aprendizado estatístico
## Lemas
---
1. *Union Bound*/Limite da desigualdade da União
    1. $P(A_1 \cup A_2 \ldots \cup A_k) \leq P(A_1) + \ldots + P(A_k)$.
    2. A probabilidade de 2 eventos acontecerem juntos é menor ou igual à soma de acontecerem separados
2. *Chernoff Bound*/Desigualdade de *Hoeffding*:
    1. para $Z_1, \ldots, Z_m$ independentes e identicamente distribuídas (IID), aleatoriamente tiradas de uma distribuição de _Bernoulli($\phi$) [^1]_:
        1. $\huge P(| \phi - \hat{\phi} | > \gamma) \leq 2 e^{-2\gamma^2 m}$.
            1. $\large \hat{\phi} = \dfrac{1}{m}\sum\limits_{i=1}^m{Z_i}$.
                1. A média real dos valores aleatórios $Z_i$, enquanto a $\phi$ é a média esperada de uma distribuição de _Bernoulli_.
            2. $\large \gamma$: parâmetro fixo maior que 0.
    2. Ou seja, A probabilidade da diferença entre o valor médio esperado $\phi$ e o real $\hat{\phi}$ (obtida com $m$ entradas) ser maior que um certo parâmetro $\gamma$ é menor ou igual a $\large \dfrac{2}{e^{2 \gamma^2 m}}$.
        1. Então, quanto maior o erro de predição ($\gamma = |\phi - \hat{\phi}|$) e quanto maior o conjunto usado para estimar a média ($m$), menor a probabilidade $P(| \phi - \hat{\phi}| > \gamma)$.
        2. Similar a: quanto mais vezes jogar uma moeda para cima, maior a probabilidade da distribuição cara ou coroa ser 50% e menor a chance de ser muito diferente disso.
## ERM: Empirical Risk Minimization
---
1. $\large S = \set{(x^{(i)}, y^{(i)}; 1 \leq i \leq m)}$.
    1. Conjunto de treino com m exemplos IID retirados de uma distribuição probabilística $\mathcal{D}$, ou seja: $S \sim \mathcal{D}$.
    2. $y \in \set{0, 1}$.
        1. Problema de classificação binária
        2. Para simplificar, mas generaliza para multi-class
2. $\huge \hat{\epsilon}(h) = \dfrac{1}{m} \sum\limits_{i=1}^{m} { (1 \set{h(x^{(i)}) \neq y^{(i)} })}$.
    1. ___Erro/Risco Empírico/de Treinamento___: A fração de exemplos que um modelo/hipótese $h$ erra no treinamento
    2. Para explicitar que é o erro para o treinamento com S, usa-se $\large \hat{\epsilon}_S(h)$.
3. $\huge \epsilon(h) = P_{(x, y) \sim \mathcal{D}} (h(x) \neq y)$.
    1. ___Erro de Generalização___.
    2. A probabilidade do modelo $h$ errar a classificação de um _novo_ exemplo que _siga_ a distribuição $\mathcal{D}$.
4. $\large \hat{\theta} = arg \min\limits_{\theta} {(\hat{\epsilon}(h_\theta))}$;
    1. Considerando uma classificação linear: $\large h_{\theta} = 1\set{\theta^T x \geq 0}$.
    2. $\large \hat{\theta}$ são os parâmetros que minimizam o risco empírico (_ERM_)
        1. É o algoritmo base do aprendizado de máquina
            1. Outros algoritmos podem ser vistos como aproximações dele
        2. O modelo/hipótese resultante é:
            1. $\large \hat{h} = h_{\hat{\theta}} = arg \min\limits_{h \in \mathcal{H}} \hat{\epsilon}(h)$.
5. $\large \mathcal{H} = \set{ h_{\theta} : h_{\theta}(x) = 1\set{ \theta^{T}x \geq 0 }, \theta \in \mathcal{R}^{n+1} \land  x \in \mathcal{X} }$.
    1. $\mathcal{H}$ é o espaço de hipóteses
        1. Todos os classificadores possíveis para $\mathcal{X}$ (domínio de entradas) on o limite de decisão é linear (nesse caso, mas generaliza).
        2. $\hat{h}$ é a hipótese que minimiza o risco empírico entre as possíveis
    2. Pode-se dizer que $\large \epsilon(h_i) = P_{(x, y) \sim D}\set{ h_i(x^{(j)}) \neq y^{(j)} }$.
        1. O erro de generalização para uma hipótese $h_i$ é a probabilidade desse modelo errar uma classificação.
### Considerando $\mathcal{H}$ finito
---
1. $\mathcal{H} = \set{h_1, h_2, ..., h_k} \iff |\mathcal{H}| = k$.
    1. $\huge P(| \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) \leq 2 e^{-2 \gamma^2 m}$.
        1. Para provar que é válido para todo $h \in \mathcal{H}$, toma-se $A_i$ como o evento no qual $| \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma$.
        2. $\large P(A_i) \leq 2 e^{-2\gamma^2 m}$.
    2. $\large P(\exists h \in \mathcal{H} : | \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) = P(A_1 \cup A_2 \ldots \cup A_k))$.
        1. A probabilidade de existir um $h$ pertencente ao universo de hipóteses tal que a diferença o erro de generalização e o empírico será maior que $\gamma$ equivale a soma das probabilidades de qualquer um dos $k$ modelos de $\mathcal{H}$ atender a esse requisito.
    3. $\large P(\exists h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) \leq \sum\limits_{i=1}^{k} {P(A_i)} \leq \sum\limits_{i=1}^{k} {2 e^{-2\gamma^2 m} }$.
        1. Union Bound.
2. A inversa (Convergência Uniforme):
    1. $\huge P(\forall h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | \leq \gamma) \geq 1 - \dfrac{2k}{e^{2\gamma^2 m}}$.
    2. Com $k$ hipóteses e $m$ exemplos, $\epsilon(h)$ estará a uma margem de erro $\gamma$ de $\hat{\epsilon}(h) \text{ para } \forall h \in \mathcal{H}$ com probabilidade de $\large 1 - \dfrac{2k}{e^{2\gamma^2m}}$.
        1. O tamanho da amostra para atingir uma performance satisfatória é chamado de _complexidade de amostra_.
    3. $\large m \geq \dfrac{1}{2\gamma^2} \cdot log(\dfrac{2k}{1 - P})$.
        1. $\large P = 1 - \dfrac{2k}{e^{2\gamma^2 m}}$.
            1. P = Probabilidade de encontrar uma solução
        2. Ou seja, o tamanho necessário para a amostra (_sample complexity_) aumenta inversamente quadrática com a margem de erro $\gamma$ tolerada mas só logarítmicamente com o número de hipóteses possíveis (associado à complexidade do problema).
    4. $\large | \hat{\epsilon}(h) - \epsilon(h) | \leq \sqrt{ \dfrac{1}{2m} log(\dfrac{2k}{1-P}) }$.
        1. Porque $| \epsilon(h) - \hat{\epsilon}(h) | \leq \gamma$.
3. Seja $\large h* = arg \displaystyle\min_{h \in \mathcal{H}}\epsilon(h)$ a melhor solução possível de $\mathcal{H}$:
    1. $\large \epsilon(h*) \leq \epsilon(\hat{h}) \leq \hat{\epsilon}(\hat{h}) + \gamma \leq \hat{\epsilon}(h*) + \gamma \leq \epsilon(h*) + 2\gamma$.
        1. O menor erro de generalização possível é $\leq$ que o erro de generalização para a hipótese $\hat{h}$ (que minimiza $\hat{\epsilon}(h)$). Ele é $\leq$ ao erro empírico de $\hat{h}$ + tolerância $\gamma$, que é $\leq$ ao erro empírico da hipótese com o menor erro de generalização somado à tolerância; que por fim será menor ou igual ao menor erro de generalização possível somado à 2 vezes a tolerância.
    2. Ou seja, o erro de generalização da hipótese que vai melhor no conjunto de treino é no máximo $2\gamma$ maior que o da melhor hipótese.
4. $\huge \epsilon(\hat{h}) \leq (\displaystyle\min_{h \in \mathcal{H}}\epsilon(h) ) + 2 \sqrt{ \dfrac{1}{2m} log (\dfrac{2k}{1 - P}) }$.
    1. Essa é a fórmula para o ___viés e variância___.
    2. Conforme o número de possíveis hipóteses aumenta:
        1. O 1º termo do erro só pode se reduzir (já que sempre se escolhe o menor erro no conjunto), esse é o __viés__.
            1. Quanto mais hipóteses testadas menor tende a ser o viés
        2. Mas o 2º termo aumenta, essa é a __variância__.
## Para $\mathcal{H}$ infinito:
---


[^1]: ___Bernoulli___: Uma distribuição para resultados binários (sucesso ou falha) de experimentos, com probabilidade de sucesso _constante_ $\phi$, cada tentativa tendo média/valor esperado = $\phi$ e variância = $1 - \phi$. Ou seja: $\large P(Z_i = 1) = \phi \land P(Z_i = 0) = 1 - \phi$.
