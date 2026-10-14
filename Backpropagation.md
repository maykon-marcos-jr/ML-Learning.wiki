---
aliases:
  - Retropropagação

tags:
  - Math
---
[Neural Networks - 3Blue1Brown](https://www.3blue1brown.com/topics/neural-networks)
# Fundamentos Matemáticos
---
- $\large \langle \xi = X || \zeta = Y || \mu = z \rangle$.
O conjunto de treino é definido como:
- $\huge \set{\langle X^z Y^z \rangle | (z \in [1, m])}$.
    - $\huge X^z$: Vetor de entrada do exemplo/padrão/caso de teste _z_ apresentado à camada de entrada.
    - $\huge X_k^z$: Vetor do neurônio k do exemplo _z_ na camada de entrada
    - $\huge Y^z$: Vetor de saída obtido com o exemplo _z_ apresentado à camada de entrada
    - $\huge Y_i^z$: Vetor do neurônio _i_ do exemplo _z_ da camada de saída
- $\huge W_{ij}$: Peso da conexão indo do neurônio _j_ para o neurônio _i_
    - lê-se "peso da conexão que i recebe de j".
- $\huge h_j^z$: Entrada não ativada do neurônio _j_ para o exemplo _z_.
    - Entrada da ativação
- $\huge V_j^z$: Sinal de saída (ativação) do neurônio interno _j_ para o exemplo _z_.
- $\huge O_i^z$: Sinal de saída (ativação) do neurônio _i_ da camada de saída para o exemplo _z_.
    - o gabarito da entrada
- g: Função de ativação. Computa a ativação de um neurônio para entrada h.
# Funcionamento
---
Objetivo do treinamento supervisionado:
- Modificar os pesos das conexões da rede
- Fazendo com que a saída $Y^Z$ gerada com a entrada $X^Z$ seja o mais próximo possível da saída esperada $O^Z$; para que futuras predições correspondam à realidade.
- A performance atual é mensurada através do [erro/custo](Gradient-Descent.md#Cálculo%20do%20Gradiente%20Descendente), a discrepância entre a saída esperada e a obtida, e o treinamento visa minimizar esse erro.
    - Para isso, alteram-se cada peso com o Gradiente do erro em relação ao mesmo peso
- _Universalidade Representacional_:
    - Permite representar (e aprender) qualquer função
    - Exige ao menos 1 camada intermediária e pelo menos parte dos neurônios precisa de uma função de ativação não-linear e derivável.
    - As funções não lineares mais usadas são a tangente hiperbólica e a logística.
- Inicialmente todos os pesos tem valores aleatórios e pequenos

Para cada exemplo de treino $X^Z$:
1. A camada de entrada recebe o vetor $X^Z$.
2. Para cada camada na rede:
    1. Para cada neurônio ___j___ na próxima camada:
        1. Para cada saída de neurônio ___k___ da camada atual:
            1. o neurônio ___j___ recebe a saída do neurônio ___k___ multiplicada pelo peso $\large W_{jk}$.
        2. o neurônio ___j___ faz alguma combinação dos valores recebidos.
            1. Via de regra um somatório dos valores
        3. o neurônio ___j___ aplica função de ativação ___g___ no resultado do passo anterior
        4. o neurônio ___j___ retorna o resultado do passo anterior como sua saída
3. Ao final das camadas, calcule o erro do modelo atual e o armazena
    1. Comparando-o o vetor de saída $Y^Z$ com $O^Z$.
Ao fim do lote de treino:
4. Compute o [Gradiente](Gradient-Descent.md) de todos os erros de cada entrada em relação a cada peso da camada de saída:
    1. $\large W_{ij}^{t+1} = W_{ij}^t - \alpha * \dfrac{\partial J}{\partial W_{ij}}$.
    2. $\large \Delta W_{ij} = \alpha * \dfrac{\partial J}{\partial W_{ij}}$.
    3. $\large \Delta W_{ij} = \alpha * \sum\limits_z { [ (Y_i^Z - O_i^Z) \cdot g'(h_i^Z) \cdot V_j^Z ]}$.
5. Calcule para as outras camadas de trás para fente
    1. se a camada ___m___ tem __r__ neurônios:
    2. $\huge \Delta W^m_{pq} = \alpha \cdot \sum\limits_z {( \delta_p^{m, z} \cdot V_q^{m-1, z} )}$.
    3. $\huge \delta_p^{m, z} = g'(h_p^{m,z}) \cdot \sum\limits_r {( W_{rp}^{m+1}  \cdot \delta_r^{m+1, z} )}$.
6. Use todos os gradientes para alterar os pesos do modelo
    1. Só depois de ter calculado todos
    2. $\huge W^m_{pq} = W^m_{pq} - \Delta W^m_{pq}$ 
7. Reinicie o treinamento.