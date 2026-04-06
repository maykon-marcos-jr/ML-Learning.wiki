---
aliases:
  - Pipeline de Processamento de Imagem
  - Pipeline de Processamento de Imagens
  - Visão Computacional Clássica
tags:
  - CV
---
Usa algoritmos específicos para cada transformação,
- Precisa de parâmetros bem específicos e sensíveis para cada caso:

| Domínio\Etapa | Filtragem e Pré-Processamento                                                                                             | Condicionamento e Simplificação                                                                                                                          | Rotulação e Descrição                                                                                                                                                                            | Interpretação e Classificação                                                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Valor         | <small>- Janelamento<br>- Transformações de Escala</small>                                                                | <small>- Limiarização<br>- Operações Matemáticas<br>- Operações Lógicas<br>- Segmentação Orientada a Pixels</small>                                      |                                                                                                                                                                                                  |                                                                                                                                                  |
| Espaço        | <small>- Eliminação de Chuvisco <br>- Morfologia Matemática <br>- Filtros de Convolução <br>- Filtros de Difusão </small> | <small>- Detecção de Bordas <br>- Segmentação por Crescimento de Regiões <br>- Segmentação Estatística <br>- Esqueletonização <br>- Slit & Merge</small> | <small>- Spacial Classifiers <br>- Redes Neurais Tradicionais <br>- Statistic Classifiers <br>- Machine Learning <br>- Rule-Based Classfiers <br>- Consistent Labeling <br>- SIFT & SURF</small> | <small>- Octrees<br>- Quadtrees<br>- Modelos de Facetas<br>- Boundary Models<br>- Gramáticas Espaciais<br>- Grafos<br>- Redes Semânticas</small> |
| Frequência    | <small>- Fourier:<br> - Filtro Passa-Alta<br> - Filtro Passa-Baixa<br> - Filtro Passa-Banda<br>- Wavelts</small>          | <small>- Fourier:<br> - Eliminação de Faixas<br> - Eliminação de Frequências<br> - Agrupamento por Faixa de frequência<br>- Wavelts IDER</small>         | <small>- Fourier: Classificação de Canais<br>- Classificação de Grupos de Coeficientes<br>- Gabor: Reconhecimento de Texturas</small>                                                            |                                                                                                                                                  |
| Transformação | Imagem -> Imagem                                                                                                          | Imagem -> Imagem                                                                                                                                         | Imagem -> Modelo                                                                                                                                                                                 | Modelo -> Modelo                                                                                                                                 |

# Domínios de Imagem
---

## Domínio do Valor
---
* leva em conta só o valor dos pixels;
    * como subtrair imagens de ruas sem carros das ruas com carros para identificar carros
* Altamente paralelizável
* Suas operações consistem em:
    1. Operações Matemáticas de Imagem com Operando Escalar
        1. Soma
            1. Soma-se um escalar a cada pixel da imagem
            2. Aumenta sua intensidade
        2. Multiplicação
            2. Multiplica cada pixel da imagem por um escalar
            3. O resultado costuma ser expresso em valor inteiro
        - * Resultados de ambas são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)
    2. Operações Lógicas de Imagem com Operando Escalar
        1. OR
            1. Realiza OR lógico entre um operando escalar e cada pixel da imagem
        2. AND
            1. Realiza AND lógico entre um operando escalar e cada pixel da imagem
        3. XOR
            1. Realiza XOR lógico entre um operando escalar e cada pixel da imagem
        4. NOT
            1. Realiza NOT lógico entre um operando escalar e cada pixel da imagem
        - * Resultados são expressos _sempre_ de forma binária (mesmo que seja 0 ou 255 ao invés de 0, 1)
    3. Operações Matemáticas de Imagem com Imagem
        1. Soma
            1. Soma-se cada pixel da imagem ao seu correspondente na outra
            2. Resultados de são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)
            3. Métodos só podem ser executados se as imagens tiverem dimensões iguais (x@y) 
        2. Multiplicação
            1. Multiplica cada pixel da imagem com seu correspondente na outra
            2. Resultado é expresso em valor inteiro
            3. Resultados de são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)
        3. Subtração
            1. Subtrai-se cada pixel da imagem ao seu correspondente na outra
            2. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
        4. Diferença Absoluta
            1. Subtrai-se cada pixel da imagem ao seu correspondente na outra
            2. Resultado expresso em valor positivo
            3. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
        5. Divisão
            1. Divide cada pixel da imagem com seu correspondente na outra
            2. Resultado é expresso em valor inteiro
            3. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
        * * A ordem dos parâmetros de entrada faz diferença
    4. Operações Lógicas de Imagem com Imagem
        1. OR
            1. Realiza OR lógico entre cada pixel da imagem com seu correspondente na outra
        2. AND
            1. Realiza AND lógico entre cada pixel da imagem com seu correspondente na outra
        3. XOR
            1. Realiza XOR lógico entre cada pixel da imagem com seu correspondente na outra
        - * Resultados são expressos _sempre_ de forma binária (mesmo que seja 0 ou 255 ao invés de 0, 1)
        * * A ordem dos parâmetros de entrada faz diferença
    5. Operações de Limiarização
        1. Limiarização Simples
            1. Limiar Acima
                1. Compara-se cada pixel da imagem com um valor limiar
                2. pixels de valor $\geq$ ao limiar recebem a cor 1, o resto a cor 2
            2. Limiar Abaixo
                2. Compara-se cada pixel da imagem com um valor limiar
                3. pixels de valor $\leq$ ao limiar recebem a cor 1, o resto a cor 2
        2. Limiarização de Faixa
            1. Limiar Dentro
                1. Compara-se cada pixel da imagem com 2 valores limiar
                2. pixels de valor $\geq$ ao limiar inferior e $\leq$ ao limite superior recebem a cor 1, o resto a cor 2
            2. Limiar Fora
                1. Compara-se cada pixel da imagem com 2 valores limiar
                2. pixels de valor $\leq$ ao limiar inferior e $\geq$ ao limite superior recebem a cor 1, o resto a cor 2
        3. Limiarização de Tolerância
            1. Limiar Acima com Histerese
                1. Compara-se cada pixel da imagem com 2 valores limiar.
                2. Pixels de valor $\geq$ ao limiar superior recebem a cor 1
                3. Pixels de valor $\leq$ ao limiar inferior recebem a cor 2
                4. Pixels entre os limiares são comparados aos seus vizinhos imediatos (vizinhança de 4 ou de 8)
                    1. Se algum vizinho estiver **acima** do limiar, recebe a cor 1
                    2. Se não, a cor 2
            2. Limiar Abaixo com Histerese
                1. Compara-se cada pixel da imagem com 2 valores limiar.
                2. Pixels de valor $\leq$ ao limiar inferior recebem a cor 1
                3. Pixels de valor $\geq$ ao limiar superior recebem a cor 2
                4. Pixels entre os limiares são comparados aos seus vizinhos imediatos (vizinhança de 4 ou de 8)
                    1. Se algum vizinho estiver **abaixo** do limiar, recebe a cor 1
                    2. Se não, a cor 2
    6. Operações Estatísticas
        1. Histograma
            1. Para cada possível valor de pixel na escala, conta-se o número de pixels com esse valor.
            2. Gera-se um vetor contendo esses valores
            3. E uma imagem representando o vetor como gráfico de barras.
        2. Histograma por Faixas
            1. Calcula-se o histograma dividindo a faixa de valores em pedaços definidos por seus limites
            2. Essas faixas fazem parte da entrada e consistem em um vetor de tuplas com os limites inferior e superior
        3. Pontos Nodais de Histograma
            1. Calcula-se o histograma e busca-se **n** fundos-de-vale no mesmo e gera-se um vetor com esses valores
                1. Todas as condições limites são parâmetros definidos pelo usuário
            2. Primeiro acham-se os picos (pontos de valor elevado onde a derivada chega a 0)
                1. Para evitar erros marginais, usam-se conjuntos de pontos próximos onde a derivada positiva e negativa, ao invés do 0 simples
            3. Depois, os vales
                1. Pontos de menor valor entre picos
                2. Se houverem faixas extensas de valores baixos, usa-se o centro delas
            4. Então, classificam-se os vales
                1. Vales muito próximos a picos são descartados,
                2. Costumam  representar variações de cor no mesmo grupo
            5. Por fim, calcula-se a área de cada segmento
                1. A área é dada pelo número de pontos
                2. Segmentos com poucos pontos são fundidos a vizinhos de tamanho suficiente
    7. Operações Combinadas
        1. Limiarização com Histograma
            1. Usa o cálculo de Pontos Nodais de Histograma para definir o limiar dinamicamente
            2. O cálculo é parametrizado para retornar apenas 1 ponto modal
## Domínio do Espaço
---
inclui a vizinhança de pixels para detectar bordas
* Operações Baseadas em:
    1. Convoluções
        1. Genéricas
        2. Morfologia Matemática
        3. Operações de Detecção de Bordas
            1. Simples
                1. Roberts
                2. Sobel
                3. Robinson
            2. Avançadas
                1. Canny
            3. Estruturas Salientes
                1. Sha'aSuha
    2. Regiões
        1. Crescimento de Regiões Simples
            1. Crescimento de Regiões com Medidas Simples
            2. Split & Merge
        2. Funcional de Mumford & Sha 
        3. Método Divisor de Águas (Watershed)

⁠## Domínio da Frequência
---
O padrão de variação de variação de valor dos pixels em vários sentidos
* necessária para identificar texturas mesmo com transição gradual de cor
⁠**Domínio da Transformação**:
---
Níveis de Abstração de imagens:
* Imagem —> Imagem, Imagem —> Model, Modelo —> Modelo
# Etapas de Processamento
---
* **Filtragem e Pré-Processamento**:
   * Buscam melhorar a qualidade de uma imagem
       * Ou realçar uma qualidade de interesse
   * são transformações Imagem —> Imagem
   * Aumentar o contraste (domínio do valor),
   * remoção de chuvisco (espaço),
   * correção de luz (frequência);
* **Condicionamento e Simplificação**:
   * A ideia é destacar apenas as qualidades de interesse
   * Também Imagem —> Imagem
* **Rotulação e Descrição**:
   * Transformações da imagem em si para um modelo abstrato com as informações pertinentes
       * Imagem —> Modelo;
       * permite descrever imagens
   * não possui transformações só de valor;
* **Interpretação e Classificação**:
   * permite raciocinar sobre imagens,
       * Modelo —> Modelo;
   * não possui transformações só de valor nem de frequência;
   * exige metadados (2.5 D)