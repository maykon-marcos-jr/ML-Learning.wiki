---
aliases:
  - Domínio do Espaço

tags:
  - Classic-CV
  - CV
---
inclui a vizinhança de pixels para detectar bordas
# [[Convolution|Convoluções]]
---
## Genéricas
---
Usa sempre matrizes de convolução de dimensões ímpares
-  Pixel de Aplicação R: O pixel equivalente ao resultado da passada no filtro, e é sempre sob o elemento central do filtro
- A operação é meramente multiplicar cada pixel na imagem pelo pixel equivalente no filtro,
- com cada passada de filtro somando seus resultados em 1 pixel de saída equivalente
### Detecção de Pontos Salientes
---
Usa-se um filtro de valor central maior que o entorno, o que o leva a aumentar valores salientes na matriz resultante 
1. Saliente é o ponto que difere muito de seus vizinhos
2. Pode ser usada no aumento de contraste
## Morfologia Matemática
---
Concentra-se na estrutura geométrica das imagens
- Extrai informações de uma imagem cuja geometria é desconhecida aplicando convolução
- A forma da matriz resultante terá impacto sobre o resultado
- Aplicável em realce, filtro, segmentação, esqueletonização, ...
- A definição da imagem é feita por um vetor bidimensional de coordenadas (x, y)
### Morfologia Binária
---
#### Dilatação
---
Expande formatos em uma imagem A com o Kernel B.
1. $A \oplus B = (c | c = a + b; a \in A, b \in B)$.
    1. $A \oplus B = B \oplus A$.
    2. $(A \oplus B) \oplus C= A \oplus (B \oplus C)$.
2. O kernel é sempre quadrado e seu _Hot Spot_ é sempre no centro
    1. Ex: se o objetivo é dilatar uma linha, usa-se uma matriz quadrada com 1's na linha central e 0 no resto.
3. Operação:
    1. Se o pixel da imagem que corresponde ao elemento central for $\neq$ 0, copie todos os valores $\neq$ 0 do filtro para a matriz resultante
#### Erosão
---
Encolhe formatos em uma imagem A com o kernel B
1. $A \ominus B = (x | x + b \in A, \forall b \in B)$.
    1. Conjunto de translações de B que o posicionam sobre os conjuntos de pixels válidos em A
    2. Um kernel em forma de risco vertical eliminará riscos horzontais
2. Operação:
    1. Se nenhum pixel da imagem que esteja sob os valores não nulos do filtro for 0, o pixel na posição R na imagem resultante será branco.
#### Bound Externo
---
Funciona dilatando a imagem e subtraindo a imagem original da dilatada
1. $Bound_{_{EXT}}(A) = (A \oplus E) - A$.
2. Encontra todos os pixels delimitando um objeto pelo lado de fora
#### Bound Interno
---
Funciona erodindo a imagem e subtraindo a imagem original da erodida
1. $Bound_{_{INT}}(A) = \{A - (A \theta E) \}$.
2. Encontra o contorno interno dos objetos
#### Gradiente Morfológico
---
Mais uma forma de encontrar bordas, composta de Dilatação, Erosão e Subtração, em uma imagem A com kernel B.
1. $X = (A \oplus B) - (A \theta B)$.
2. Uma imagem dilatada e outra erodida são geradas a partir da mesma imagem e usando o mesmo kernel, com o resultado erodido sendo subtraído do dilatado
    1. Gera bordas maiores
#### Abertura (Opening)
---
Suaviza o contorno de uma imagem A com kernel B
- Quebra estreitos e elimina proeminências finas
- Também pode remover ruídos e expandir espaços entre objetos.
- É uma erosão seguida de dilatação, removendo formatos específicos e reconstituindo o resto da imagem

Propriedades:
1. $A_{O} B = (A \theta B) \oplus B$.
2. $A _O B _O B = A _O B$.
#### Fechamento (Closing)
---
Funde pequenas quebras, alarga golfos, preenche vazios
- também removem pixels brancos com ruídos
- É uma dilatação seguida de erosão,

Propriedades:
1. $A * B = (A \oplus B) \theta B$.
2. $A*B*B = A*B$
3. $¬{(A _O B)} = ¬A * B$.
### Morfologia Não-binária
---
Pode-se usar as ideias da morfologia binária, mas operações lógicas são simuladas por conversões aritméticas (uniões viram máximos e intersecções viram mínimos, ...)
#### Erosão de Tons de Cinza
---
Mínimo da diferençar entre os elementos do kernel B e os pixels da imagem A em um instante
- $(A \theta B) = min \{A(i, j) - B(x, y) | (i, j) \in A, (x, y) \in B\}$.

Algoritmo:
1. Posiciona-se a origem/pixel de aplicação do filtro sobre o 1º pixel da imagem que sofrerá erosão.
2. Obtém-se a diferença entre cada pixel do kernel e o correspondente na imagem.
3. Atribui ao pixel correspondente na imagem de saída o valor da menor entre as diferenças encontrada.
4. Repete-se os passos para todos os pixels da imagem.

***Erosão a Cores***: Realça o que é escuro
#### Dilatação em Tons de Cinza
---
Máximo da soma dos elementos do kernel B e os pixels da imagem A sob o kernel em um dado instante
- $(A  \oplus B) max \{ A(i, j) B(x, y) \quad | \quad (i, j) \in A, (x, y) \in B \}$.

Algoritmo:
1. Posiciona-se a origem do kernel sobre o 1º pixel da imagem a ser dilatada
2. Obtém-se a soma de cada pixel no kernel e seu correspondente na imagem
3. Atribui ao pixel correspondente na imagem de saída o valor máximo entre as somas encontradas
4. Repete-se o processo para todos os pixels da imagem.

***Dilatação a Cores***: Acaba realçando luzes
#### Fechamento (closing) em Tons de Cinza
---
1. $f * _g(G) = (f \oplus _g G) \theta _g G$.
2. $f * _g (G) = min _{(a \in g)} (max _{(b \in g)} f(x+a+b))$.
    1. Só para filtro constante
    2. É impossível distinguir sombras de objetos sem cores, então acaba unindo objetos à suas sombras
#### Abertura (opening) em Tons de Cinza
---
1. $f * _g(G) = (f \theta _g G) \oplus _g G$.
2. $f * _g (G) = max _{(a \in g)} (min _{(b \in g)} f(x-a+b))$.
    1. Só para filtro constante
## Operações de Detecção de Bordas
---
Definições:
- **Texturas** são variações complexas de intensidade em uma região
- **Bordas** são contornos entre objetos e fundos, indicando o limite espacial de objetos sobrepostos.
    - São também o pico da magnitude do gradiente de textura
    - Ou seja, variações abruptas de textura; encontradas pelo ___Operador de Derivada___, que será máxima nas bordas
        - Normalmente derivadas parciais, já que imagens são bidimensionais
        - $\nabla A(x, y) = \dfrac{\partial A}{\partial x}, \dfrac{\partial A}{\partial y}$
    - Podem ser _unidimensionais_ (simples mudança abrupta de intensidade baixa para alta) e _bidimensionais_ (as descontinuidades ocorrem ao longo de linhas/orientações)
- **Contornos** são linhas fechadas formadas pelas bordas de um objeto
- **Ruídos** são variações randômicas na textura causadas pelo instrumento de captura/transporte, não é mensurável precisamente , mas pode ser espresso como uma distribuição de probabilidades e desvio padrão.
    - Também pode ser _independente do sinal_ (estatisticamente independe dos dados da imagem), normalmente causado na transmissão eletrônica ou _dependente do sinal_ (pode ser espresso em função do tom no ponto da imagem)

O detector de bordas gera:
- uma imagem de gradientes
    - sempre expressa em tons de cinza
- Uma imagem de bordas
    - na qual pixels sem gradiente relevante são removidos
- Uma matriz de vetores de orientação do gradiente
    - Na posição de pixel está um valor indicando a direção principal do gradiente naquele ponto

### Convoluções Simples
---
Kernel Gaussiano (multiplica 1 matriz):
$$\huge 
G = \dfrac{1}{2*\pi*\sigma^2} * e^{\dfrac{-(\vec{x}^2 + \vec{y}^2)}{2*\sigma^2}}
$$
#### Roberts
---
Usa matrizes 2 x 2 para achar mudanças de direções em x e y
- $G_x = \begin{bmatrix} 0 & 1 \cr -1 & 0 \end{bmatrix}$.
- $G_y = \begin{bmatrix} 1 & 0 \cr 0 & -1 \end{bmatrix}$.
1. As matrizes pequenas o tornam muito rápido, mas sensível ao ruído
2. Como tem dimensões pares, a imagem resultante perderá 1 linha e coluna (normalmente preenchida s com preto)

Um pixel é parte de uma uma borda se seu gradiente for maior que o valor parâmetro
- Gradiente: $|G| = \sqrt{ G_x^2 + G_y^2 }$.
- já a direção do gradiente, *perpendicular* à direção da borda é:
    - $\alpha = \arctan{(\dfrac{G_y}{G_x})}$.
#### Sobel
---
também usa 2 máscaras para encontrar os gradientes vertical e horizontal das bordas
1. $G_x = \begin{bmatrix} 1 & 2 & 1 \cr 0 & 0 & 0 \cr -1 & -2 & -1 \end{bmatrix}$.
2. $G_y = \begin{bmatrix} 1 & 0 & -1 \cr 2 & 0 & -2 \cr 1 & 0 & -1 \end{bmatrix}$.

A computação da magnitude do gradiente é mais complexa, então costuma ser aproximada com:
1. $\large |G|= |G_x| + |G_y|$.
    1. Mais precisamente: $\large |G| = \sqrt{I_x^2 + I_y^2}$.
    2. $\large I_x$ = A imagem convolucionada pelo filtro $\large G_x$.
    3. $\large I_y$ = A imagem convolucionada pelo filtro $\large G_y$.
2. O ângulo do gradiente corresponde à direção de máxima variação na intensidade
    1. $\huge \theta(x, y) = \arctan(\dfrac{I_x}{I_y})$.

Os resultados são mais precisos e menos sensíveis ao ruído
- O módulo do gradiente é proporcional à derivada local da intensidade
- Alguns autores estendem o método de Sobel com mais matrizes,
    - seja 1 a mais para gradientes diagonais, e até 6 no total (inversas das 3 antes) para encontrar o sentido de crescimento do gradiente também
#### Robinson
---
Usa 8 máscaras
1. $\begin{bmatrix} 1 & 2 & 1 \cr 0 & 0 & 0 \cr -1 & -2 & -1 \end{bmatrix}$.
2. $\begin{bmatrix} 1 & 0 & -1 \cr 2 & 0 & -2 \cr 1 & 0 & -1 \end{bmatrix}$.
3. $\begin{bmatrix} 2 & 1 & 0 \cr 1 & 0 & -1 \cr 0 & -1 & -2 \end{bmatrix}$.
4. $\begin{bmatrix} 0 & -1 & -2 \cr 1 & 0 & -1 \cr 2 & 1 & 0 \end{bmatrix}$.
- As outras 4 matrizes são versões negadas das acima, possuindo mesma direção, mas sentido oposto como ângulo preferencial.
- O ângulo preferencial é uma seta indo do -2 ao 2

A magnitude do gradiente é o valor máximo resultante de aplicar as 8 máscaras ao pixel vizinho
1. o Ângulo do gradiente pode ser aproximado como o ângulo na linha de zeros da máscara que resulte na maior resposta

Aumenta a precisão, ao custo de mais computação; exceto para encontrar o ângulo (pode-se só escolher um dos 8 ao invés de calcular)
### Avançadas
---
**Canny**:
1. Baseado em aplicar 2 convoluções  de sentidos diferentes, seguidas de limiarização e esqueletonização.
    1. O melhor sem heurísticas complexas
    2. Existem implementações que funcionam para imagens coloridas
2. Define requisitos para detector de bordas:
    1. __Taxa de Erro__: Encontrar todas as bordas e somente bordas
    2. __Localização__: Os pixels de borda encontrada devem ser o mais próximos possível da borda real
    3. __Resposta__: Não deve associar múltiplos pixels de borda em pontos com só 1 pixel.
3. usa um filtro de convolução _f_ para uniformizar o ruído e localizar as bordas; otimizando os 3 requisitos
    1. aplicando a uniformização de gaussiana na borda, obtém-se uma variação contínua do início ao fim da borda
        1. $\large G(x) = \dfrac{1}{\sqrt{2\pi\sigma}} \mathbf{e}^{\dfrac{-x}{2\sigma}}$.
        2. $\large G(y) = \dfrac{1}{\sqrt{2\pi\sigma}} \mathbf{e}^{\dfrac{-y}{2\sigma}}$.
        3. Os valores e tamanho das máscaras de Gauss dependem da variância ($\sigma$)
    2. O ponto de "degrau" tem a inclinação máxima
        1. A derivada em x dessa continuidade tem o valor máximo na inclinação máxima e será quase coincidente com a borda original.
4. Algoritmo:
    0. Escolher o parâmetro $\huge \sigma$ e ler a imagem I
    1. Criar uma máscara de Gauss 1-D (***G***) para convolucionar I com o parâmetro $\large \sigma$. 
    2. Criar uma máscara 1-D para a 1ª derivada de Gauss em x ($G_x$) e y ($G_y$) com o parâmetro $\large \sigma$.
    3. Convolucionar I com G, percorrendo as linhas na direção x ($I_x$) e as colunas na direção y ($I_y$)
    4. Convolucionar $I_x$ com $G_x$, e $I_y$ com $G_y$; obtendo $I'_x$ e $I'_y$.
    5. O resultado em cada ponto é a combinação de $I'_x$ e $I'_y$ e cada pixel é a magnitude do resultado
### Estruturas Salientes
---
**Sha'aSuha**:
1. Busca emular a percepção humana para formatos salientes, usando uma ___Rede de Saliência___:
    1. Corrige ruídos, espaços em branco ou tremidos nas linhas
    2. também, em curvas, agrupa segmentos, suaviza e avalia a saliência
        1. A avaliação é feita a partir do comprimento e variação na curvatura
    3. Gera um __Mapa de Saliência__, exibindo a curva mais saliente
2. Conceitos:
    1. __Saliência Local__:
        1. Um elemento é destacado do fundo por suas propriedades, como Orientação, Cor e Contraste
    2. __Saliência Global__:
        1. Um conjunto de elementos locais relacionadas de alguma forma torna uma estrutura globalmente saliente
    3. ___Mapa de Saliência___:
        1. Representa locais da imagem de acordo com a saliência detectada
    4. ___Rede de Saliência___:
        1. Seu processo computacional trata os pixels de uma imagem como pontos conectados em rede
        2. Portanto, seu tamanho é proporcional ao tamanho da imagem
3. Requisitos da Rede de Saliência
    1. O tempo de detecção deve ser independente da complexidade das curvas de fundo
    2. Deve tolerar falhas e inconsistências de curvas salientes
    3. Deve requerer poucas computações
    4. As métricas de saliência devem ser preservadas mesmo frente a alterações de tamanho, posição e orientação
    5. O mapa de saliência deve destacar mesmo locais sem curvas explícitas
4. Cálculo da Saliência
    1. a função definida consegue calcular a saliência de fragmentos de uma curva
    2. gera uma rede de saliência que cresce junto ao comprimento da curva e decresce junto à variação da curvatura e quantidade de fragmentos
    3. A medida final é a soma das contribuições de cada medida de saliência dos segmentos.
    4. Para cada pixel, há um conjunto fixo de elementos de orientação que conecta o pixel aos seus vizinhos
        1. _Conjunto Virtual_: corresponde a uma área vazia na imagem
        2. _Conjunto Real_: corresponde a uma área preenchida
# Segmentação/Regiões
---
_Segmentar_ é dividir em partes, buscando simplificar o tratamento
- Na Visão Computacional, a ideia é reduzir as informações da imagem para reuniões mais ou menos homogêneas
    - gera uma "caricatura" somente com a parte relevante
    - Usada para controle de qualidade, inspeção automatizada e visão robótica.

Métodos do domínio do valor, como _Threshold_, histograma e filtros de frequência perdem informações ou deixam dados desnecessários.
- Para superar essa limitações, usar o domínio do espaço permite considerar informações sobre a vizinhança do pixel, como variância e estatísticas de agrupamento

## Crescimento de Regiões Simples
---
### Crescimento de Regiões com Medidas Simples
---
#### Conexão Simples
---
Pixels com similaridade são agrupados em regiões

Princípios de Similaridade
1. Normalização
    1. Similaridade baseada no _módulo da diferença_ com os vizinhos ou no _quadrado da diferença da média_ dos pixels na imagem serem baixos dentro do mesmo grupo
2. Desvio Padrão
    1. Pixels são agrupados de forma crescente até seu desvio padrão atingir um limiar.

#### Conexão Híbrida
---
Busca encontrar polígonos a partir de suas bordas
- Inclusive usa uma imagem de bordas (gradiente) como auxiliar
- A qualidade da técnica depende dos algoritmos de detecção de bordas utilizados.

Funcionamento
1. Para cada pixel, calcula-se a direção da borda nele
    1. Uma propriedade vetorial
    2. baseada da vizinhança K x K (a máscara)
2. Pixels marcados como borda são conectados por um arco/polígono
3. Regiões de fronteiras "fechadas" são consideradas segmentos
    1. Pode-se usar uma dilatação ou fechamento depois para casos que não forem incluídos
4. Dentro de cada região definida, aplica-se um dos métodos anteriores
### k-Médias (k-Means)
---
Método _Não-Hierárquico_:
- Baseado em **repartição**

Aplica-se quando já se possui informações sobre o número de subconjuntos distintos dentre os casos de teste
- O algoritmo em si já dedica-se a criar _k_ conjuntos tão diferentes entre si (e semelhantes internamente) quanto possível.

Também pode-se usar o __Teste-F de Fisher__ para identificar um bom ___k___
- Calcula a variância intra-grupo e inter-grupo além do coeficiente de discriminação F, de forma que a intra-grupo seja o meno possível e a inter-grupo o maior possível (_robustez_)
    - o _Teste-F_ retornará a variância inter-grupos ($S_B$) e intra-grupos ($S_W$)
        - $\huge F = \dfrac{S_B^2}{S_W^2}$.
        - $S_W$ é uma composição da variânica interna de todos os grupos envolvidos no cálculo de $S_B$.
- Um _Teste-F_ é qualquer teste estatístico que apresenta __distribuição-F__ se a hipótese nula for verdadeira
    - O mais comum é a hipótese de que populações de mesmo desvio padrão e distribuição normal terão médias iguais
        - problema básico da ANOVA (análise de variância)
    - Outro é que se 2 populações tem o mesmo desvio-padrão, serão de origem comparável
    - ** Testes-F que assumem uma distribuição normal na população normalmente são pouco robustos caso contrário
- Então:
    - Se F for acima de um _valor crítico_, para um determinado par de graus de liberdade e $\alpha$ de significância.

Método
1. Inicia-se com k conjuntos aleatórios
2. Objetos são movidos entre conjuntos visando:
    1. __Minimizar__ a variabilidade/variância __interna__ ($\sigma_i$) dos conjuntos
    2. __Maximizar__ a variabilidade/variância __externa__ ($\sigma_g$) entre conjuntos
3. Similar ao inverso da Análise de Variância (ANOVA):
    1. O teste de significância ANOVA avalia e compara a variabilidade interna e externa entre conjuntos
    2. no método k-médias, a ideia é obter um ANOVA mais significativo.

Algoritmo:
1. Padronizar os dados
    1. Cada variável deve ser descrita em termos da distância de seu valor à média que está associada
2. Escolha o número de agrupamentos ___k___.
3. Divida os casos em _k_ grupos
4. Calcule o centroide (ponto médio) de cada grupo
5. Com os dados padronizados, calcule a distância euclidiana entre caso e os centroides de cada grupo
6. Transfira o caso para o grupo cujo centroide estiver mais próximo
7. repita os passos 4, 5 e 6 até não haverem mais transferências

Características:
- Rápido
    - Mesmo precisando recalcular a média de cada grupo a cada rodada de transferências, ainda é "Linear" (depende de k também)
- Similar a um gradiente descendente,
- sem mínimos locais
## Método Divisor de Águas (Watershed)
---
Baseado em mapas de topografia (de altitude de regiões) na Geografia; usando os gradientes calculados para toda a imagem (as variações de tonalidade)
- Segmentos são organizados em ordem crescente de valor absoluto para o gradiente
    - Gradientes podem ser calculados com Sobel, Robers, Canny, ...
    - Regiões homogêneas são as regiões fundas
- Então, aplica-se a noção de "enchentes", em que emula-se uma inundação das regiões fundas, e as "bacias" formadas serão segmentos separados
    - As bacias de contenção são isoladas por gradientes fechados
- Bastante sensível a variações de tonalidade locais
    - Então um segmento muito pequeno mas de tom destacado vai ser priorizado a um bem grande mas com transição suave de tom.
- Alta performance, mesmo para 3D.

Algoritmo:
1. Define-se um limiar de "nível do mar"
    1. Um parâmetro de sensibilidade para o algoritmo
2. Inicializa-se as regiões abaixo do nível do mar
    1. Todo gradiente abaixo desse limiar é coberto pela água ao inicializar o algoritmo e então tornado 0
    2. Conecta-se os pixels através do algoritmo de _componentes conexas_:
        1. Tudo abaixo do limiar é agrupado em segmentos com outros pixels conexos e rotulado.
    3. A maioria dos segmentos não se tocarão, já que a maioria dos gradientes ainda está acima do nível do mar
3. Os outros gradientes separam a água
    1. Como possuem alturas diferentes,
    2. será emulada uma barreira virtual de altura infinita e largura 0 
    3. separando as águas de diferentes bacias de contenção
4. Incrementa-se o nível da água iterativamente
    1. Pixels cobertos pela água e ainda sem rótulo são conectados à região mais próxima e recebem o mesmo rótulo dela.
    2. Quando o nível de água atinge as barragens virtuais, fazendo a rotulação ficar ambígua (pois a largura da barreira virtual é 0), atribui-se o rótulo da região de gradiente descendente
5. O processo termina quando não houverem mais pixels sem rótulo nem pixels acima da água.

Aprimoramentos Possíveis:
1. Filtragem _a priori_:
    1. Usar uma filtragem suavizante, como convolução gaussiana, para eliminar variações localizadas, pequenos picos e gradientes aleatórios.
2. Critério de Inhomogeneidade (não-homogeneidade):
    1. Verifica o quão compatíveis 2 regiões são antes de serem unidas
    2. Existem regiões com pouca distância de gradiente, mas muito diferentes entre si
    3. Assim como regiões que uniriam-se  caso a água tivesse subido só um pouco mais, mas acabam unidas a outra menos compatível
3. Critério de Inclinação:
    1. A "água" passa mais fácil por fronteiras menos íngremes
    2. Une grandes regiões com um gradiente constante
4. Heurísticas _a posteriori_:
    1. Eliminar segmentos muito pequenos ou sem importância
## Segmentação com Grafos (FH)
---
O mais comum é o método FH (Felzenszwalb & Huttenlocher)
- Usa um grafo não direcionado G = (V, A)
- Os vértices ($v_i \in V$) são os elementos (pixels) a serem segmentados
- As arestas ($(v_i, v_j) \in A$) são pares de vértices/pixels vizinhos;
    - com pesos não negativos ($w(v_i, v_j)$)
    - Representando a medida de _dissimilaridade_ entre os vértices
        - dissimilaridade pode ser diferença de cor, textura ou outra característica local
- Uma segmentação S é uma partição de V em componentes C
    - cada $C \in S$ é uma componente conexa em um grafo $G_i = \set{V, A_i}$,
    - $A_i \subseteq A$.

O cálculo da dissimilaridade usa um predicado ***P*** para comparar a diferença entre componentes com a diferença interna de uma componente.
- $P = Dif(C) > MInt(C_1, C_2)$.

$Dif(C)$: Diferença Entre Componentes de uma Segmentação:
- $\large Dif(C_1, C_2) = \min{w(v_i, v_j)}$.
    - $\large C_1, C_2 \in V$.
    - $\large (v_i, v_j) \in A$.
    - $\large v_i \in C_1$.
    - $\large v_j \in C_2$.
- Ou seja, a menor aresta ligando as componentes

$MInt(C_1, C_2)$: Mínima Diferença Interna Entre componentes
- $MInt(C_1, C_2) = \min\set{ Int(C_1) + \tau(C_1),  Int(C_2) + \tau(C_2)}$.
- $\tau(C) = \cfrac{k}{|C|}$, onde |C| é o tamanho de C e k um parâmetro constante

$Int(C)$: Diferença Interna de uma Componente:
- $Int(C) = \max w(A_i)$.
- $A_i \in MinimumSpanningTree(C, A)$. 
        - Ou seja, a menor árvore de arestas da componente C
## Métodos Híbridos
---
### CSC: Color Structure Code
---
Um algoritmo de segmentação por crescimento de regiões
- Os pixels são organizados em ilhas hexagonais
- O elemento de código descreve uma cor

Estrutura de Armazenamento:
- Semelhante ao quad-tree
    - árvores onde cada nodo tem 4 filhos
- Ilhas compostas de __7 pixels__, __sub-ilhas__ e __sub-regiões__.
    - Compõem os elementos de código
- Pixels podem estar em mais de uma ilha, e uma ilha pode ser formada só com os pixels centrais de suas sub-ilhas
- Cada ilha possui um nível associado ao nível de suas sub-ilhas
    - Uma ilha sem sub-ilhas, com apenas pixels vizinhos, tem nível 0
        - Seus pixels ainda podem pertencer a outras ilhas de nível 0.
    - Uma ilha cujos 7 pixels são os pixels centrais de ilhas nível 0 é de nível 1, seus limites contém 37 pixels
    - E assim por diante

#### Construção de Ilhas CSC para uma imagem
---
1. Todas as ilhas organizam-se da mesma forma
    - As coordenadas deu uma ilha são as de seu pixel central
    - A 1ª ilha de cada nível, exceto os 2 últimos, tem coordenada (0, 0)
        - (0, 0) é o canto superior esquerdo, não o centro
    - São formadas ilhas para cada pixel
        - as ilhas na borda da imagem tem pixels "falsos"
2. Quando bastarem 7 ilhas para cobrir a imagem
    - Inserem-se as ilhas não começando por (0, 0), mas sim no maior ponto que acabará cobrindo ilhas que cobrem (0, 0)
    - Após cobrir a imagem com 7 ilhas, cria-se 1 ilha raiz no centro da imagem.

As coordenadas de todas as ilhas no nível _n_ ($IC(m, n)$) são calculadas por:
- Uma imagem com $2^m + 1$ x $2^m + 1$ pixels possui _m_ pixels.
- ***Para n < m - 2***
$$\huge
IC(m, n) =
\begin{align}
& \set{
(2^n \cdot 2i, 2^{n+1} \cdot 2j) \quad | \quad i, j \in \mathbb{N} \quad \land \quad 0 \leq i \leq 2^{m - n - 1} \quad \land \quad 0 \leq i \leq 2^{m - n - 2}
}
\\ & \cup \\
& \set{
(2^n \cdot (2i + 1), 2^{n+1} \cdot (2j + 1)) \quad | \quad i, j \in \mathbb{N} \quad \land \quad 0 \leq i \leq 2^{m - n - 1} \quad \land \quad 0 \leq i \leq 2^{m - n - 2}
}
\end{align}
$$
- ***Para n = m - 2***
$$\huge
IC(m, n) =
\begin{align}
& \set{
(2^n, 0), (3 \cdot 2^n, 0), (2^n, 2^m), (3 \cdot 2^n, 2^m)
}
\\ & \cup \\
& \set{
(0, 2^{n + 1}), (2^{n + 1}, 2^{n + 1}), (2^m, 2^{n + 1})
}
\end{align}
$$

- ***Para n = m - 1 (último nível)***
$$\huge
IC(m, n) = \set{(2^n, 2^n)}
$$ 
A posição de uma ilha específica em relação às coordenadas da ilha mãe:
- Ilha-Mãe = Coordenadas (x, y) =
<div style="width: 200px; height: 200px; border-radius: 50%; background-color: gray; position: relative; display: flex; align-items: center; justify-content: center;"> 
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(0%, 0%)">
    p0
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(+150%, 0%)">
    p1
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(-75%, -120%)">
    p2
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(+75%, -120%)">
    p3
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(-75%, +120%)">
    p4
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(+75%, +120%)">
    p5
    </div>
    <div style="width: 50px; height: 50px; border-radius: 50%; background-color: black; position: absolute; display: flex; align-items: center; justify-content: center; transform: translate(-150%, 0%)">
    p6
    </div>
</div>

| Sub-Posição | Coordenada X  | Coordenada X  |
| :---------: | :-----------: | :-----------: |
|     p0      |      $x$      |      $y$      |
|     p1      | $x + 2^{n+1}$ |      $y$      |
|     p2      |   $x - 2^n$   | $y + 2^{n+1}$ |
|     p3      |   $x + 2^n$   | $y + 2^{n+1}$ |
|     p4      |   $x - 2^n$   | $y - 2^{n+1}$ |
|     p5      |   $x + 2^n$   | $y - 2^{n+1}$ |
|     p6      | $x - 2^{n+1}$ |      $y$      |

#### Algoritmo
---
Fase 1: Inicialização
1. Cria-se a hierarquia de ilhas
2. Calcula-se os elementos de código para ilhas e Nível 0
    1. Distância (espaço de cores) para cada pixel
    2. Regiões homogêneas tornam-se segmentos de cores (cada segmento é um elemento de código)

Fase 2: Ligação (para cada nível)
1. 2 regiões (elementos de código baseados em cor) se _compartilharem sub-regiões comuns_, de acordo com a similaridade de cor
2. A nova região é composta dos _ponteiros das regiões_ do nível anterior
    1. Ou seja, apenas ponteiros apontando para as sub-regiões das sub-ilhas com aquela cor 
3. O processo repete-se do nível 0 até o último
    1. Exige recálculo em cada nível

Fase 3: Divisão
1. Subníveis compartilham elementos, que são um meio termo de cores
    1. Mas podem ter a média de cores em nível maior muito distante
2. Diferenças globais:
    1. Variação contínuas de cor e gradientes tênues são detectados e as regiões são divididas em novas regiões
3. Ponteiros deletados recursivamente
### RHSEG
---
Segmentação Hierárquica Recursiva, é uma evolução de 3 enfoques:
- ***HWSO***: Segmentação Hierárquica por Otimização Passo-a-Passo 
- ***HSEG***: Segmentação Hierárquica com Agrupamento Espectral
- ***RHSEG***: Segmentação Hierárquica Recursiva com Agrupamento Espectral
#### HWSO
---
Funciona usando critérios globais de dissimilaridade para juntar regiões
1. Rotula cada pixel
    1. Se houver pré-segmentação, rotula cada segmento
2. Calcule a dissimilaridade entre todos os pares de regiões adjacentes
3. Funda o par com a menor dissimilaridade globa
4. Enquanto houverem regiões a fundir, retorne ao passo 2
#### HSEG
---
Aplica agrupamento espectral ao HWSO
- Isso permite juntar regiões não adjacentes
- Gere regiões espacialmente disjuntas
- o agrupamento espectral usa um parâmetro $S_{wght}$ (coeficiente espectral) para calibrar a dissimilaridade tolerada na fusão.

Algoritmo:
1. Inicialize a segmentação
    1. rotulando cada pixel ou região
2. Calcule o critério de dissimilaridade _d_ entre todos os pares de regiões vizinhas
    1. Se $S_{wght} > 0$, calcule as dissimilaridades entre regiões não vizinhas também.
3. Defina o limiar de fusão ($T_{merge}$) como o menor _d_ encontrado entre pares de regiões adjacentes
4. Funda todos os pares adjacentes em que $d = T_{merge}$.
5. Funda pares não adjacentes em que $d \leq S_{wght} \cdot T_{merge}$.
6. Se não houver convergência (número de regiões atingiu o esperado), volte ao passo 2.
#### RHSEG
---
Reformulação recursiva do HSEG, usado pela NASA.
- Usa backtracking para evitar recalcular mapas usados anteriormente
- Especialmente para não reformular dados de inicialização nos passos de processamento.
### JSEG
---
Segmentação por quantização cromática baseada em Imagens-J
- __Imagem-J__:
    - Imagem onde cada pixel é rotulado com sua classe de cor
        - Geração de rótulos apenas no [Domínio do Valor](Value-Domain.md)
    - Usa gradação perceptual
    - Rotulagem de pixels usa uma janela espacial
        - algoritmo de quantização PGF (_per group filtering_)
        - PGF é usado para filtragem de ruído normalmente,
        - mas no JSEG serve para agrupar pixels sob uma cor dominante
- A ideia é separar o processo de segmentação em 2:
    - __Quantização de Cor__:
        - essencial para definir a classe de cor
    - __Segmentação Espacial__:
        - usa o mapa de classes da quantização para expandir as regiões e refinar a imagem-J.
        - Depois, quando as regiões de cor são fundidas, obtém-se segmentos.

### Edison
---
Edge Detection and Image SegmentatiON system
- Combina deslocamento para a média (mean shift) com detecção de bordas
    - O módulo de segmentação usa deslocamento para a média no espaço de cor Luv
        - Mean Shift simplesmente transforma pontos para a média de pontos em sua vizinhança iterativamente.
        - diferente de média móvel;
        - é um algoritmo de localização de modas
        - técnica não paramétrica que não exige conhecimento prévio sobre o número de agrupamentos
    - O módulo de detecção de bordas é baseado em confiança
        - 2 curvas de limiarização ortogonais
            - 1 é a intensidade/sensibilidade do gradiente
            - A outra é a qualidade/tamanho da borda
        - A confiança depende da distância da curva que interpola essts eixos.
- O resultado é um segmentador sinergístico de imagens
### GMN
---
Método de Redes de Gradientes
- Exige pré-segmentação, usando o algoritmo adequado ao tipo de imagem
- Constrói um grafo de vizinhanças
    - O custo associado a cada aresta é a dissimilaridade de cor e luminosidade
        - Existe a percepção clara e a gorsseira
    - o grafo também tem uma lista de Meta-Regiões;
        - são as regiões combinadas
    - E um predicado de continuidade de gradiente
- Funde as regiões vizinhas
    - cujos gradientes sejam tênues

Algoritmo:
1. Pré-segmentação (com rotulação) e Detecção de Bordas
    1. é um pré-processamento que fornece informações necessárias
2. Geração do grafo conexo
3. Busca por gradientes tênues
    1. fundindo as regiões vizinhas pertinentes
# Rotulação
---
A Rotulação transforma uma imagem de pixels em um _Modelo_, de acordo com critérios e parâmetros definidos durante o processo de rotulação.

A sintaxe do resultado pode ser uma lista de valores, um grafo, uma rede semântica ou um conjunto de imagens, cada uma associada a um rótulo, ou o que for necessário para a aplicação.

Uma vez aplicado um passo de rotulação, deixa-se o espaço de pixels sem significado e passa-se a possuir pixels ou partes de imagens associados a algum tipo de significado.

## Rotulação Simples
---
Limitam-se a extrair parâmetros numéricos e agrupar objetos
### Componentes Conexas
---
Extrai os objetos de uma imagem segundo alguma característica deles
- Normalmente a característica é a cor
- usado para determinar que partes da imagem pertencem a qual objeto e para resolver ambiguidades quando diferentes objetos possuem atributos similares ou idênticos.
- Consegue separar objetos de mesma cor através da continuidade espacial

_Componente Conexa_ é um conjunto de pixels que compartilham uma propriedade V conectados
- 2 pixels _p_ e _q_ são conectados/conexos se:
    - Existe um caminho de _p_ até _q_
    - Todo pixel no caminho apresenta a propriedade V.
    - Isso é o que permite separar objetos de mesma cor
- Objetivo da Rotulação Conexa:
    - Ao fim do algoritmo, todos os pixels em uma componente conexa terão o mesmo rótulo
    - E todas as componentes diferentes terão rótulos diferentes

Algoritmo:
- A imagem é um vetor bidimensional $A[M,N]$ onde **M** e **N** são as dimensões da imagem.
- Usa-se um 2º vetor **Q** de mesmo tamanho para armazenar os rótulos das componentes conexas.
- Chama-se de **L** o índice de rotulação, que indica qual o rótulo presentemente utilizado.
- O valor de fundo da imagem é definido _a priori_ e sempre que um pixel da faixa de valores de fundo é encontrado recebe o rótulo **0**.
1. Primeira Linha
    1. Rotule o 1º pixel ($A[0, 0]$)
        1. Se este possuir cor diferente do fundo, incrementa-se L e atribui-se $Q[0, 0] = L$.
    2. Percorre-se o resto da linha 1
        1. Se o pixel i for da cor de fundo, permanece 0,
        2. Se for > 0 e igual ao pixel anterior ($A[i, 0] > 0 \land A[i, 0] = A[i-1, 0]$), então atribui-se $Q[i, 0] = Q[i-1, 0]$.
        3. Se for > 0 e diferente de seu anterior, incrementa-se L e $Q[i, 0] = L$.
2. Próximas Linhas
    1. Rotule o 1º pixel
        1. $A[0, j] > 0 \land A[0, y] = A[0, j-1] \implies Q[0, j] := Q[0, j-1]$.
        2. $A[0, j] > 0 \land A[0, y] \neq A[0, j-1] \implies L++ \land Q[0, j] := L$.
    2. Percorra o resto da linha
        1. $A[i, j] = A[i-1, j] \land A[i, j] \neq A[i, j-1] \implies Q[i, j] := Q[i-1, j]$.
        2. $A[i, j] \neq A[i-1, j] \land A[i, j] = A[i, j-1] \implies Q[i, j] := Q[i, j-1]$.
        3. $A[i, j] \neq A[i-1, j] \land A[i, j] \neq A[i, j-1] \implies L++ \land Q[i, j] := L$.
        4. $A[i, j] = A[i-1, j] \land A[i, j] = A[i, j-1] \land Q[i-1, j] = Q[i, j-1] \implies Q[i, j] := Q[i, j-1]$.
            1. Se os rótulos de $Q[i-1, j] \text{ e } Q[i, j-1]$ forem diferentes mesmo quando os 3 pixels tem a mesma cor, rotula-se o pixel atual com o menor (L1) dos 2 rótulos e armazena na lista de equivalência do maior ($EQ[L2] - L1$) para depois
3. Correção de Rótulos
    1. Percorre-se a Lista de Equivalência de trás para frente e, para cada posição não vazia, percorre-se a imagem toda substituindo o rótulo da posição pelo conteúdo na Lista.
### Métodos de Extração de Parâmetros
---
**Momento**:
- Na Matemática e Física, _momento_ é uma medida quantitativa de um conjunto de pontos, descrevendo a _forma_ desse conjunto
- Momento de ordem p+q:
$$\huge
m_{pq} = \sum_{xy} {( x^p \cdot y^q \cdot f(x, y) )}
$$
- em uma imagem, f(x, y) é o valor do pixel na posição <x, y>; ou seja o peso de cada elemento discreto na imagem (pixel);
    - Assume-se que f(x, y) é uma função não-negativa cm valores finitos em um plano de imagem.

A __massa__ de uma função é o momento $m_{00}$.
- "massa" porque f(x, y) é o "peso" do pixel; normalmente a intensidade luminosa.

O __centroide__ da função é seu ponto de equilíbrio/centro de massa
- A função é _normalizada_ ao ser dividida pela massa
- para imagens multicoloridas, o centroide será ponderado pela distribuição das cores,
- se for binário, então será o centro geométrico (a massa equivale a área)
- $\huge \bar{x} = \dfrac{1}{m_{00}} \sum\limits_{xy} {x \cdot f(x, y)} = \dfrac{m_{10}}{m_{00}}$.
- $\huge \bar{y} = \dfrac{1}{m_{00}} \sum\limits_{xy} {y \cdot f(x, y)} = \dfrac{m_{01}}{m_{00}}$.
- __Eixo Principal__:
    - O vetor que passa pelo centroide pela linha da maior massa, o eixo maior, que divide o objeto em 2 partes alongadas
    - $\huge \theta = \frac{1}{2} \tan^{-1} \begin{bmatrix} \frac{2 m_{11}}{m_{20} - m_{02}} \end{bmatrix}$.
- __Excentricidade__:
    - indica o quão "alongado" é um objeto
    - é a divisão do maior eixo pelo menor
    - $ecc = \dfrac{ m_{20} + m_{02} + \sqrt{ (m_{20} - m_{02})^2 + 4 m_{11}^2 } }{m_{20} + m_{02} - \sqrt{ (m_{20} - m_{02})^2 + 4 m_{11}^2 }}$.

__Momento Central__:
- Obtido movendo a origem do pixel ao centroide
- $\huge \mu_{pq} = \sum\limits_{xy}{ (x - \bar{x})^p (y - \bar{y})^q f(x, y) }$.
    - $\large \mu_{00} = m_{00}$.
    - $\large \mu_{10} = \mu_{01} = 0$.

__Momento Central Normalizado__:
- divide-se o momento central por um fator de normalização
- $\huge \eta_{pq} = \dfrac{\mu_{pq}}{\mu_{00}^\gamma}$.
    - $\huge \gamma = 1 + \dfrac{p+q}{2}$.

- o n-ésimo momento descreve a massa do conjunto
- o 2º momento é o momento _angular_ ou __inércia rotacional__.

__Momentos Invariantes__:
- 7 momentos invariantes podem ser definidos combinando os Momentos Centrais Normalizados:
- $\huge \phi_1 = \eta_{20} + \eta_{02}$.
- $\huge \phi_2 = (\eta_{20} - \eta_{02})^2 + 4 \eta_{11}^2$.
- $\huge \phi_3 = (\eta_{30} - 3\eta_{12})^2 + (3 \eta_{21} - \eta_{03})^2$.
- $\huge \phi_4 = (\eta_{30} + \eta_{12})^2 + (\eta_{21} + \eta_{03})^2$.
---
- $\huge \phi_5 = \begin{align} & (\eta_{30} - 3\eta_{12}) \cdot (\eta_{30} + \eta_{12}) \cdot [ (\eta_{30} + \eta_{12})^2 - 3(\eta_{21} + \eta_{03})^2 ] \\ & + \\ & (3\eta_{21} - \eta_{03}) \cdot (\eta_{21} + \eta_{03}) \cdot [ 3(\eta_{30} + \eta_{12})^2 - (\eta_{21} + \eta_{03})^2 ]\end{align}$
---
- $\huge \phi_6 = \begin{align} & (\eta_{20} - \eta_{02}) \cdot [ (\eta_{30} + \eta_{12})^2 - (\eta_{21} + \eta_{03})^2 ] \\ & + \\ & 4\eta_{11}(\eta_{30} + \eta_{12}) \cdot (\eta_{21} + 3\eta_{03}) \end{align}$
---
- $\huge \phi_7 = \begin{align} & (3\eta_{21} - \eta_{30}) \cdot (\eta_{30} + \eta_{12}) \cdot [ (\eta_{30} + \eta_{12})^2 - 3(\eta_{21} + \eta_{03})^2 ] \\ & + \\ & (3\eta_{12} - \eta_{30}) \cdot (\eta_{21} - \eta_{03}) \cdot [ 3(\eta_{30} + \eta_{12})^2 - (\eta_{21} + \eta_{03})^2 ]\end{align}$
## Descritores de Gradientes
---
Invariância
- Uma _propriedade_ de um objeto matemático é dita invariante quando não se altera mesmo quando este sofre _transformações_ de _certo_ tipo.
- Tanto a classe do objeto matemático quanto o tipo de transformações podem variar

Tipos de Invariância
- Luminosidade
- Escala
- Rotação
- Afim
    - Função entre espaços (Euclidianos) afins
    - preserva pontos, linhas, planos e relações de paralelismo
    - mas não ângulos oblíquos
- Perspectiva
    - Não preserva relações de paralelismo
### HoG
---
Histogram of (Oriented) Gradients
- A ideia geral é que objetos nas imagens podem ter suas características definidas por seus gradientes.
    - Reduz a imagem a conjuntos de histogramas dos gradientes locais
- É o principal método de rotulação simples usado como entrada para os mais avançados
    - Pode usar RP
    - Classificadores Lineares (SVM) são suficiente
- É usado nas câmeras fotográficas para detectar rostos

Algoritmo:
1. Normalizar gamma e cor
2. Calcular gradientes
3. Realizar uma seleção ponderada das células
    1. Considerando as orientações dos gradientes
4. Normalizar o contraste usando sobreposições
    1. Norma $L1 : v \implies \dfrac{v}{||v||_1 + \epsilon}$.
    2. Norma $L2 : v \implies \dfrac{v}{||v||_2^2 + \epsilon}$.
5. Coletar o HoG's em cada janela
6. Classificar
    1. Pode ser uma função linear para separar exemplos positivos de negativos
    2. SVM busca não só ter baixo erro como maximizar a marqgem entre negativos e positivos, mesmo em planos nD.
        1. Cria vetores de suporte bem em cima dos limites de uma classe
        2. E o vetor resultado é o ponto médio entre eles
### Haar Cascades
---
Usa descritores de máscaras
- Os descritores geram descrições (exemplos de treino)
    - Com vários exemplos positivos e negativos
    - Até exemplos artificiais que não estivessem no dataset
- As descrições permitem construir classificadores
    - Em geral classificadores fracos
    - Podem ser combinados com AdaBoost para representar relações não lineares
- Similar ao HoG, mas mais simples

Descritores de Máscaras:
- Calculam o limiar através de somas
- $\huge f_i = Sum(r_{i, white}) - Sum(r_{i, black})$.
- $\large h_i(x) = \left\{ \begin{array}{ll} & \ \ \ 1 \iff f_i > threshold \\ & -1 \iff f_i < threshold \end{array}\right.$.
## Descritores de Características Compostos
---
Evitam gerar gradientes para toda a imagem
- Busca por pontos de interesse e gera gradientes só para eles
- Esses gradientes em regiões de interesse (ROI) chamam-se ___keypoints___.
    - sempre possuem direção e amplitude

Limitações:
- Não consegue evitar completamente gradientes pequenos
- Tendem a conectar objetos similares mesmo que não sejam adjacentes
    - Variações de iluminação afetam muito se afetar a intensidade relativa de gradientes (isto é, se em uma imagem o objeto é mais claro que o fundo e na outra for mais escuro)
- Dependendo dos parâmetros também associa elementos não similares
- Ruim em relações 1 para vários, em que um objeto identificável repete-se em uma imagem alterado.
### SIFT
---
Scale-Invariant Feature Transform
- ___Keypoints___: Representação significativa, compacta, da imagem
    - Muito usados como índice em Bancos de Dados envolvendo imagens, de forma que é possível pesquisar por imagens similares
- Usada em:
    - Reconstrução 3D
    - Indexação de imagens
    - Alinhamento de imagens
    - Reconhecimento de objetos
    - Registro e acompanhamento de movimentos
- Permitem manter propriedades identificáveis mesmo após transformações das imagens (_Robustez_):
    - Invariância à iluminação, escala, rotação, transformações afins e perspectiva.
        - Para preservar a identificação de estruturas em diferentes escalas, encontra-se o máximo local da função, cuja nova posição permitirá identificar uma escala "nativa", detectável em outras imagens de diferentes escalas
    - robusto à oclusão e desordem na imagem
    - Funciona gerando descritores para múltiplas escalas e identificando pontos em comum a partir de máximas locais em funções
- Alta performance:
    - Mesmo objetos pequenos produzem muitos atributos.
    - o custo computacional é baixo, permite tempo real
#### 1. Detectar pontos extremos no espaço da escala
---
Coleção de Gradientes em Espaço Multi-escalar.
1. LoG: Laplaciana de Gaussiana:
    1. Kernel Gaussiano: $H_\sigma (x, y) = \dfrac{1}{2\pi\sigma^2} e^{\dfrac{x^2 + y^2}{-2\sigma^2}}$.
        1. revolução de: $e^{ \dfrac{x^2 + y^2}{- 2 \sigma^2 } }$.
        2. Ou seja, girar no plano
    2. Laplaciano: $\nabla^2$:
        1. o divergente do gradiente
            1. em $\Re^2$ é dado pelas somas das derivadas parciais de 2ª ordem
            2. gera uma função cuja forma 3D inicia como um vale afundando, mas que, próximo ao centro, gera um pico muito maior, perfeito para bordas
        2. $\large \nabla^2 f = \dfrac{\partial^2 f}{\partial x^2} + \dfrac{\partial^2 f}{\partial y^2}$.
    3. $\huge LoG(x, y) = \dfrac{-1}{\pi\sigma^4} [1 - \dfrac{x^2 + y^2}{2\sigma^2}] e^{\dfrac{x^2 = y^2}{-2\sigma^2}}$.
2. DoG: Diferença de Gaussianas:
    1. $\huge \nabla^2 G \approx G(x, y; \sigma_1) - G(x, y; \sigma_2)$.
    2. Identifica a relação entre gaussianas aplicadas em diferentes escalas
        1. Diferentes escalas de gaussianos (sigmas), mas na mesma escala da imagem
    3. gerando múltiplos filtros cuja diferença contém fatores invariantes

Pirâmide de Lowe:
1. O espaço de escala é separado em _oitavas_:
    1. a 1ª oitava tem escala $\huge \sigma$, a 2ª escala $\huge 2\sigma$ e assim por diante
2. Em cada oitava, a imagem é repetidamente convolvida com uma gaussiana
    1. gerando as imagens no espaço de escala
3. As imagens gaussianas adjacentes são subtraídas para gerar DoG's.
    1. Ou seja, a imagem gaussiana i é subtraída da i+1
4. A cada oitava, mapeia-se para cada pixel da nova imagem a média de 4 pixels no nível anterior
    1. Um down-sampling por fator 2, gerando uma imagem com 1/4 do tamanho
5. Depois a imagem central entre as oitavas geradas é dobrada de tamanho para compensar perda de detalhes e o algoritmo reiniciado
    1. Ressalta características globais da imagem
#### 2. Localizar _keypoints_.
---
um keypoint é selecionado se for diferente de seus 26 vizinhos
1. no plano (Harris) e no eixo da escala (Laplace)
2. Usa a máxima local de um _detector de cantos de Harris_
3. e de um conjunto de _imagens Laplacianas_
4. keypoints instáveis
    1. localizam-se em bordas ou cantos
    2. baixo contraste, por isso sensíveis a ruído
    3. A limiarização do contraste os reduz bastante

Eliminação de baixo contraste
1. Usa ajuste quadrático para aproximar o keypoint <u>x</u> de sua vizinhança:
    1. $\large D(\underline{x}) = D + \dfrac{\partial D^T}{\partial \underline{x}} \underline{x} + \dfrac{1}{2} \underline{x}^T \dfrac{\partial^2 D^T}{\partial \underline{x}^2} \underline{x}$.
2. Calcula o máximo local da função já ajustada
    1. $\huge \underline{\tilde{x}} = - \dfrac{\partial^2 D^{-1}}{\partial \underline{x}^2} \dfrac{\partial D}{\partial \underline{x}}$.
3. Mínimos locais são descartados
    1. $\large D(\underline{\tilde{x}}) < 0.03$.

Eliminação de keypoints em bordas ou cantos:
1. encontrados através da função de curvaturas na vizinhança de todos os keypoints
    1. Detector de Harris
    2. um bom keypoint tem apenas 1 pico bem definido
2. Em bordas, uma das curvaturas é bem maior do que a outra
3. Em cantos, as curvaturas são distintas e grandes para qualquer direção.
4. A **curvatura** é proporcional aos autovalores ($\large \lambda_{max}, \lambda_{min}$) da matriz Hessiana
    1. $\huge H = \begin{bmatrix} D_{xx} & D_{xy} \\ D_{xy} & D_{yy} \end{bmatrix}$.
    2. Descreve a curvatura local da função, sendo a matriz de derivadas parciais de 2ª ordem de uma função escalar.
    3. Em bordas, $\large \lambda_{max} \gg \lambda_{min}$.
    4. Em cantos, $\lambda_{max}$ ~ $\lambda_{min}$ e ambos são grandes
#### 3. Determinar a Orientação dos Keypoints
---
Devem ser invariantes à rotação
1. Usa gradientes locais para encontrar a rotação
2. Cria-se um histograma ponderado gaussiano dos gradientes locais na escala do ponto
3. Atribui-se orientação ao pico do histograma suavizado
#### 4. Gerar um descritor de _keypoints_.
---
Atribui-se aos keypoints
1. coordenadas (x, y) na imagem
2. escala (posição na pirâmide de Lowe)
3. orientação do gradiente

Obtém-se
1. um sistema de coordenadas 2D local e reprodutível
2. com invariância de posição, escala e rotação.

Ainda não é invariante a _iluminação_ ou _perspectiva_:
1. Criam-se 16 HoG's
    1. ponderados por magnitude e pela janela Gaussiana
        1. $\sigma$ é metade do tamanho da janela
    2. Histogramas e gradientes são interpolados e suavizados
    3. Histogramas tem 128 características por keypoint
2. Para mudanças de iluminação afins:
    1. Os ganhos não afetam os gradientes
    2. A normalização eliminará mudanças de contraste
3. para mudanças de iluminação não-lineares:
    1. A saturação afetará mais a magnitude do que a orientação
    2. as magnitudes dos gradientes podem ser limiarizadas e renormalizadas em algumas variações do SIFT.

Comparação de keypoints:
- Para algoritmos como kNN, usa-se $L_2$.
- Descarta-se por um limiar proporcional de $L_2$
    - o valor absoluto tem baixa performance
    - usa-se o limiar sobre taxa: $\large \dfrac{\text{melhor}}{{\text{2ª melhor}}}$ para cada keypoint.
- A maioria dos algoritmos não funciona a menos que os keypoints sejam únicos.

Para cores:
- RGB-SIFT
    - descritores são computados para cada canal de RGB independentemente
        - Normaliza-se cada canal separadamente
    - É invariante a mudanças de cor na luz
- rg-SIFT:
    - usa descritores SIFT para os canais r e g
    - em um espaço RGB normalizado (2x128 dimensões por descritor)
- OpponentSIFT:
    - descreve todos os canais no espaço de cor oponente
- C-SIFT:
    - Usa $\dfrac{O_1}{O_3} \text{ e } \dfrac{O_2}{O_3}$ no espaço de cor oponente
        - 2x128 dimensões por descritor
    - Invariante a escala para intensidade luminosa
    - o offset não se cancela ao derivar a fórmula
        - por causa da definição de espaço de cor
## Classificadores Espaciais
---
### Transformada de Hough
---
Permite extrair formas geométricas de uma imagem
- Para formas como círculos ou elipses o custo computacional não compensa
- A mais usada em tempo real é para detectar retas em carros autônomos mesmo
#### Detecção de Retas
---
Baseado em votação e acúmulo de votos
1. Pré-processamento e aplicação de um detector de bordas
2. Discretiza o espaço de parâmetros em "caixas" (Hough Space)
3. Para cada ponto de atributo na imagem, adicione 1 voto em cada caixa do espaço de parâmetros que poderia gerar esse ponto
4. Encontre as caixas com mais votos

Representação Paramétrica
- Uma linha na imagem é 1 ponto no Hough Space.
    - O ponto $(x_0, y_0)$ mapeia para as soluções de $b = y_0 - x_0 \cdot m$.
        - O espaço de parâmetros Hough tem coordenadas b e m, sendo uma função b = f(m).
    - A linha que contém tanto $(x_0, y_0)$ e $(x_1, y_1)$ do espaço da imagem no espaço de Hough é a intersecção de $b = y_0 - x_0 \cdot m$ e $b = y_1 - x_1 \cdot m$.
- Discretiza através de um acumulador de votos
    - Picos no acumulador indicam uma forma na imagem original com os parâmetros mapeados
    - Alto número de intersecções no acumulador indica a forma buscada na imagem
- Problema com usar espaço cartesiano (m, b) como espaço de Hough:
    - O domínio é limitado
    - Qualquer linha vertical requere m infinito
    - Por isso pode-se recorrer a usar representação _polar_ (p, $\theta$):
        - cada ponto é uma senoide no espaço paramétrico
            - Interseções indicam que pertencem à mesma forma
        - picos neste espaço representam formas potenciais na imagem de entrada
- Com ruído:
    - Os picos tornam-se difusos e difíceis de localizar
    - Ruído com distribuição uniforme pode gerar picos adulterados no acumulador
    - Ainda sim é bem robusta a ruídos, desde que as formas a serem encontradas não tenha significância próxima a dos ruídos
#### Detecção de Círculos
---
O espaço paramétrico precisa ser 3-dimensional:
- O círculo tem 3 variáveis, x, y, raio r.
- $\large r^2 = (x - a)^2 + (y + b)^2$.
- Se o raio for fixo, é possível planificar e usar um espaço 2D
- Possíveis intersecções de círculos são implicitamente calculadas pelo acumulador
#### Detecção de Elipses
---
pode ser 2D ainda sim:
- Fórmula da Elipse: $\huge \dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$.
- Fórmula Geral da Elipse (em qualquer posição):
    - $\huge \cfrac{(x \cdot cos \alpha + y \cdot sen \alpha)^2}{a^2} + \dfrac{(x  \cdot sen \alpha - y \cdot cos \alpha)^2}{b^2} = 1$.
    - Precisa de um acumulador de **5 dimensões**.
#### Generalizada
---
Identifica qualquer forma
- Baseada nas sequências de segmentos de reta e nos gradientes.