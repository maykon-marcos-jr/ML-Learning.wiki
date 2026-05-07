---
aliases:
  - Aprendizado de Máquina
  - Machine Learning
  - ML

tags:
  - Fundamental-Concepts
---
# Conceitos Fundamentais
---
1. Mineração de Dados
    1. Processo de exploração e análise de conhecimento em bases de dados
    2. Conhecimento de refere-se a insights relevantes
2. Ciência de Dados
    1. Estuda e _aplica ferramentas_ para **derivar** insights de dados
    2. Meios automáticos e semiautomático
    3. Confluência de Técnicas Computacionais, Validação Estatística Multivariada e Domínio do Problema; entre outras (não há consenso de quantas e quais)
    4. Possui uma grande proximidade com Mineração de Dados, sendo até intercambiadas
---
1. Inteligência Artificial
    1. Uma área da Computação em que encontram-se algoritmos que buscam imitar a forma de pensar humana ao invés de algoritmos mecânicos e exatos.
2. Aprendizado de Máquina
    1. Estudo de algoritmos que permitem a programas de computadores evoluir automaticamente através de experiência
3. [Redes Neurais](Neural-Network.md)
    1. Um subconjunto de Modelos de Inteligência Artificial em que sua arquitetura é, ainda que não precisamente, uma inspiração fraca no funcionamento do cérebro biológico, com neurônios interconectados em rede,
    2. em que a combinação de neurônios permite conclusões mais complexas do que cada neurônio retorna isoladamente
4. Aprendizado Profundo (Deep Learning)
    1. Um subconjunto do aprendizado de máquina com [Redes Neurais](Neural-Network.md),
    2. em que múltiplas camadas de neurônios artificiais são encadeadas para permitir o reconhecimento de padrões mais complexos nos dados
    3. Um programa é dito _aprender_ da experiência **E** a respeito da classe de tarefas **T**, com alguma métrica de performance **P**, se sua performance em **T**, mensurada em **P** melhora conforme **E** .
## Introdução e conceitos iniciais
---
Sistemas Especialistas
- Codificação de regras implícitas de especialistas de domínio
    - Em termos e regras if/else
- Inviável para domínios complexos
    - Permitem mais complexidade ao usar Lógica Fuzzy
- **Não é** _Machine Learning_
### Modelagem Descritiva e Preditiva
---
**Descritiva**:
- Esclarece quais atributos mais impactam o resultado
**Preditiva**:
- Permite prever um alvo para novos registros
### Aprendizado Online ou Offline
---
**Offline**:
- Sistema é treinado com todos os dados disponíveis
- Incapaz de aprendizado incremental
    - Um novo modelo precisa ser treinado para poder substituir o anterior
- Sujeito à [[Data-Drift]]
- Treino longo e custoso

**Online**:
- Sistema treinado incrementalmente, mesmo durante o uso
    - Exemplos de dados podem oferecidos continuamente
    - sequencialmente ou em lotes pequenos
- Adaptável a cenários com flutuações de padrões
- Treinamento mais menos custoso computacionalmente
### Aprendizado Baseado em Instâncias ou em Modelo
---
Baseado em Instâncias:
- Identifica a qual classe uma nova instância pertence baseado em onde está no plano
- KNN (calcular as K instâncias mais próximas da nova e escolher a mais frequente)
Baseado em Modelos:
- Calcular e encontrar fronteiras de decisão
- Também pode usar KNN para decidir uma fronteira
### Desafios
---
Quantidade Insuficiente de Dados
- Dados insuficientes para a detecção de padrões
Dados de Treino Não-Representativos
- Classes não correspondentes ao mundo real
#### Dados de Baixa Qualidade
---
Dados com muitos erros, valores discrepantes (outliers) e ruídos
- Remover valores discrepantes, quando adequado
- Realizar novas medições
- Preencher (ou descartar exemplos com) valores ausentes
_Garbage In, Garbage Out_:
#### Atributos Irrelevantes
---
Engenharia de características (“feature engineering”)
- Seleção de características (“feature selection”)
- Extração de características (“feature extraction”)
- Criação de novas características, a partir de novos dados
#### [Bias-Variance-Trade-Off](Bias-Variance-Trade-Off.md)
---

## Fluxo de projeto de aprendizado de máquina
---

## [Regressão Linear](Regression.md) x [Regressão Logística](Classification.md)
---

## [Gradiente Descendente](Gradient-Descent.md)
---

# Teoria do Aprendizado Estatístico
---
Encontra explicações estatísticas para o empirismo do aprendizado de máquina
- Chamada também de aprendizado estatístico/

## Lemas
---
1. *Union Bound*/Limite da desigualdade da União
    1. $P(A_1 \cup A_2 \ldots \cup A_k) \leq P(A_1) + \ldots + P(A_k)$.
    2. A probabilidade de 2 eventos acontecerem juntos é menor ou igual a de acontecerem separados
2. *Chernoff Bound*/Desigualdade de *Hoeffding*:
    1. para $Z_1, \ldots, Z_m$ independentes e identicamente distribuídas (iid) e aleatoriamente tiradas de uma distribuição de *Bernoulli* ($\phi$):
        1. $P(Z_i = 1) = \phi \land P(Z_i = 0) == 1 - \phi$.
    2. $\large P(| \phi - \hat{\phi} | > \gamma) \leq 2 e^{-2\gamma^2 m}$.
        1. $\large \hat{\phi} = \dfrac{1}{m}\sum\limits_{i=1}^m{Z_i}$.
            1. A média dos valores aleatórios $Z_i$.
        2. $\gamma$: parâmetro fixo maior que 0.
    3. Ou seja, 
3. ERM: *Empirical Risk Minimization*
    1. $y \in \set{0, 1}$.
        1. Problema de classificação binária
        2. Para simplificar, mas generaliza para multi-class
    2. $S = \set{(x^{(i)}, y^{(i)}; 1 \leq i \leq m)}$.
        1. Conjunto de treino
    3. $S \sim \mathcal{D}$.
        1. S é retirado de uma distribuição probabilística $\mathcal{D}$.
    4. $\large \hat{\epsilon}(h) = \dfrac{1}{m} \sum\limits_{i=1}^{m} { (1 \set{h(x^{(i)}) \neq y^{(i)} })}$.
        1. A fração de exemplos que o modelo erra a classificação
        2. O erro/risco empírico refere-se apenas ao erro nos dados de treino.
        3. Para explicitar que é o erro para o treinamento com S:
            1. $\large \hat{\epsilon}_S(h)$.
    5. $\large \epsilon(h) = P_{(x, y) \sim \mathcal{D}} (h(x) \neq y)$.
        1. Erro de generalização
        2. A probabilidade do modelo errar a classificação de um novo exemplo da distribuição $\mathcal{D}$.
        3. Assumindo já que o novo exemplo seguirá a distribuição $\mathcal{D}$.
            1. 1 das Premissa **PAC**.
    6. $\large \hat{\theta} = arg \min\limits_{\theta} {(\hat{\epsilon}(h_\theta))}$;
        1. $\large h_{\theta} = 1\set{\theta^T x \geq 0}$.
        2. $\large \hat{\theta}$ são os parâmetros que minimizam p erro
        3. É o algoritmo base do aprendizado de máquina
    7. $\large \hat{h} = arg \min\limits_{h \in \mathcal{H}} \hat{\epsilon}(h)$.
        1. $\mathcal{H}$ é o espaço de hipóteses
        2. Para uma variável aleatória _z_, definida como $z = 1\set{h_i(x) \neq y}$, para $(x, y) \sim \mathcal{D}$.
        3. Pode-se dizer que $\large \epsilon(h_i) = P_{(x, y) \sim D}\set{ h_i(x^{(j)}) \neq y^{(j)} }$.
        4. $\large \hat{\epsilon}(h_i) = \dfrac{1}{m} \sum\limits_{j=1}^{m} {( 1\set{h_i(x^{(j)}) \neq y^{(j)}})}$.
    8. Ou seja, o erro de treinamento para a hipótese i ($\hat{\epsilon}(h_i)$) é a média de variáveis aleatórias $z_j$ amostradas IID de uma distribuição Bernoulli com valor esperado $\epsilon(h_i)$:
        1. $\huge P(| \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) \leq 2 e^{-2 \gamma^2 m}$.
        2. Para provar que é válido para todo $h \in \mathcal{H}$, toma-se $A_i$ como o evento no qual $| \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma$.
        3. $\large P(A_i) \leq 2 e^{-2\gamma^2 m}$.
        4. $\large P(\exists h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) = P(A_1 \cup A_2 \ldots \cup A_k))$.
            1. Existe um h pertencente ao universo de hipótese tal que a diferença o erro de generalização e o empírico será maior que gamma
            2. k é o número de hipóteses possíveis e m é o número de amostras
        5. $\large P(\exists h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) \leq \sum\limits_{i=1}^{k} {P(A_i)}$.
        6. $\large P(\exists h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | > \gamma) \leq \sum\limits_{i=1}^{k} {2 e^{-2\gamma^2 m} }$.
        7. A inversa:
            1. $\large P(\exists h \in \mathcal{H} | \epsilon(h_i) - \hat{\epsilon}(h_i) | \leq \gamma) \geq 1 - 2k \cdot e^{-2\gamma^2 m}$. 
            2. Convergência uniforme
            3. Com k hipóteses e m exemplos, $\epsilon(h)$ estará a uma margem de erro $\gamma$ de $\hat{\epsilon}(h) \text{ para } \forall h \in \mathcal{H}$.
            4. $m \geq \dfrac{1}{1\gamma^2} \cdot \dfrac{log 2k}{}
# [Reinforcement-Learning](Reinforcement-Learning.md)
---

# Transfer Learning
---
Reaproveita pesos aprendidos por outra [rede neural](Neural-Network.md), adaptando-os a um caso diferente. Usada muito mais em deep learning do que qualquer outra coisa.

Níveis de Transferência:
1. ___Transfer Learning___ normal:
    1. Adapta apenas as últimas camadas (e/ou a 1ª, criando uma adaptação para dados diferentes) a um novo conjunto de dados, inclusive com número de classes diferente do original
    2. Não altera o mapeamento interno de características
        1. "Congela" as camadas intermediárias
    3. Treinamento rápido
2. ___Fine Tuning___:
    1. Adapta toda a rede a um novo conjunto de dados
    2. Ajusta o mapeamento interno de características, normalmente tornando-o mais especializado
    3. Mais lento, taxa de aprendizado menor e decrescente
