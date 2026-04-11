---
aliases:
  - Interpretação Probabilística da Regressão
  - Likelihood
  - Verossimilhança
---
Método usado para justificar a regressão matematicamente.

Leva em consideração um ruído aleatório (efeitos não modelados) causado por situações irreplicáveis
- $\large y^{(i)} = \theta^TX^{(i)} + E^{(i)}$.
- Assume que os valores ruído são independentes (se não poderiam ser modelados)
- Com efeito no valor final seguindo uma distribuição normal/gaussiana
    - $\huge P(E^{(i)}) = P(y^{(i)} | X^{(i)}; \theta)$.
        - A Probabilidade do erro ser $\large E_{(i)}$ é a mesma de y = $\large y_{(i)}$, dado $\large X_{(i)}$ e parametrizado por $\theta$.
- Se o erro segue uma distribuição normal, sua densidade/probabilidade é
$$\huge P(E_{(i)}) = \dfrac{1}{\sqrt{2\pi \sigma}} * e^{-(\dfrac{E_{(i)}^2}{2\sigma^2})}$$
## Verossimilhança/Coerência (Likelihood)
---
Termo usado para interpretar a função da probabilidade do erro como uma função de $\theta$
- $\huge L(\theta) = L(\theta; X, \vec{y}) = P(\vec{y} | X; \theta)$.
Como o erro é independente, pode-se escrever como:
- $\huge L(\theta) = \displaystyle\prod_{i=1}^N{P(y_{(i)} | x_{(i)} ; \theta)} = \displaystyle\prod_{i=1}^N{(\dfrac{1}{\sqrt{2\pi \sigma}} * e^{-(\dfrac{E_{(i)}^2}{2\sigma^2})})}$.

Truque Matemático (verossimilhança logarítmica): $\large l(\theta) = = log (L(\theta))$:
- $\huge l(\theta) = log (\displaystyle\prod_{i=1}^N{(\frac{1}{\sqrt{2\pi \sigma}} * e^{-(\frac{E_{(i)}^2}{2\sigma^2})}}))$.
- $\huge l(\theta) = \displaystyle\sum_{i=1}^N{log (\frac{1}{\sqrt{2\pi \sigma}} * e^{-(\frac{E_{(i)}^2}{2\sigma^2})}})$.
- $\huge l(\theta) = \displaystyle\sum_{i=1}^N{(log (\frac{1}{\sqrt{2\pi \sigma}}) + log (e^{-(\frac{E_{(i)}^2}{2\sigma^2})}}))$.
- $\huge l(\theta) = N*log (\frac{1}{\sqrt{2\pi \sigma}}) - \displaystyle\sum_{i=1}^N{(\frac{E_{(i)}^2}{2\sigma^2}})$.
- $\huge l(\theta) = N*log (\frac{1}{\sqrt{2\pi \sigma}}) - \displaystyle\sum_{i=1}^N{(\frac{1}{{2\sigma^2}}}(y_{(i)} - \theta^T x_{(i)})^2)$.
- $\huge l(\theta) = N \times log (\frac{1}{\sqrt{2\pi \sigma}}) - \frac{1}{\sigma^2} \times \frac{1}{2} \times \displaystyle\sum_{i=1}^N{(y_{(i)} - \theta^T x_{(i)})^2}$
    - Erro Médio Quadrático = $\huge\frac{1}{2N}*\displaystyle\sum_{i=1}^N{(y_{(i)} - \theta^T x_{(i)})^2}$
    - Ou seja, quanto menor a função de custo MSE, maior $l(\theta)$.