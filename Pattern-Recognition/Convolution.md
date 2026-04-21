---
aliases:
  - Convolução
  - Convoluções
---
Sinônimos Coloquiais:
- Torção, volta, espiral, hélice ...

Definição Matemática:
- Função derivada de 2 outras que expressa como a forma de uma é modificada pela outra

No contexto de Reconhecimento de Padrões:
- Convolução é uma operação entre 2 matrizes.
    - Uma das quais é a __imagem__ ou __sinal__ e a outra é chamada __filtro__, __elemento estruturante__ ou __matriz de convolução__.
    - A operação de convolução pode repetir-se sucessivamente com várias matrizes de convolução c_i(x, y)
    - O pixel central da matriz de convolução é chamado _Pixel de Aplicação_, e o correspondente a ele em uma instância de passada do filtro é chamado Pixel R
    - Uma convolução genérica seria apenas 1 matriz de convolução e a operação é meramente a multiplicação de cada pixel na imagem pelo pixel equivalente no filtro, e cada passada de filtro soma seus resultados em 1 pixel de saída
    - Aplica-se a matrizes/sinais uni, bi, tri ou até tetra-dimensionais
- Também pode ser interpretada como a aplicação de uma máscara de resposta (a matriz de convolução) à imagem, seguindo critérios definidos
    - Por exemplo, o filtro é menor ou igual à imagem, e é aplicado sucessivamente sobre subconjuntos da imagem.
    - É uma modificação ponto a ponto um sinal/matriz maior através de um sinal menor mas de dimensionalidade igual (filtro)

Funcionamento:
1. A matriz de convolução representa uma função matemática f(x, y) qualquer
2. f(x, y) é aplicada sobre cada pixel g(x, y) da imagem e sua vizinhança imediata.
3. Isso produz uma nova imagem gc(x, y)
4. A nova imagem reflete a relação da imagem original com a função dada pela matriz de convolução.