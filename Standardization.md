---
aliases:
  - Normalização
  - Normalization
  - Padronização
  - Scalling
  - Standardization
---
# Normalização
---
As variáveis de entrada podem ter diferentes escalas entre si e para com a saída
- Podem até estar em diferentes unidades, como Metros, Quilômetros e Reais

Nesses casos, os pesos aprendidos terão ordens de magnitude diferentes
- E os pesos maiores, além de tornarem o modelo instável, vão se sobrepor aos maiores
- Mesmo se as variáveis de maior escala não forem as mais importantes
- O efeito é menor em árvores de decisão por exemplo

Por isso, para entradas contínuas, é útil **normalizar**:
- Isto é, mapear todos os valores para o intervalo $[0, 1]$.
    - $\huge x = \frac{x – min}{max – min}$.
    - com _min_ sendo o menor valor encontrado e _max_ o maior
        - Caso novos dados contenham valores menores ou maiores, transforma-os nos limites.
- Em alguns casos, em geral com [redes neurais](Neural-Network.md), até a saída beneficia-se da normalização
# Padronização
---
Uma outra forma de resolver problemas de escala
- Mapeia os valores de forma que a média do conjunto seja igual 0 e o desvio padrão igual a 1
- $\huge x = \frac{x - u}{\sigma}$.

Costuma funcionar melhor se a distribuição dos dados for Gaussiana
- Embora haja o uso de Padronizar primeiro e normalizar depois