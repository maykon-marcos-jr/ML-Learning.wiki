---
aliases:
  - Domínio do Valor

tags:
  - Classic-CV
  - CV
---
leva em conta só o valor dos pixels;
* como subtrair imagens de ruas sem carros das ruas com carros para identificar carros
* Altamente paralelizável
# Operações Matemáticas de Imagem com Operando Escalar
---
Resultados de ambas são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)

Soma
1. Soma-se um escalar a cada pixel da imagem
2. Aumenta sua intensidade

Multiplicação
1. Multiplica cada pixel da imagem por um escalar
2. O resultado costuma ser expresso em valor inteiro
# Operações Lógicas de Imagem com Operando Escalar
---
Resultados são expressos _sempre_ de forma binária
- mesmo que seja 0 ou 255 ao invés de 0, 1

OR
1. Realiza OR lógico entre um operando escalar e cada pixel da imagem

AND
1. Realiza AND lógico entre um operando escalar e cada pixel da imagem

XOR
1. Realiza XOR lógico entre um operando escalar e cada pixel da imagem

NOT
1. Realiza NOT lógico entre um operando escalar e cada pixel da imagem
# Operações Matemáticas de Imagem com Imagem
--- 
A ordem dos parâmetros de entrada faz diferença
## Soma
---
1. Soma-se cada pixel da imagem ao seu correspondente na outra
2. Resultados de são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)
    1. Métodos só podem ser executados se as imagens tiverem dimensões iguais (x@y) 
## Multiplicação
---
1. Multiplica cada pixel da imagem com seu correspondente na outra
2. Resultado é expresso em valor inteiro
3. Resultados de são truncados para o valor máximo de representação de pixel para o tipo de imagem (seja 1 ou 255)
## Subtração
---
1. Subtrai-se cada pixel da imagem ao seu correspondente na outra
2. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
## Diferença Absoluta
---
1. Subtrai-se cada pixel da imagem ao seu correspondente na outra
2. Resultado expresso em valor positivo
3. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
## Divisão
---
1. Divide cada pixel da imagem com seu correspondente na outra
2. Resultado é expresso em valor inteiro
3. Resultados são truncados para o valor mínimo de representação de pixel para o tipo de imagem (geralmente 0)
# Operações Lógicas de Imagem com Imagem
---
Resultados são expressos _sempre_ de forma binária (mesmo que seja 0 ou 255 ao invés de 0, 1): A ordem dos parâmetros de entrada faz diferença
1. OR
    1. Realiza OR lógico entre cada pixel da imagem com seu correspondente na outra
2. AND
    1. Realiza AND lógico entre cada pixel da imagem com seu correspondente na outra
3. XOR
    1. Realiza XOR lógico entre cada pixel da imagem com seu correspondente na outra
# Operações de Limiarização
---
Limiares podem ser divididos (para muitas metodologias) em:
- ***Globais***:
    - 1 ou 2 valores externos são usados para separar os pixels
    - De acordo apenas com seu valor comparado aos parâmetros
- ***Baseados em Histograma***:
    - Baseia-se na distribuição de valores na imagem
    - Assume certas propriedades sobre o histograma (como ser bimodal) para identificar o limiar de fundo e o que deve ser focado
    - Também existem métodos com o de Otsu, que calcula o limiar ótimo através de uma análise de Cluster que maximiza variância inter-classes e minimiza intra-classes
- ***Locais/Adaptativos***: Não é Domínio do Valor
    - Define o linear de cada pixel baseado em seus vizinhos (normalmente usam a média ou Gaussiana)
    - O pixel e seus vizinhos podem ser considerados um bloco/região; ou funcionarem em alguma convolução simples
    - Exigem mais processamento.
## Limiarização Simples
---
Limiar Acima
1. Compara-se cada pixel da imagem com um valor limiar
2. pixels de valor $\geq$ ao limiar recebem a cor 1, o resto a cor 2

Limiar Abaixo
1. Compara-se cada pixel da imagem com um valor limiar
2. pixels de valor $\leq$ ao limiar recebem a cor 1, o resto a cor 2
## Limiarização de Faixa
---
Limiar Dentro
1. Compara-se cada pixel da imagem com 2 valores limiar
2. pixels de valor $\geq$ ao limiar inferior e $\leq$ ao limite superior recebem a cor 1, o resto a cor 2

Limiar Fora
1. Compara-se cada pixel da imagem com 2 valores limiar
2. pixels de valor $\leq$ ao limiar inferior e $\geq$ ao limite superior recebem a cor 1, o resto a cor 2
## Limiarização de Tolerância
---
Limiar Acima com Histerese
1. Compara-se cada pixel da imagem com 2 valores limiar.
2. Pixels de valor $\geq$ ao limiar superior recebem a cor 1
3. Pixels de valor $\leq$ ao limiar inferior recebem a cor 2
4. Pixels entre os limiares são comparados aos seus vizinhos imediatos (vizinhança de 4 ou de 8)
    1. Se algum vizinho estiver **acima** do limiar, recebe a cor 1
    2. Se não, a cor 2

Limiar Abaixo com Histerese
1. Compara-se cada pixel da imagem com 2 valores limiar.
2. Pixels de valor $\leq$ ao limiar inferior recebem a cor 1
3. Pixels de valor $\geq$ ao limiar superior recebem a cor 2
4. Pixels entre os limiares são comparados aos seus vizinhos imediatos (vizinhança de 4 ou de 8)
    1. Se algum vizinho estiver **abaixo** do limiar, recebe a cor 1
    2. Se não, a cor 2
# Operações Estatísticas
---
## Histograma
---
Para cada possível valor de pixel na escala, conta-se o número de pixels com esse valor.
1. Gera-se um vetor contendo esses valores
2. E uma imagem representando o vetor como gráfico de barras.
## Histograma por Faixas
---
Calcula-se o histograma dividindo a faixa de valores em pedaços definidos por seus limites
1. Essas faixas fazem parte da entrada e consistem em um vetor de tuplas com os limites inferior e superior
## Pontos Nodais de Histograma
---
Calcula-se o histograma e busca-se **n** fundos-de-vale no mesmo e gera-se um vetor com esses valores
- Todas as condições limites são parâmetros definidos pelo usuário
1. Primeiro acham-se os picos (pontos de valor elevado onde a derivada chega a 0)
    1. Para evitar erros marginais, usam-se conjuntos de pontos próximos onde a derivada positiva e negativa, ao invés do 0 simples
2. Depois, os vales
    1. Pontos de menor valor entre picos
    2. Se houverem faixas extensas de valores baixos, usa-se o centro delas
3. Então, classificam-se os vales
    1. Vales muito próximos a picos são descartados,
    2. Costumam  representar variações de cor no mesmo grupo
4. Por fim, calcula-se a área de cada segmento
    1. A área é dada pelo número de pontos
    2. Segmentos com poucos pontos são fundidos a vizinhos de tamanho suficiente
# Operações Combinadas
---
Limiarização com Histograma
1. Usa o cálculo de Pontos Nodais de Histograma para definir o limiar dinamicamente
2. O cálculo é parametrizado para retornar apenas 1 ponto modal