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
