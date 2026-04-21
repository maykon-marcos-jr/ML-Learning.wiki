---
aliases:
  - Embedding
  - Feedforward
  - LLMs
  - Modelos de Linguagem

tags:
  - NLP
---
[Stanford CS336 Language Modeling from Scratch | Spring 2025 | Lecture 1: Overview and Tokenization](https://www.youtube.com/watch?v=SQ3fZ1sAqXI&list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_)
# Modelos de Linguagem
---
Usam sistemas estatísticos para prever a próxima palavra de um texto
    - Atribui uma probabilidade a cada palavra
    - Pré-treinado usando bilhões de textos sem a última palavra, tentando prever ela e recebendo feedback via [Backpropagation](Backpropagation.md)
- Geram textos quando recebem conversas de um usuário com um chatbot, e devem prever a próxima coisa que o chatbot vai dizer, iterativamente
    - Ou seja, preveem a próxima palavra, depois recebem o text original mais a palavra prevista para preverem a próxima, e assim por diante
- Eles também são treinados com RLFH (Reinforcement Learning with Human Feedback)
    - Com trabalhadores sinalizando respostas problemáticas para permitir a ele dar expostas preferidas pelos usuários
## Embeddings
---
Associam à cada token um [[Algebra Linear|vetor]] numérico
- com as coordenadas espaciais da palavra em um plano Hiper-Dimensional (12288 dimensões no GPT-3) com todas as palavras possíveis (50.257 no GPT-3)
    - Porque o processo de treinamento só funciona com valores contínuos
    - E porque, palavras com significados próximos serão ajustadas para estarem próximas nesse plano
        - Ex: distância entre 'tio' e 'tio' é próxima à 'rei' e 'rainha'
    - E a soma desses vetores gerará uma posição em um plano, e a palavra mais próxima dessa posição será a mais provável de vir depois

- Alinhamento entre palavras:
    - Dado pelo produto vetorial dos embeddings do token
        - Multiplicar cada valor pelo equivalente e somar tudo
        - Positivo se apontam em direções semelhantes, 0 se perpendiculares e negativos caso se contraponham
    - Usado para identificar proximidade ou correlações entre palavras
## [Transformers](Transformers.md) em LLMs
---
Primeiro palavras são divididas em Tokens usando embeddings
- Não leem as palavras 1 de cada vez, mas o texto todo em paralelo
- Paraleliza todas as operações
    - Em um treinamento, o modelo tenta simultaneamente prever não só a última palavra, mas as 96 (GPT-3) anteriores ao mesmo tempo
    - Isso aumenta muito a velocidade de treinamento

### Atenção:
---
Interações entre vetores de palavras próximas e distantes
- De forma que um contexto seja atribuído
    - Ex: se estava falando de máquinas, a palavra mais provável após 'modelo' é IA, mas se forem pessoas, é 'fashion'
- Há um limite para o contexto ou tamanho de vetores que ele pode codificar por vez
    -  2048 no GPT-3
- O contexto é processado entre camadas da rede
    - Gerando novos pesos para os tokens de entrada,
    - alterando a posição deles de forma a codificar o contexto

### Tipos de Matrizes
---
#### Embedding E
- Tokens e posições deles no texto
- Não necessariamente por palavra, mas também pedaços de palavras e combinações comuns de letras

#### Queries Q
- Organizam 'perguntas' específicas sobre cada tokens
- Ou seja, contém a informação de como alterar a posição do token após respondê-la
- Dimensões bem menores que os tokens

#### Keys K
- "respondem" as Queries, alinhando-se com elas

#### Keys x Queries (KxQ)
- É decidido qual Key é melhor para cada Query computado o produto vetorial de todas com todas
- E os maiores valores são validados
    - Valores maiores significam alinhamento no plano
- É necessário garantir que uma palavra nunca afeta as anteriores, para não atrapalhar o treinamento
    - Então valores abaixo da diagonal principal são tornados -oo, para a Softmax mudar para 0

#### Values V
- Outra multiplicação dos Embeddings
- Usada para fazer uma soma ponderada para cada token
    - Os pesos são os produtos vetoriais da [[Algebra Linear|matriz]] KxQ
        - Normalizados com SoftMax
    - E os valores são os da matriz V
- De forma que a eficiência de cada Query ser 'respondida' por cada Key determina o impacto de V em E
- Essa soma ponderada é finalmente adicionada aos embeddings para provocar alterações de contexto
---

$$
Attention(Q, K, V) = softmax(KxQ*\sqrt{1/dk})*V
$$
    - dk é a dimensão em KxQ, dividir pela sua raiz é bom para estabilidade numérica

- Up/Down Projection
    - Permitem ao modelo "armazenar" informações no formato de parâmetros que geram resultado provável
        - 50k no gpt-3
    - Basicamente, usa-se a Up para aumentar as dimensões, produzindo "perguntas" que vão ativar ou não um peso
        - Depois, usa ReLU para desativar baixos valores
    - E Down para trazer de volta à dimensionalidade original
    - Com isso, o modelo "armazena" relações entre dados

- ---
### Multi-attention
---
Isso tudo acima é para 1 head self-attention
- Multi-attention é o comum
    - Nele, cada head mapeia 1 tipo de influência que o contexto pode ter sobre as palavras
    - Rodados em paralelo
    - No GPT-3, são 96 por bloco 
- cross-attention é quando existem múltiplos tipos de entrada relacionados, como 2 idiomas diferentes
    - Usa o mesmo esquema de KxQ, mas agora em tipos diferentes de dados

## Rede Neural Feedforward (Multilayer Perceptron):
---
2º tipo de operação para permitir ao modelo armazenar mais padrões
- Recebe o mapeamento de contexto para então fazer a previsão

Existem múltiplas camadas de Blocos Attention e Feedforward
- No GPT-3, 96
- Elas vão incrementalmente computando as nuances de contexto

### Unembedding
---
Matriz que mapeia um vetor de contexto para as palavras possíveis
- Para todos os vetores de contexto
    - Fazendo previsões simultâneas do que viria depois dele
- Usa a função SoftMax para normalizar isso em uma distribuição de probabilidades para todos os tokens
    - Garante que todos os valores estejam entre 0 e 1
        - E que a soma deles seja 1
    - Funciona elevando 'e' aos valores e tirando a média
$$
\frac{e^{x1}}{\displaystyle\sum_{k=1}^n e^{x1}}
$$
    - Pode-se usar também um parâmetro T (temperatura)
        - Ele divide cada valor antes dele elevar a T
        - Isso faz com que probabilidades menores sejam mais levadas em consideração, o que gera 'criatividade'
$$
        \frac{e^{x1/t}}{\sum_{1}^n e^{x1/t}}
$$
        - Quanto maior T, maior a criatividade
    - Ou seja, baseado naquele vetor, qual a probabilidade de cada token ser o próximo a ser escrito