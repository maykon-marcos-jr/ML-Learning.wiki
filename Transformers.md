---
aliases:
  - Transformadores
---
Desenvolvidos em 2017 para resolver problemas de tradução
- São modelos __generalistas__, __escaláveis__ e __expressivos__.
- Isso porque são aplicáveis a áudio, imagem e texto; a performance na verdade melhora com o aumento da profundidade e volume de dados; além de que usa o ___mecanismo de atenção___ para criar filtros _maleáveis_.
- Exigem treinamento massivo e/ou transfer learning
# Arquitetura básica
---
Existem variações só com encoders e só com decoders.
- Só encoders permitem classificação
    - O mais conhecido são os ViT (Vision Transformers) 
- Só decoders são para geração de conteúdo a partir de parâmetros
    - 
- Embeddings organizam a entrada
    - Como torná-las em múltiplos vetores 1D para features (patchify)
    - Um processo feito por camadas de convolução sem sobreposição e com patch
- Positional Encodings preservam o posicionamento original
    - Permite que Transformers sejam invariantes à permutação
    - Adiciona uma informação de posição a cada elemento arranjado pelos embeddings
    - Adiciona também um token da classe de predição
- Encoders e decoders são, normalmente, empilhados em várias camadas repetidas
```mermaid
---
config:
  look: elk
  theme: forest
---
stateDiagram
    [*] --> Embeddings_in
    Embeddings_in --> (+)
    Positional_Encoding_in --> (+)
    (+) --> Transformer_Encoder*
    Transformer_Encoder* --> Transformer_Decoder*: V,K
    
    state Transformer_Encoder* {
        [*] --> Attention
        [*] --> Attention
        [*] --> Attention
        [*] --> Add_&_Norm
        Attention --> Add_&_Norm
        Add_&_Norm --> FFN_(Feed_Forward_Network)
        Add_&_Norm --> Add_&_Norm_2
        FFN_(Feed_Forward_Network) --> Add_&_Norm_2
        Add_&_Norm_2 --> [*]
    }
    
    Shifted_Output --> Embeddings_out
    Embeddings_out --> ((+))
    Position_Encoding_out --> ((+))
    ((+)) --> Transformer_Decoder*
    Transformer_Decoder* --> Head
    Head --> [*]
```

## Attention
---
Mecanismo de Atenção
- Recebe uma termos de busca (_Query_ **Q**), termos de onde buscar (_Key_ **K**) e valores a consumir (_Value_ **V**)
- A exemplo do youtube: Q são os termos de pesquisa, K são os títulos dos vídeos e V os vídeos em si
Self-Attention
- Input e output pertencem ao espaço $\large \mathbb{R}^{patches \times channels}$.
- Q, K e V compartilham o mesmo input e pertencem ao mesmo espaço
- os canais C são projetados para Q, K, V
```mermaid
stateDiagram
    [*] --> Linear_1: V
    [*] --> Linear_2: K
    [*] --> Linear_3: Q
    Linear_1 --> Self_Attention_(SA)
    Linear_2 --> Self_Attention_(SA)
    Linear_3 --> Self_Attention_(SA)
    Self_Attention_(SA) --> [*]
```

MHSA: Multi-Head Self-Attention:
- A softmax vai normalizar as probabilidades entre 0 e 1
- Os scores de atenção também pertencem a $\large \mathbb{R}^{patches \times channels}$.
- Multi-Head é porque paraleliza
```mermaid
stateDiagram
state MHSA_(Multi_Head_Self_Attention) {
    [*] --> Linear_1: V
    [*] --> Linear_2: K
    [*] --> Linear_3: Q
    Linear_1 --> Embeddings
    Embeddings --> Attention_scores_*_V
    Linear_2 --> Q_*_K^T
    Linear_3 --> Q_*_K^T
    Q_*_K^T --> softmax
    softmax --> Attention_scores_*_V
    Attention_scores_*_V --> [*]
}
```
## Feed Forward Network
---
Concatena e remodela valores computados separadamente em multi-heads
- Também adiciona não-linearidade aos dados
## Add & Norm
---
Truques fundamentais para a escalabilidade
- As conexões residuais permitem aumentar o número de camadas sem reduzir a performance
- A normalização da Layer estabiliza e acelera o treinamento

```mermaid
---
config:
    theme: forest
---
stateDiagram
    x --> Layer
    x --> (+): identity
    Layer --> (+): F(x)
    (+) --> [*]: F(x)+x
```
