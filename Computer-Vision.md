---
aliases:
  - Computer Vision
  - CV
  - Reconhecimento de Padrões
  - Visão Computacional

tags:
  - Fundamental-Concepts
---

# Clássica
---
Algoritmos específicos para cada transformação, com parâmetros bem específicos de cada caso;
* **Domínio do Valor**:
    * levar em conta só o valor dos pixels; como subtrair imagens de ruas sem carros das ruas com carros para identificar carros
* ⁠**Domínio do Espaço**:
    * incluir a vizinhança de pixels para detectar bordas
* ⁠**Domínio da Frequência**:
    * O padrão de variação das ondas (Fourier, Wavelet), necessária para identificar texturas mesmo com transição gradual de cor
* ⁠**Domínio da Transformação**:
    * Níveis de Abstração de imagens:
        * Imagem —> Imagem, Imagem —> Model, Modelo —> Modelo
   * **Filtragem e Pré-Processamento**:
       * são transformações Imagem —> Imagem
       * Aumentar o contraste (domínio do valor),
       * remoção de chuvisco (espaço),
       * correção de luz (frequência);
   * **Condicionamento e Simplificação**:
       * Também Imagem —> Imagem
   * **Rotulação e Descrição**:
       * Imagem —> Modelo;
       * não possui transformações só de valor;
       * permite descrever imagens
   * **Interpretação e Classificação**:
       * Modelo —> Modelo;
       * não possui transformações só de valor nem de frequência;
       * permite tomar raciocinar sobre imagens,
       * exige metadados (2.5 D)

# Moderna (Deep Learning)
---
redes convolucionais (permitem aprender a disposição espacial de uma imagem)