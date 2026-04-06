---
aliases:
  - Cronograma de Aprendizado
  - Learning Rate
  - Learning Schedule
  - Taxa de Aprendizado
---
O hiperparâmetro que define o "tamanho do passo" no  algoritmo de [Gradiente Descendente](Gradient-Descent.md).
- Se a taxa de aprendizado for muito pequena
    - o algoritmo levará muito tempo para convergir devido ao grande número de iterações.
- Se a taxa de aprendizado for muito alta
    - o algoritmo poderá ultrapassar o mínimo, não encontrando uma boa solução.
# Cronograma de Aprendizado (Learning Schedule)
---
Reduz gradualmente a Taxa de Aprendizado conforme a função de custo aproxima-se de um mínimo
- Permite uma taxa alta para evitar mínimos locais,
- Mas ainda com precisão para não ultrapassar um mínimo encontrado
Entretanto, a velocidade de redução mantém os problemas da taxa de Aprendizado
- Se for reduzida rapidamente
    - o algoritmo poderá ficar preso em um mínimo local.
- Se reduzida lentamente
    - poderá saltar em torno do mínimo e obter uma solução insuficiente.