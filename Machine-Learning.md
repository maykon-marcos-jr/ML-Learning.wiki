---
aliases:
  - Aprendizado de Máquina
  - Machine Learning
  - ML
tags:
  - Discipline
---
# Avaliação
---
- AA = Atividades propostas durante o semestre para reforço do conteúdo.
- PF = Projeto final da disciplina baseado na implementação de uma solução prática utilizando os conceitos abordados.
- P1, P2 = Provas sobre os conteúdos vistos em aula.

A média final (MF) será computada seguindo a equação abaixo:
$$
MF = AA*0,1 + PF* 0,4 + (\frac{(P1+P2)}{2})*0,5
$$
# Conceitos Fundamentais
---
1. Mineração de Dados
    1. Processo de exploração e análise de conhecimento em bases de dados
    2. Conhecimento de refere-se a insights relevantes
2. Ciência de Dados
    1. Estuda e _aplica ferramentas_ para derivar insights de dados
    2. Meios automáticos e semiautomático
    3. Confluência de Técnicas Computacionais, Validação Estatística Multivariada e Domínio do Problema; entre outras (não há consenso de quantas e quais)
    4. Possui uma grande proximidade com Mineração de Dados, sendo até intercambiadas
---
1. Inteligência Artificial
    1. Uma área da Computação em que encontram-se algoritmos que buscam imitar a forma de pensar humana ao invés de algoritmos mecânicos e exatos.
2. Aprendizado de Máquina
    1. Estudo de algoritmos que permitem a programas de computadores evoluir automaticamente através de experiência
3. Redes Neurais
    1. Um subconjunto de Modelos de Inteligência Artificial em que sua arquitetura é, ainda que não precisamente, uma inspiração fraca no funcionamento do cérebro biológico, com neurônios interconectados em rede,
    2. em que a combinação de neurônios permite conclusões mais complexas do que cada neurônio retorna isoladamente
4. Aprendizado Profundo (Deep Learning)
    1. Um subconjunto do aprendizado de máquina com Redes Neurais,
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
#### Overfitting
---
Sobreajuste (overfitting):
- Observado quando um modelo se adapta excessivamente aos dados de treinamento
    - perdendo a capacidade de generalização para dados inéditos.
- Pode ser tanto falta de dados representativos como complexidade excessiva do modelo
    - Ou seja, desequilíbrio de dados e complexidade, em favor a complexidade

_**Otimização**_
- Ajustar um modelo para obter o melhor desempenho possível
    - em termos de erros de predição para o conjunto de dados de treinamento.
_**Generalização**_
- Desempenho de um modelo treinado quando exposto a dados inéditos
    - Não há como controlar a generalização.
- Pode-se apenas ajustar (Otimizar) o modelo baseado nos dados de treinamento.
## Fluxo de projeto de aprendizado de máquina
---

## [[Linear-Regression]] x [[Logistic-Regression]]
---

## [[Gradient-Descent|Gradiente Descendente]]
---

# Aprendizado por Reforço
---
Um _agente_ observa ambiente, seleciona e realiza _ações_, recebe _recompensas/penalidades_ pelos resultados obtidos e aprende uma _política_ para maximizar a recompensa, que estabelece ações para o agente realizar em uma situação