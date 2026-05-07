---
aliases:
  - Convolutional Networks
  - Redes Convolucionais
  - Redes Neurais Convolucionais
---
As camadas iniciais são para aprender features:
- Matrizes de [Convolução](Convolution.md) são aplicadas em sequência para identificar padrões específicos e mapear a imagem original para esses features.
    - Os pesos passam a ser o kernel da matriz de convolução
    - Os features em si tem dimensões menores que a imagem de entrada, no processo de ___encoding___ e ___downsampling___.
- Mesmo para 3D (como incluindo os canais RGB), operações são feitas para combinar diferentes valores em matrizes intermediárias
- A __profundidade de uma camada__ equivale ao número de filtros que a camada em si possui, e é comum que um única camada tenha 4, 8, 12 ou mais filtros
- Cada convolução concatena valores de uma camada anterior, __reduzindo a dimensionalidade__.
    - A resolução também pode ser reduzida com o parâmetro _strides_ > 1
    - ou uso de Pooling/Conjulgação, em que um conjunto de valores da camada anterior é combinado (pegando o maior valor, ou a média, ...)

As finais para classificar a imagem:
- ___decoding___/decodificação:
    - Se o objetivo for gerar uma imagem ao invés de só classificá-la
    - Atribui os features lidos à geração de imagem
- ___upsampling___:
    - Recupera o tamanho de matriz comprimido por downsampling
    - __Unpooling__: Cria volume para a matriz de saída
        - Nearest Neighbor: replica cada pixel X vezes para preencher um quadrante.
        - Bed of Nails: copia o pixel para o topo do quadrante e preenche o resto com 0.
        - Max Unpooling: memoriza as posições originais em um Max Polling para recuperá-la depois
    - __Deconvolução:__
        - Aplica o filtro sobre cada pixel exclusivamente, somando em sobreposições
        - Então a matriz de saída tem quase $||entrada||*||filtro||$ de tamanho
            - Quase porque sobreposições são somadas
- ___flattening___/planificação:
    - tornando matrizes em vetores

___Dropout___:
- Anulação da saída de neurônios aleatórios para diferentes dados de entrada
    - Na prática é como retirá-los da rede nessa iteração
- Busca estimular que cada neurônio aprenda uma característica completa "sozinho", ao invés de co-adaptar, distribuir a representação e depender de seus vizinhos para retornar predições coerentes
- É uma forma de Regularização de Redes pela inserção de ruído
- Evita [overfitting](../Bias-Variance-Trade-Off.md).

___Batchnorm___ (normalização em lote):
- Força os valores a uma distribuição normal (normalização) e depois a uma faixa de valores (estandardização).
- Evita [overfitting](../Bias-Variance-Trade-Off.md).

___Funções de Ativação___: Popularizadas por CNN's
- ReLu: Unidade Linear Retificada
    - y = max(0, x)
- Softmax: Exponencial normalizada, aplicada na última camada

```mermaid
---
config:
  look: classical
  theme: neutral
  layout: dagre
---
graph LR
  A[CNNs para CV] --> B[Reconhecimento de Objetos]
  A --> C[Detecção de Objetos]
  A --> D[Segmentação Semântica de Objetos]
  A --> E[Detecção com Segmentação]
  B --> AlexNet[AlexNet]
  B --> GooGleNet[GooGleNet]
  B --> VGG[VGG]
  B --> ResNet[ResNet]
  B --> MobileNet[MobileNet]
  B --> Inception[Inception]
  C --> R-CNN[R-CNN]
  C --> SPP-Net[SPP-Net]
  C --> Fast_R-CNN[Fast_R-CNN]
  C --> YOLO[YOLO]
  C --> SSD[SSD]
  C --> R-FCN[R-FCN]
  C --> RetinaNet[RetinaNet]
  D --> UNet[UNet]
  D --> TernausNet[TernausNet]
  D --> SegNet[SegNet]
  D --> FCN[FCN]
  E --> Mask_R[Mask R-CNN]
```

## Detecção de Objetos
---
Associação de semântica a partes de uma imagem
- São classificadores de regiões
- As regiões precisam ser escolhidas de forma a priorizar as que podem ter um objeto

Método mais Usado: __Monobloco__.
1. Aplica-se um grid a imagem
2. Cada célula tentar prever entre N classes
    1. Usando apenas M ROI's (Region of Interest)
3. Aplica-se regressão para prever a ROI

### YOLO
---
You Only Look Once
- Uma CNN de mais de 30 camadas, que retorna uma imagem com as regiões de interesse destacadas e já classificadas.
    - Não precisa de uma etapa para escolher regiões que podem conter objetos e depois classificar qual objeto, ao contrário de detectores tradicionais
    - Limitado a poucos objetos agrupados
- Inicia criando um grid,
    - Cada célula do grid poderá pertencer apenas a 1 classe e 2 ___bounding box___,
    - Ou seja, a célula pode pertencer à área de 2 objetos mesmo que ela em só contenha 1 (o mais perto da câmera)
- Depois tanto destaca regiões com objetos não identificados quanto gera um grid com as probabilidades de cada célula pertencer a uma região com uma certa classe de objeto.
- Usa as 2 imagens/matrizes acima para destacar e classificar apenas as classes mais prováveis de estarem na imagem
- O erro nos _bounding boxes_ é o IoU:
    - A área de sobreposição entre 2 objetos dividida pela área conjunta deles
    - Quanto maior a sobreposição, menor a confiança que aquela célula pertença ao objeto "por trás"
- As classes candidatas são escolhidas por limiar
    - Ou seja, se a probabilidade de uma célula pertencer a uma classe for menor que um certo limite, sete a probabilidade para 0.
    - As que "sobrarem" são ordenadas em ordem decrescente
    - A classe escolhida e o score são os maiores encontrados em uma célula
    - Se o escore não for maior que 0, a célula é pulada e fica sem classe
    - Caso contrário, é desenhada uma $bbox$ com a cor da classe

__Função de Erro Multiparte__:
- Soma os erros da _Bounding Box_ (termos iniciando com $\lambda_{coord}$), "_objectiness_" (o quão provável de ser um objeto) e classe (o último termo)
$$\huge
\begin{align}
& \lambda_{coord} \sum\limits_{i=0}^{S^2} {( \sum\limits_{j=0}^B {( \mathbb{1}_{ij}^{obj} (x_i - \hat{x}_i)^2 + (y_i - \hat{y}_i)^2 )} )}
\\ & +
\\ & 
\lambda_{coord} \sum\limits_{i=0}^{S^2} {( \sum\limits_{j=0}^B {( \mathbb{1}_{ij}^{obj} (\sqrt{w_i} - \sqrt{\hat{w}_i})^2 + (\sqrt{h_i} - \sqrt{\hat{h}_i})^2 )} )}
\\ & +
\\ & 
\sum\limits_{i=0}^{S^2} {( \sum\limits_{j=0}^B {( \mathbb{1}_{ij}^{obj} (C_i - \hat{C}_i})^2 ) )}
\\ & +
\\ & 
\lambda_{noobj} \sum\limits_{i=0}^{S^2} {( \sum\limits_{j=0}^B {( \mathbb{1}_{ij}^{noobj} (C_i - \hat{C}_i})^2 ) )}
\\ & +
\\ & 
\sum\limits_{i=0}^{S^2} {( \mathbb{1}_{ij}^{obj} \sum\limits_{c \in classes} { (p_i(c) - \hat{p}_i(c)})^2 )}
\end{align}
$$
### Exemplo de Problema: Identificação de Ameaças e Obstáculos

Ameaças:
- Alterações no caminho que deveria ser navegável
    - Incluindo agentes ativos no trânsito capazes de colidir com o veículo
- Colocam em risco a condução do veículo
- Não necessariamente _impedem_ a condução
    - Exigem parametrizar o planejamento de movimentos (_motion planning_) e do caminho (_path planning_)
    - Revisão dinâmica de planejamentos
- Ex: defeitos no pavimento

Obstáculos
- Alterações no caminho navegável que __impeçam__ a trajetória do veículo
- Estruturas regulares que impõem restrições aos trajetos possíveis
### Segmentação Semântica
---
Aplica-se a todas as classes (pixels com elas) sem diferenciação de instâncias
- Diferente da segmentação panóptica, que atua sobre pixels de regiões contendo objetos, e de instâncias, que atua sobre poucas classes e sobre as regiões contendo objetos.
- É possível usá-la preservando as dimensões da imagem durante todas as camadas
    - Mas é bem custoso e pouco benéfico
- O normal é usar matrizes internas menores só para os features, com uma camada de ___encoding___ e ___downsampling___ para extração e __decoding__ e ___upsampling___ para obter uma imagem segmentada e com anotação semântica