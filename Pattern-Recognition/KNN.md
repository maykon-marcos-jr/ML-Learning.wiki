---
aliases:
  - K-Nearest-Neighbor
  - K-Nearest Neighbor
---
# K-Nearest Neighbor
---

# Métrica de Distância
---
**Nearest Neighbor**:
- Classifica um novo elemento baseado na distância entre ele e os outros elementos do conjunto pré-classificado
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