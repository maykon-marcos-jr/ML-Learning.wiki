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
1. [[Convolution|Convoluções]]
    1. Genéricas
        - A operação é meramente multiplicar cada pixel na imagem pelo pixel equivalente no filtro, com cada passada de filtro somando seus resultados em 1 pixel de saída equivalente
        1. Detecção de Pontos Salientes
            2. Saliente é o ponto que difere muito de seus vizinhos
            3. usa-se um filtro de valor central maior que o entorno, o que o leva a aumentar valores discrepantes na matriz resultante 
            4. Pode ser usada no aumento de contraste
        2. Convolução Genérica
            2. Usa sempre matrizes de convolução de dimensões ímpares
            3. Pixel de Aplicação R: O pixel equivalente ao resultado da passada no filtro, e é sempre sob o elemento central do filtro
    2. Morfologia Matemática
        - Concentra-se na estrutura geométrica das imagens
            - Extrai informações de uma imagem cuja geometria é desconhecida aplicando convolução
            - A forma da matriz resultante terá impacto sobre o resultado
        - Aplicável em realce, filtro, segmentação, esqueletonização, ...
        - A definição da imagem é feita por um vetor bidimensional de coordenadas (x, y)
        1. Morfologia Binária
            1. Dilatação
                1. Expande uma imagem A com o Kernel B.
                2. $A \oplus B = (c | c = a + b; a \in A, b \in B)$.
                    1. $A \oplus B = B \oplus A$.
                    2. $(A \oplus B) \oplus C= A \oplus (B \oplus C)$.
                3. O kernel é sempre quadrado e seu _Hot Spot_ é sempre no centro
                    1. Ex: se o objetivo é dilatar uma linha, usa-se uma matriz quadrada com 1's na linha central e 0 no resto.
                4. Operação:
                    1. Se o pixel da imagem que corresponde ao elemento central for $\neq$ 0, copie todos os valores $\neq$ 0 do filtro para a matriz resultante
            2. Erosão
                1. Encolhe uma imagem A com o kernel B
                2. $A \ominus B = (x | x + b \in A, \forall b \in B)$.
                    1. Conjunto de translações de B que o posicionam sobre os conjuntos de pixels válidos em A
                3. Operação:
                    1. Se nenhum pixel da imagem que esteja sob os valores não nulos do filtro for 0, o pixel na posição R na imagem resultante será branco.
            3. Bound Externo
                1. $Bound_{_{EXT}}(A) = (A \oplus E) - A$.
                2. Encontra todos os pixels delimitando um objeto pelo lado de fora
            4. Bound Interno
                1. $Bound_{_{INT}}(A) = \{A - (A \theta E) \}$.
                2. Encontra o contorno interno dos objetos
            5. Gradiente Morfológico
                1. Mais uma forma de encontrar bordas, composta de Dilatação, Erosão e Subtração, em uma imagem A com kernel B.
                2. $X = (A \oplus B) - (A \theta B)$.
            6. Abertura (Opening)
                1. Suaviza o contorno de uma imagem A com kernel B
                    1. Quebra estreitos e elimina proeminências finas
                    2. Também pode remover ruídos e expandir espaços entre objetos.
                2. $A_{O} B = (A \theta B) \oplus B$.
                3. $A _O B _O B = A _O B$.
            7. Fechamento (Closing)
                1. Funde pequenas quebras, alarga golfos, preenche vazios
                    1. também removem pixels brancos com ruídos
                2. $A * B = (A \oplus B) \theta B$.
                3. $A*B*B = A*B$
                4. $¬{(A _O B)} = ¬A * B$.
        2. Morfologia não-binária
            - Pode-se usar as ideias da morfologia binária, mas operações lógicas são simuladas por conversões aritméticas (uniões viram máximos e intersecções viram mínimos, ...)
            1. Erosão de Tons de Cinza
                1. Mínimo da diferençar entre os elementos do kernel B e os pixels da imagem A em um instante
                2. $(A \theta B) = min \{A(i, j) - B(x, y) | (i, j) \in A, (x, y) \in B\}$.
                3. Algoritmo:
                    1. Posiciona-se a origem/pixel de aplicação do filtro sobre o 1º pixel da imagem que sofrerá erosão.
                    2. Obtém-se a diferença entre cada pixel do kernel e o correspondente na imagem.
                    3. Atribui ao pixel correspondente na imagem de saída o valor da menor entre as diferenças encontrada.
                    4. Repete-se os passos para todos os pixels da imagem.
            2. Erosão a Cores
                1. Realça o que é escuro
            3. Dilatação em Tons de Cinza
                1. Máximo da soma dos elementos do kernel B e os pixels da imagem A sob o kernel em um dado instante
                2. $(A  \oplus B) max \{ A(i, j) B(x, y) \quad | \quad (i, j) \in A, (x, y) \in B \}$.
                3. Algoritmo:
                    1. Posiciona-se a origem do kernel sobre o 1º pixel da imagem a ser dilatada
                    2. Obtém-se a soma de cada pixel no kernel e seu correspondente na imagem
                    3. Atribui ao pixel correspondente na imagem de saída o valor máximo entre as somas encontradas
                    4. Repete-se o processo para todos os pixels da imagem.
            4. Dilatação a Cores
                1. Acaba realçando luzes
            5. Fechamento (closing) em Tons de Cinza
                1. $f * _g(G) = (f \oplus _g G) \theta _g G$.
                2. $f * _g (G) = min _{(a \in g)} (max _{(b \in g)} f(x+a+b))$.
                    1. Só para filtro constante
            6. Abertura (opening) em Tons de Cinza
                1. $f * _g(G) = (f \theta _g G) \oplus _g G$.
                2. $f * _g (G) = max _{(a \in g)} (min _{(b \in g)} f(x-a+b))$.
                    1. Só para filtro constante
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
## Domínio da Frequência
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