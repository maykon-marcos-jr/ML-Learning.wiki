---
aliases:
  - Pipeline de Processamento de Imagem
  - Pipeline de Processamento de Imagens
  - Visão Computacional Clássica
tags:
  - CV
---
2.8.7Usa algoritmos específicos para cada transformação,
- Precisa de parâmetros bem específicos e sensíveis para cada caso:

| Domínio\Etapa | Filtragem e Pré-Processamento                                                                                             | Condicionamento e Simplificação                                                                                                                          | Rotulação e Descrição                                                                                                                                                                            | Interpretação e Classificação                                                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Valor         | <small>- Janelamento<br>- Transformações de Escala</small>                                                                | <small>- Limiarização<br>- Operações Matemáticas<br>- Operações Lógicas<br>- Segmentação Orientada a Pixels</small>                                      |                                                                                                                                                                                                  |                                                                                                                                                  |
| Espaço        | <small>- Eliminação de Chuvisco <br>- Morfologia Matemática <br>- Filtros de Convolução <br>- Filtros de Difusão </small> | <small>- Detecção de Bordas <br>- Segmentação por Crescimento de Regiões <br>- Segmentação Estatística <br>- Esqueletonização <br>- Slit & Merge</small> | <small>- Spacial Classifiers <br>- Redes Neurais Tradicionais <br>- Statistic Classifiers <br>- Machine Learning <br>- Rule-Based Classfiers <br>- Consistent Labeling <br>- SIFT & SURF</small> | <small>- Octrees<br>- Quadtrees<br>- Modelos de Facetas<br>- Boundary Models<br>- Gramáticas Espaciais<br>- Grafos<br>- Redes Semânticas</small> |
| Frequência    | <small>- Fourier:<br> - Filtro Passa-Alta<br> - Filtro Passa-Baixa<br> - Filtro Passa-Banda<br>- Wavelts</small>          | <small>- Fourier:<br> - Eliminação de Faixas<br> - Eliminação de Frequências<br> - Agrupamento por Faixa de frequência<br>- Wavelts IDER</small>         | <small>- Fourier: Classificação de Canais<br>- Classificação de Grupos de Coeficientes<br>- Gabor: Reconhecimento de Texturas</small>                                                            |                                                                                                                                                  |
| Transformação | Imagem -> Imagem                                                                                                          | Imagem -> Imagem                                                                                                                                         | Imagem -> Modelo                                                                                                                                                                                 | Modelo -> Modelo                                                                                                                                 |

# Domínios de Imagem
---
## [Domínio do Valor](Value-Domain.md)
---
leva em conta só o valor dos pixels;
* como subtrair imagens de ruas sem carros das ruas com carros para identificar carros
## [Domínio do Espaço](Space-Domain.md)
---
inclui a vizinhança de pixels para detectar bordas
## [Domínio da Frequência](Frequency-Domain.md)
---
O padrão de variação de variação de valor dos pixels em vários sentidos
* necessária para identificar texturas mesmo com transição gradual de cor
## Domínio da Transformação
---
Níveis de Abstração de imagens:
* Imagem —> Imagem, Imagem —> Model, Modelo —> Modelo
# Etapas de Processamento
---
## Filtragem e Pré-Processamento
---
Buscam melhorar a qualidade de uma imagem
* Ou realçar uma qualidade de interesse
* são transformações Imagem —> Imagem

* Aumentar o contraste (domínio do valor),
* remoção de chuvisco (espaço),
* correção de luz (frequência);
## Condicionamento e Simplificação
---
A ideia é destacar apenas as qualidades de interesse
* Também Imagem —> Imagem
## Rotulação e Descrição
---
Transformações da imagem em si para um modelo abstrato com as informações pertinentes
* Imagem —> Modelo;
   * permite descrever imagens
* não possui transformações só de valor;
## Interpretação e Classificação
---
permite raciocinar sobre imagens,
* Modelo —> Modelo;
* não possui transformações só de valor nem de frequência;
* exige metadados (2.5 D)