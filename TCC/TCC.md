<figure id="fig:ufsc" data-latex-placement="h">
<p><img src="./images/UFSC.png" style="width:20.0%" alt="image" /> <span
id="fig:ufsc" data-label="fig:ufsc"></span></p>
</figure>

::: resumo
O judiciário brasileiro enfrenta um crescente volume de litigiosidade,
provocando grande atraso na solução de disputas e impactando
negativamente os que dela dependem. Neste contexto, há o incentivo à
adoção de tecnologias de Inteligência Artificial (IA) para otimizar a
resolução de conflitos, mas também a necessidade de que tais soluções
sejam transparentes ao usuário final. O presente trabalho tem como
objetivo central o desenvolvimento de um modelo preditivo de regressão
para estimar valores de indenização por danos morais em disputas
consumeristas de transporte aéreo, com foco em sua explicabilidade.
Essas estimativas serão posteriormente utilizadas para incentivar a
celebração de acordos. A metodologia envolveu o pré-processamento de uma
base de dados com 1178 sentenças judiciais, o treinamento e a avaliação
de múltiplos algoritmos de aprendizado de máquina e a aplicação da
técnica de Inteligência Artificial Explicável (XAI) para interpretar os
resultados. O modelo *DecisionTree* foi selecionado, com Erro Médio
Percentual Absoluto (MAPE) de 25.63%, capaz de gerar predições de valor
e identificar os fatores de maior impacto em cada decisão. As variáveis
de maior impacto na predição foram Intervalo de Atraso, Cancelamento de
Vôo e Intervalo de Extravio de Bagagem. O modelo está disponível no
*website*: *https://concilia.ufsc.br*. Conclui-se que a abordagem é
tecnicamente viável e oferece um instrumento de auxílio às partes em
processos de conciliação, fornecendo estimativas transparentes e
justificáveis que contribuem para a promoção da pacificação social e
para o avanço dos sistemas de resolução de disputas online (ODR).

**Palavras-chave:** Inteligência Artificial. Aprendizado de Máquina.
Regressão. Explicabilidade. Resolução de Disputas Online.
:::

# Introdução

O Poder Judiciário brasileiro enfrenta um cenário de crescente
litigiosidade, conforme aponta o relatório \"Justiça em Números\" do
Conselho Nacional de Justiça [@da2024relatorio]. Em resposta a este
desafio, o CNJ tem promovido duas agendas estratégicas principais: a
primeira, consolidada pela Resolução nº 125/2010, foca na promoção de
meios autocompositivos de solução de conflitos, como a conciliação e a
mediação [@RCNJ1252010].

A segunda, impulsionada por resoluções como a de nº 332/2020
[@RCNJ3322020], prioriza o uso de tecnologias e Inteligência Artificial
(IA) para modernizar e otimizar os serviços judiciais, bem como a
Resolução nº 615 de 2025, que estabelece diretrizes para o
desenvolvimento, utilização e governança de soluções desenvolvidas com
recursos de inteligência artificial no Poder Judiciário [@RCNJ6152025].

Embora eficazes, as sessões de conciliação frequentemente encontram um
obstáculo prático: a assimetria de expectativas entre as partes quanto
ao valor da indenização. Autores de processos por vezes possuem uma
percepção superestimada do valor que lhes é devido, enquanto os réus
tendem a oferecer quantias consideravelmente inferiores. Essa
disparidade dificulta o consenso e, consequentemente, a celebração de
acordos, aumentando o litígio.

Já o uso de IA requer um alto grau de confiabilidade e transparência
para a parte lesada, cujo envolvimento emocional na situação
dificilmente permite uma confiança cega em um programa de computador
cuja resposta pareça arbitrária.

Diante deste cenário, define-se o problema de pesquisa desta monografia
através da seguinte questão:

**É possível desenvolver um modelo computacional capaz de predizer
valores de indenização por dano moral com precisão e transparência
suficientes para auxiliar na tomada de decisão em sessões de
conciliação?**

A hipótese central deste trabalho é que a utilização de múltiplos
algoritmos de aprendizado de máquina supervisionado, especificamente
modelos de regressão treinados em dados históricos estruturados, permite
estimar o valor provável de condenação.

Adicionalmente, assume-se que a integração de técnicas de Inteligência
Artificial Explicável (XAI) permite mitigar o efeito de \"caixa-preta\"
de alguns algoritmos, fornecendo às partes a justificativa necessária
para aceitar a sugestão do sistema.

O projeto Concil-IA [@sabo2025avancos], desenvolvido na Universidade
Federal de Santa Catarina (UFSC) em parceria com o Juizado Especial
Cível (JEC), serve de base para a verificação desta hipótese. Utilizando
uma base de dados de 1.178 sentenças judiciais sobre conflitos aéreos,
ferramentas de Aprendizado de Máquina (*Machine Learning*), como a
biblioteca *Scikit-learn*, para treinar modelos de regressão, e o método
*SHapley Additive exPlanations* (SHAP) para interpretar as predições
geradas [@salih2025perspective]; este estudo investiga a viabilidade
técnica dessa abordagem preditiva.

Ressalta-se, contudo, que a solução é proposta como um instrumento de
auxílio à tomada de decisão, e não como um substituto da análise e
deliberação humana, respeitando-se o devido processo legal e a autonomia
dos envolvidos.

[]{#ch:intro label="ch:intro"}

## Objetivos

### Objetivo geral {#sub:objetivo_geral}

Desenvolver e implementar um modelo de Inteligência Artificial capaz de
prever o valor de danos morais decididos em julgamentos relacionados a
direitos do consumidor em voos comerciais, contribuindo para a
explicabilidade de decisões judiciais e modelos de IA, e permitindo
disponibilizar essa funcionalidade ao público por meio de uma interface
web.

### Objetivos específicos {#sub:objetivos_spec}

1.  Desenvolver e treinar um modelo de IA utilizando dados estruturados
    obtidos de sentenças jurídicas para prever valores de danos morais.

2.  Analisar diferentes algoritmos e abordagens para construção do
    modelo, avaliando métricas de desempenho quantitativo e qualitativo.

3.  Analisar a importância das *features* do melhor modelo encontrado,
    com o método SHAP (*SHapley Additive exPlanations*).

4.  Integrar o modelo a uma plataforma web já existente, permitindo que
    usuários consultem previsões de valores de danos morais com base em
    dados fornecidos.

A metodologia adotada para atingir tais objetivos combina a estruturação
e filtragem de um *dataset* proprietário, a seleção dos *features* mais
adequados à previsão da maioria dos casos, a avaliação comparativa de
algoritmos de regressão, a seleção do modelo mais adequado ao problema e
ao fornecimento da explicabilidade do mesmo. A validação dos resultados
considera não apenas métricas de erro estatístico, mas também a
interpretabilidade das *features*.

Os resultados quantitativos obtidos serão expostos na tabela
[5.1](#tab:metricas){reference-type="ref" reference="tab:metricas"}, na
qual o modelo *Multi-Layer Perceptron* obteve os melhores resultados.
Apesar disso, a baixa explicabilidade e interpretabilidade inerente a
esse modelo (no qual mesmo o método SHAP convencional não é aplicável,
exigindo técnicas mais complexas) levou à decisão final a ser o modelo
de *Decision Tree*, por ser altamente interpretável mesmo sem métodos
externos e compatível com SHAP.

## Organização do trabalho

Os próximos capítulos deste trabalho estão organizados da seguinte
forma:

O Capítulo 2 consiste na fundamentação teórica, onde serão abordados
conceitos fundamentais para a compreensão do trabalho, tais como
inteligência artificial, explicabilidade, aprendizado de máquina e os
diferentes modelos regressores que serão utilizados. O Capítulo 3 aborda
os trabalhos relacionados, comparando a abordagem desta pesquisa com a
de outros pesquisadores em temas correlatos. O Capítulo 4 explica a
metodologia empregada para produzir, melhorar e avaliar os resultados. O
Capítulo 5 expõe e discute os resultados obtidos. Por fim, o Capítulo 6
apresenta as conclusões retiradas deste trabalho, como também apontar os
trabalhos futuros.

Na elaboração desse trabalho de conclusão de curso modelos de linguagem
como OpenAI ChatGPT, Gemini AI, Anthropic Claude e Manus, foram
utilizados para estruturação inicial do texto, a partir de informações
providas pelo autor e com ampla revisão posterior por parte deste.

# Fundamentação Teórica {#ch:teorica}

Este capítulo apresenta os conceitos-chave que formam a base teórica
deste trabalho. A abordagem parte do contexto jurídico dos meios de
solução de conflitos ([2.1](#contexto_juridico){reference-type="ref"
reference="contexto_juridico"}), avança para os fundamentos
computacionais da Inteligência Artificial e do Aprendizado de Máquina
([2.2](#ai_ml){reference-type="ref" reference="ai_ml"}) e, por fim,
detalha as técnicas de regressão
([2.3](#regression){reference-type="ref" reference="regression"}) e
explicabilidade ([2.4](#xai){reference-type="ref" reference="xai"})
usadas no desenvolvimento do modelo preditivo.

## Meios Autocompositivos, Resolução de Disputas Online e Conciliação {#contexto_juridico}

O sistema judiciário brasileiro, diante do crescente volume de
processos, tem incentivado a adoção de métodos autocompositivos para a
solução de litígios.

No cenário atual de informatização, destaca-se a Resolução de Disputas
Online, ou ODR (do inglês, *Online Dispute Resolution*), que consiste na
utilização da tecnologia da informação e da comunicação no processo de
solução de conflitos, seja na totalidade do procedimento ou somente em
parte deste. Dentre os procedimentos que podem adotar o modelo da ODRs,
estão a arbitragem, a mediação, a conciliação ou a negociação, que o
fazem por intermédio de ferramentas automatizadas (total ou
parcialmente) [@lima2016online]. As plataformas de ODR transferem o
processo de negociação para o ambiente digital, oferecendo ferramentas
que podem ampliar o acesso à justiça e otimizar a comunicação entre as
partes, independentemente de barreiras geográficas.

A conciliação --- cenário onde insere-se esse trabalho --- trata-se de
método no qual um terceiro, neutro e imparcial (o conciliador), facilita
o diálogo entre as partes para que elas possam construir, por si mesmas,
uma solução para o conflito [@calmon2024fundamentos]. O objetivo é
alcançar um acordo que satisfaça os interesses de ambos os envolvidos,
de forma mais célere e menos adversarial que o processo judicial
tradicional. A promoção desses meios é uma política oficial do Conselho
Nacional de Justiça (CNJ), formalizada pela Resolução nº 125 de 2010
[@RCNJ1252010], para evitar litígios desnecessários.

O projeto Concil-IA insere-se nesse contexto, utilizando a tecnologia
para apoiar o processo de conciliação.

## Inteligência Artificial {#ai_ml}

A Inteligência Artificial (IA) é um vasto campo da ciência da computação
dedicado à criação de sistemas capazes de realizar tarefas que,
historicamente, exigiriam inteligência humana, como percepção visual,
reconhecimento de fala, tomada de decisão e tradução de idiomas.

Contemporaneamente, definem a IA não apenas pela simulação do pensamento
humano, mas pela construção de \"agentes racionais\": sistemas que
percebem seu ambiente e agem de forma a maximizar suas chances de
sucesso na realização de um objetivo.

Já oferecem uma definição operacional mais alinhada à ciência de dados
moderna, descrevendo a IA como a capacidade de um sistema de
\"interpretar corretamente dados externos, aprender a partir desses
dados e utilizar esse aprendizado para atingir objetivos específicos e
tarefas através de adaptação flexível\".

É importante distinguir, no escopo deste trabalho, os dois grandes tipos
de IA classificados pela literatura [@searle1980minds]:

- **IA Forte (General AI):** Sistemas hipotéticos que possuiriam
  consciência e capacidade de raciocínio generalista equivalente ou
  superior à humana.

- **IA Fraca (Narrow AI):** Sistemas projetados para resolver problemas
  específicos e bem delimitados, como reconhecimento de imagem, tradução
  automática ou, no caso deste estudo, a predição de valores monetários
  em disputas jurídicas.

O modelo que este estudo busca desenvolver enquadra-se na categoria de
IA Fraca, utilizando métodos estatísticos para identificar padrões em
decisões passadas sem, contudo, exercer julgamento moral ou subjetivo.

### *Machine Learning* {#sec:machine_learning}

Dentre as subáreas da Inteligência Artificial, o Aprendizado de Máquina
(*Machine Learning*) destaca-se como a abordagem dominante para a
construção de sistemas preditivos.

Enquanto a IA simbólica tradicional dependia de regras explicitamente
programadas (estruturas *if-then* manuais), o *Machine Learning* foca no
desenvolvimento de algoritmos que permitem aos computadores aprenderem
essas regras empiricamente.

Com isso, máquinas tornaram-se capazes de aprender a partir de dados e
criar modelos especializados em fazer previsões ou realizar tomadas de
decisões com base em novas observações [@zhou2021machine].

Conforme definido formalmente por , um programa de computador
inteligente aprende a partir da experiência $E$ com respeito a uma
classe de tarefas $T$ e medida de desempenho $D$, se seu desempenho nas
tarefas em $T$, medido por $D$, melhora com a experiência $E$. No
contexto deste trabalho:

- **Tarefa ($T$):** Prever o valor de acordos ou indenizações;

- **Experiência ($E$):** O conjunto de dados históricos de processos
  anteriores;

- **Desempenho ($D$):** A precisão da predição em relação ao valor real
  (medida por métricas de erro).

Existem diferentes paradigmas de aprendizado, sendo os principais:
supervisionado, não-supervisionado e por reforço.

Este trabalho utiliza a abordagem de **aprendizado supervisionado**, na
qual o modelo é treinado com um conjunto de dados rotulado, ou seja,
onde as \"respostas corretas\" (o valor final da conciliação) são
fornecidas ao algoritmo durante o treinamento [@russell1995modern].

Para garantir a robustez do modelo, o processo de construção envolve a
divisão estratificada repetida dos dados em conjuntos de treinamento,
validação e teste.

O conjunto de treinamento permite ao modelo ajustar seus parâmetros
internos para minimizar o erro nas predições. O conjunto de validação é
usado após o treinamento estar completo, verificando o desempenho do
modelo em dados nunca vistos por ele, para avaliar quais algoritmos,
parâmetros e organizações de dados obtém um modelo melhor capaz de
generalizar. Por fim, o conjunto de teste, também composto por dados
inéditos, avalia o desempenho do modelo selecionado, sem que nenhuma
alteração seja feita no modelo após o teste.

Estratificada e repetida refere-se à técnica *Repeated Holdout*
[@hilborn2012repeated], em que múltiplas divisões aleatórias do conjunto
são feitas, o processo de treinamento é executado em todas as
subdivisões para obter a média; selecionando-se o modelo mais próximo da
média.

Isso evita vieses de treinamento, em que o modelo é selecionado de forma
a performar melhor em uma porção específica dos dados, que não
necessariamente reflete a distribuição real [@ng2018machine].

Dois desafios comuns nessa etapa são o viés (*bias*) e o sobreajuste
(*overfitting*). O viés ocorre quando o modelo faz suposições simplistas
demais, falhando em capturar padrões relevantes (subajuste). Já o
*overfitting* (sobreajuste) acontece quando o modelo \"decora\" o ruído
dos dados de treinamento, apresentando desempenho excelente nos dados
conhecidos, mas falhando drasticamente em novos casos
[@zhou2021machine].

#### Feature Selection

A seleção de features (do inglês, Feature Selection) constitui uma etapa
fundamental no desenvolvimento de modelos preditivos, pois tem por
objetivo identificar o subconjunto de variáveis de entrada que mais
contribui para a capacidade preditiva do modelo, ao mesmo tempo em que
elimina atributos redundantes, irrelevantes ou ruidosos.

A presença de features irrelevantes pode degradar o desempenho de
estimadores [@guyon2003introduction], aumentar o custo computacional do
treinamento e dificultar a interpretabilidade dos resultados ---
consideração especialmente relevante no contexto deste trabalho, dado o
objetivo de explicabilidade das predições.

De modo geral, as técnicas de seleção de features são classificadas em
três categorias principais: métodos de filtro (*filter methods*), que
avaliam as variáveis com base em métricas estatísticas independentemente
do algoritmo de aprendizado; métodos *wrapper*, que utilizam o próprio
estimador como critério de seleção por meio de busca iterativa; e
métodos embutidos (*embedded methods*), nos quais a seleção ocorre
implicitamente durante o treinamento do modelo
[@chandrashekar2014survey].

Neste trabalho, a decisão foi feita por uma abordagem de filtro baseada
em variância.

O método de seleção por limiar de variância (*Variance Threshold*)
remove variáveis cujo valor de variância calculado sobre o conjunto de
dados é inferior a um limiar predefinido. A premissa subjacente é que
atributos com variação muito baixa --- na prática, aqueles que assumem o
mesmo valor na quase totalidade das amostras --- carregam informação
discriminativa insuficiente para contribuir com o modelo preditivo
[@pedregosa2011scikit].

## Modelagem Preditiva com Regressão {#regression}

A análise preditiva utiliza técnicas de aprendizado de máquina para
fazer previsões sobre eventos futuros com base em dados históricos. No
domínio jurídico, isso pode se traduzir na previsão de desfechos de
casos ou, como neste estudo, na estimativa de valores de indenização.

A regressão é uma tarefa de aprendizado supervisionado cujo objetivo é
prever um valor de saída contínuo e numérico. Diferentemente da
classificação, que prevê uma categoria (e.g., \"procedente\" ou
\"improcedente\"), a regressão estima uma quantidade, como o valor
monetário de uma indenização por dano moral [@kuhn2013applied].

Existem diversos algoritmos que podem ser utilizados para a tarefa de
regressão. Neste trabalho serão usados os algoritmos abordados nas
seções adiante.

### Árvores de Decisão

Uma Árvore de Decisão (*Decision Tree*) é um algoritmo de aprendizado de
máquina que constrói um modelo preditivo na forma de uma estrutura de
árvore [@blockeel2023decision]. Cada nó interno da árvore representa uma
pergunta sobre um dos atributos do caso (e.g., \"O atraso do voo foi
maior que 4 horas?\"), cada ramo corresponde ao resultado desse teste, e
cada nó folha armazena uma predição --- a média dos valores-alvo das
amostras de treinamento que chegaram àquela folha, no caso da regressão.

O processo de construção da árvore é recursivo: a cada nó, o algoritmo
seleciona o atributo e o limiar de divisão que minimizam uma medida de
impureza nos subconjuntos resultantes. Para regressão, o critério mais
comum é a redução do erro quadrático médio (MSE), de modo que cada
divisão produza subconjuntos nos quais os valores-alvo sejam tão
homogêneos quanto possível.

Uma das principais vantagens deste algoritmo é sua alta
interpretabilidade, pois o fluxo de decisões que leva a uma previsão
pode ser facilmente visualizado e compreendido. O modelo desenvolvido
neste trabalho, o *DecisionTreeRegressor*, é uma implementação deste
conceito para tarefas de regressão, em que, ao final das perguntas, o
modelo responde com a média de casos com as mesmas características.

### Random Forest

O *Random Forest* é um algoritmo de aprendizado de máquina baseado no
princípio de ensemble learning [@breiman2001random]. A ideia central
consiste em construir um grande número de Árvores de Decisão
independentes durante a fase de treinamento e combinar suas predições
individuais --- por meio de média, no caso de regressão --- para
produzir uma estimativa final mais robusta e com menor variância do que
aquela obtida por uma única árvore.

O fundamento teórico do método decorre da decomposição viés-variância do
erro de generalização. Uma única árvore profunda possui baixo viés
(ajusta-se bem ao conjunto de treinamento), mas alta variância (é
sensível às particularidades da amostra). Ao combinar $B$ árvores
treinadas em amostras distintas, a variância do estimador resultante é
reduzida por um fator proporcional a $1/B$, desde que as árvores sejam
suficientemente descorrelacionadas entre si.

Para garantir a diversidade entre as árvores do conjunto, o algoritmo
emprega duas estratégias complementares. A primeira é o *bootstrap
aggregating (bagging)*, na qual cada árvore é treinada sobre uma amostra
distinta do conjunto de treinamento, obtida por amostragem com
reposição. Em média, cada amostra *bootstrap* contém cerca de 63,2% das
observações originais; as demais (denominadas *out-of-bag*) podem ser
utilizadas como estimativa interna de erro de generalização sem
necessidade de um conjunto de validação separado [@breiman2001random]. A
segunda é a seleção aleatória de subconjuntos de features a cada nó de
divisão, apenas um subconjunto aleatório de $m$ atributos (tipicamente
$m = \lfloor p/3 \rfloor$ para regressão, onde $p$ é o número total de
*features*) é considerado como candidato à divisão. Esse mecanismo
impede que atributos altamente preditivos dominem todas as árvores,
introduzindo diversidade estrutural no conjunto.

### Gradient Boosting

O *Gradient Boosting* é um método de ensemble que constrói um modelo
preditivo de forma aditiva e sequencial, diferindo do *Random Forest*
pelo fato de que cada modelo base --- tipicamente uma Árvore de Decisão
rasa --- é treinado não sobre uma amostra aleatória dos dados originais,
mas sobre os resíduos do modelo acumulado até a iteração anterior. A
formulação geral do algoritmo [@friedman2001greedy], que o descreveu
como um procedimento de otimização funcional no espaço das funções,
utilizando o gradiente negativo da função de perda como sinal de
treinamento a cada iteração.

Formalmente, o método constrói iterativamente um preditor
$F_m(\mathbf{x})$ da seguinte forma. Dado um conjunto de treinamento
$\{(\mathbf{x}_i, y_i)\}_{i=1}^n$ e uma função de perda diferenciável
$L(y, F(\mathbf{x}))$, inicializa-se $F_0(\mathbf{x})$ com uma constante
(tipicamente a média de $y$). A cada iteração $m = 1, \ldots, M$:

1.  Calculam-se os pseudo-resíduos
    $r_{im} = -\left[\frac{\partial L(y_i, F(\mathbf{x}_i))}{\partial F(\mathbf{x}_i)}\right]_{F = F_{m-1}}$,
    que correspondem ao gradiente negativo da função de perda avaliado
    no modelo corrente;

2.  Ajusta-se uma árvore rasa $h_m(\mathbf{x})$ aos pseudo-resíduos;

3.  Atualiza-se o modelo: $$\begin{equation}
            F_m(\mathbf{x}) = F_{m-1}(\mathbf{x}) + \eta \cdot h_m(\mathbf{x})
    \end{equation}$$ onde $\eta \in (0, 1]$ é a taxa de aprendizado
    (*learning rate*), um hiperparâmetro que controla a contribuição de
    cada árvore individual e atua como mecanismo de regularização.

Para a função de perda quadrática $L(y, F) = \frac{1}{2}(y - F)^2$, os
pseudo-resíduos reduzem-se exatamente aos resíduos ordinários
$r_{im} = y_i - F_{m-1}(\mathbf{x}_i)$, tornando a interpretação
intuitiva: cada árvore corrige os erros que o modelo anterior não foi
capaz de capturar.

O algoritmo apresenta alto poder preditivo em dados estruturados e
tabulares, tendo se destacado em diversas competições de aprendizado de
máquina [@chen2016xgboost]. Contudo, é mais suscetível ao sobre-ajuste
(*overfitting*) do que o *Random Forest* quando os hiperparâmetros não
são devidamente ajustados, exigindo controle cuidadoso.

### Linear Regression

A Regressão Linear é um dos modelos estatísticos mais amplamente
estudados e utilizados, constituindo a base conceitual para grande parte
dos algoritmos modernos de aprendizado supervisionado.

O modelo postula que a variável de resposta $y$ é uma combinação linear
de $p$ variáveis preditoras $x_1, x_2, \ldots, x_p$, acrescida de um
termo de erro aleatório $\varepsilon$ [@montgomery2012introduction]:

$$\begin{equation}
    y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \cdots + \beta_p x_p + \varepsilon
\end{equation}$$

Os parâmetros
$\boldsymbol{\beta} = (\beta_0, \beta_1, \ldots, \beta_p)^\top$ são
estimados pelo método dos Mínimos Quadrados Ordinários (MQO), que
minimiza a soma dos quadrados dos resíduos entre os valores observados e
os preditos:

$$\begin{equation}
    \hat{\boldsymbol{\beta}} = \underset{\boldsymbol{\beta}}{\arg\min} \sum_{i=1}^{n} \left(y_i - \beta_0 - \sum_{j=1}^{p} \beta_j x_{ij}\right)^2 = (\mathbf{X}^\top \mathbf{X})^{-1} \mathbf{X}^\top \mathbf{y}
\end{equation}$$

Neste trabalho, a Regressão Linear cumpre o papel de modelo de
referência (*baseline*), servindo como parâmetro comparativo para
avaliar o ganho de desempenho proporcionado pelos modelos não-lineares.
Sua inclusão é justificada pela transparência e interpretabilidade dos
coeficientes estimados: cada peso quantifica diretamente o impacto
marginal da variável sobre o valor predito da indenização, o que é
relevante no contexto jurídico.

### Multi-Layer Perceptron

O *Multi-Layer Perceptron* (MLP) é uma arquitetura de rede neural
artificial composta por uma camada de entrada, uma ou mais camadas
ocultas e uma camada de saída, em que todos os neurônios de camadas
adjacentes estão completamente conectados (*fully connected*). O MLP
pertence à categoria das redes neurais de propagação direta
(*feedforward*) e constitui um dos modelos fundamentais do aprendizado
profundo (*deep learning*).

Cada neurônio $j$ na camada oculta $\ell$ computa uma transformação
não-linear da combinação linear ponderada de suas entradas:
$$\begin{equation}
    a_j^{(\ell)} = \sigma\!\left(\sum_{k} w_{jk}^{(\ell)}\, a_k^{(\ell-1)} + b_j^{(\ell)}\right)
\end{equation}$$ onde $w_{jk}^{(\ell)}$ são os pesos sinápticos,
$b_j^{(\ell)}$ é o viés (*bias*), e $\sigma(\cdot)$ é a função de
ativação --- tipicamente a Unidade Linear Retificada (ReLU,
$\sigma(z) = \max(0, z)$) nas camadas ocultas, por sua eficiência
computacional e por mitigar o problema do gradiente evanescente
[@goodfellow2016deep]. Para tarefas de regressão, a camada de saída
emprega função de ativação linear, produzindo diretamente um valor
contínuo.

A principal vantagem do MLP reside na sua capacidade de aproximar
funções arbitrariamente complexas, conforme demonstrado pelo Teorema da
Aproximação Universal [@hornik1989multilayer]. Entretanto, essa
flexibilidade tem como contrapartida a necessidade de maior volume de
dados para treinamento, sensibilidade à escala das variáveis de entrada
e maior custo computacional. A presença de dados insuficientes --- como
no caso do presente estudo, com 1.178 sentenças --- pode limitar o ganho
obtido por arquiteturas mais profundas.

### Support Vector Machine

O algoritmo de Support Vector Machine (SVM), originalmente desenvolvido
para tarefas de classificação [@cortes1995support], foi posteriormente
estendido ao domínio da regressão sob a denominação *Support Vector
Regression* (SVR) [@drucker1996support].

Enquanto o SVM de classificação busca o hiperplano que maximiza a margem
entre as classes, o SVR busca encontrar uma função
$f(\mathbf{x}) = \mathbf{w}^\top \mathbf{x} + b$ que aproxime os
valores-alvo dentro de uma faixa de tolerância $\varepsilon$, ao mesmo
tempo em que é tão \"plana\" quanto possível.

O *SVR* busca encontrar uma função f(x) que se desvie no máximo uma
margem dos valores-alvo observados, ao mesmo tempo em que é tão plana
quanto possível, o que confere ao modelo uma capacidade de generalização
superior à da minimização simples do erro quadrático médio.

Formalmente, o SVR resolve o seguinte problema de otimização:

$$\begin{equation}
    \underset{\mathbf{w},\, b,\, \boldsymbol{\xi},\, \boldsymbol{\xi}^*}{\min}\; \frac{1}{2}\|\mathbf{w}\|^2 + C \sum_{i=1}^n (\xi_i + \xi_i^*)
\end{equation}$$ sujeito a: $$\begin{align}
    y_i - f(\mathbf{x}_i) &\leq \varepsilon + \xi_i \nonumber\\
    f(\mathbf{x}_i) - y_i &\leq \varepsilon + \xi_i^* \nonumber\\
    \xi_i,\, \xi_i^* &\geq 0 \nonumber
\end{align}$$

onde $C > 0$ é o parâmetro de regularização (penalidade por violações da
margem) e $\xi_i$, $\xi_i^*$ são variáveis de folga (*slack variables*)
que permitem erros acima de $\varepsilon$ [@smola2004tutorial].

A função de perda implícita nessa formulação é a perda
$\varepsilon$-insensível: erros menores que $\varepsilon$ recebem custo
zero, e apenas os pontos cujos resíduos ultrapassam essa zona de
tolerância --- denominados **vetores de suporte** --- contribuem para a
definição do modelo. Isso confere ao SVR robustez natural a valores
discrepantes (*outliers*) suaves, propriedade relevante no presente
domínio, em que os valores de indenização por dano moral exibem ampla
dispersão.

A principal característica do SVR é a utilização de uma função de perda
insensível a erros menores que a margem (zona de tolerância): apenas os
pontos que residem fora dessa faixa --- denominados vetores de suporte
--- influenciam o modelo.

Isso confere robustez a outliers suaves na variável de resposta,
propriedade relevante no presente domínio, em que os valores de
indenização por dano moral exibem dispersão considerável.

### Naive Bayes

O classificador Naive Bayes é um modelo probabilístico baseado no
Teorema de Bayes, que descreve a probabilidade posterior de uma hipótese
H dado um conjunto de evidências E:
$$P(H | E) = \frac{P(E | H) \cdot P(H)} {P(E)}$$ onde $P(H)$ é a
probabilidade *a priori* da hipótese, $P(E \mid H)$ é a verossimilhança
das evidências dado que $H$ é verdadeira, e $P(H \mid E)$ é a
probabilidade *a posteriori* que se deseja estimar
[@mitchell1997machine].

No contexto de classificação com $K$ classes e $p$ atributos
$\mathbf{x} = (x_1, \ldots, x_p)$, o classificador de Bayes ótimo
selecionaria a classe $c^*$ que maximiza a probabilidade posterior
$P(c \mid \mathbf{x}) \propto P(\mathbf{x} \mid c)\, P(c)$. O desafio
está em estimar a verossimilhança conjunta $P(\mathbf{x} \mid c)$, que
requer quantidades exponenciais de dados para alta dimensionalidade. O
*Naive Bayes* contorna essa dificuldade mediante a hipótese de
independência condicional entre os atributos dado o rótulo:

$$\begin{equation}
    P(\mathbf{x} \mid c) = \prod_{j=1}^{p} P(x_j \mid c)
\end{equation}$$

O qualificativo "ingênuo" (*naive*) refere-se exatamente a essa
pressuposição, raramente verificada na prática, mas que reduz
drasticamente o número de parâmetros a estimar e produz, paradoxalmente,
bons resultados em diversas tarefas --- sobretudo quando os dados são
escassos [@zhang2004optimality]. demonstraram que o *Naive Bayes* pode
ser ótimo mesmo quando a hipótese de independência é violada, desde que
as dependências entre atributos não afetem sistematicamente a decisão de
classificação.

A variante gaussiana (*Gaussian Naive Bayes*) assume que cada atributo,
condicionado à classe, segue uma distribuição normal: $$\begin{equation}
    P(x_j \mid c) = \frac{1}{\sqrt{2\pi\sigma_{jc}^2}} \exp\!\left(-\frac{(x_j - \mu_{jc})^2}{2\sigma_{jc}^2}\right)
\end{equation}$$ onde $\mu_{jc}$ e $\sigma_{jc}^2$ são a média e a
variância do atributo $j$ na classe $c$, estimadas diretamente dos dados
de treinamento. No contexto de regressão empregado neste trabalho, o
*GaussianNB* do *Scikit-learn* foi adaptado ao problema contínuo por
meio de discretização dos valores-alvo em faixas de indenização.

Apesar de suas hipóteses simplificadoras tornarem-no frequentemente
inferior a modelos de *ensemble* em dados tabulares estruturados, a
inclusão do *Naive Bayes* neste estudo cumpre papel metodológico:
possibilita avaliar em que medida as relações presentes no conjunto de
dados podem ser capturadas por um modelo com fundamentos puramente
probabilísticos, estabelecendo um piso de referência interpretável para
a comparação com os demais algoritmos.

## Inteligência Artificial Explicável (XAI) {#xai}

A crescente utilização de modelos de IA em áreas críticas como o Direito
levanta a questão da transparência. Muitos algoritmos complexos
funcionam como uma \"caixa-preta\" (*black box*), tornando difícil para
um ser humano compreender como uma decisão específica foi alcançada
[@de2022caixa]. A Inteligência Artificial Explicável (XAI) é o campo de
pesquisa que busca desenvolver técnicas para tornar os modelos de IA
mais transparentes e interpretáveis.

### SHapley Additive exPlanations (SHAP)

O *SHAP* é um *framework* unificado para a interpretação de modelos
preditivos de dados estruturados, baseado no conceito de valores de
*Shapley* da teoria dos jogos cooperativos [@salih2025perspective]. Ele
quantifica a contribuição de cada fator (ou *feature*) do caso para o
resultado da predição. Para uma determinada previsão, o *SHAP* calcula
como cada informação (e.g., o tempo de atraso do voo, a ocorrência de
extravio de bagagem) alterou o valor final em relação a um valor base (a
média das predições).

Isso permite gerar explicações tanto para casos individuais (explicações
locais) quanto para o comportamento geral do modelo (explicações
globais), sendo uma ferramenta poderosa para garantir a transparência e
a confiabilidade das decisões algorítmicas.

#### Fundamento: Valores de Shapley

Na teoria dos jogos, dado um conjunto de $p$ jogadores e uma função de
valor $v: 2^p \to \mathbb{R}$ que associa a cada subconjunto (coalizão)
$S \subseteq \{1, \ldots, p\}$ um ganho $v(S)$, o valor de Shapley do
jogador $j$ é definido como a contribuição marginal média desse jogador,
considerando todas as ordens possíveis de entrada na coalizão:

$$\begin{equation}
    \phi_j(v) = \sum_{S \subseteq \{1,\ldots,p\} \setminus \{j\}} \frac{|S|!\,(p - |S| - 1)!}{p!} \left[v(S \cup \{j\}) - v(S)\right]
\end{equation}$$

Os valores de Shapley satisfazem quatro axiomas desejáveis:
**eficiência** (a soma das contribuições de todos os jogadores iguala o
ganho total), **simetria** (jogadores equivalentes recebem a mesma
contribuição), **nulidade** (jogadores que não contribuem recebem zero)
e **aditividade** (valores de jogos combinados podem ser somados).

# Trabalhos relacionados {#ch:trabalhos_relacionados}

A aplicação de Inteligência Artificial no domínio jurídico, embora
promissora, não é um campo inexplorado. Diversos pesquisadores, tanto no
cenário nacional quanto internacional, têm se dedicado a desenvolver
modelos preditivos para uma variedade de tarefas.

Esta seção posiciona o presente trabalho em relação à literatura
existente, destacando as sinergias e, sobretudo, as lacunas que esta
pesquisa busca preencher, com foco na predição de valores de indenização
por meio de regressão e na aplicação de técnicas de explicabilidade.

## Análise Preditiva de Decisões Judiciais

A predição de resultados judiciais é uma das áreas mais investigadas na
interseção entre IA e Direito. Um dos trabalhos pioneiros nessa frente,
conduzido por , utilizou técnicas de Processamento de Linguagem Natural
(PLN) e modelos de *Support Vector Machine* (SVM) para prever as
decisões do Tribunal Europeu dos Direitos Humanos, alcançando uma
acurácia de 79% e demonstrando a viabilidade de usar o conteúdo textual
das petições para antever seus desfechos.

Ainda no cenário internacional, estabeleceram um marco ao prever
decisões da suprema corte com uma base de dados histórica, abrangendo
quase dois séculos (1816-2015). Sua pesquisa desenvolveu um modelo
generalista (\"General Approach\") usando o algoritmo *Random Forest*
(também testado neste projeto) para prever votos de juízes e resultados
de casos (afirma/reverte) para a Suprema Corte dos Estados Unidos com
70% de acurácia.

No contexto brasileiro, a pesquisa de comparou o desempenho de
diferentes classificadores, como Redes Neurais e Árvores de Regressão,
para prever o resultado de casos de homicídio e corrupção, concluindo
que a escolha do algoritmo ideal depende fortemente do subconjunto de
dados analisado.

Já a pesquisa mais recente de utilizou ferramentas mais complexas de
Aprendizado Profundo (*Deep Learning*) para propor uma abordagem para
prever decisões de cortes brasileiras, focando não apenas no resultado,
mas se a decisão seria unânime ou não, alcançando F1-score de 80%.

Na mesma linha, exploraram diversas técnicas de aprendizado de máquina
para a tarefa de classificação de decisões judiciais, consolidando a
validade desses métodos para a análise de dados jurídicos no Brasil.

Esses trabalhos, embora fundamentais, concentram-se na tarefa de
*classificação* (prever um resultado categórico), enquanto a presente
pesquisa se dedica à *regressão* (prever um valor contínuo).

## Regressão Aplicada à Predição de Indenizações

A predição de valores monetários em sentenças judiciais, uma tarefa de
regressão, é mais específica e menos explorada.

A pesquisa que mais se aproxima deste projeto foi desenvolvida por , que
testaram e compararam múltiplos algoritmos de regressão para prever o
valor de indenização por \"sofrimento mental\" em casos de acidentes de
carro fatais em Taiwan. Os autores concluíram que o modelo *Random
Forest* apresentou o melhor desempenho. Embora tenham realizado uma
análise de importância das *features*, uma técnica mais simples de
explicabilidade, os pesquisadores não aplicaram métodos de XAI para
dados estruturados e mais robustos como o *SHAP*.

Outro estudo similar ao Taiwanês, mais recente, foi , dedicado a prever
o montante de compensação financeira por danos em cortes polonesas, usou
algoritmos como *Random Forest* e *XGBoost*; bem como Processamento de
Linguagem Natural (NLP) com BERT, além de outras técnicas de *Machine
Learning* para identificar os fatores mais relevantes, concluindo que o
tipo de lesão física e o grau de parentesco eram as variáveis de maior
impacto no resultado.

No âmbito do próprio projeto Concil-IA, do qual este trabalho faz parte,
pesquisas anteriores pavimentaram o caminho para a modelagem aqui
proposta.

O trabalho de utilizou técnicas de clusterização para explorar a mesma
base de sentenças sobre falhas no transporte aéreo, sendo fundamental
para a identificação inicial dos fatores de maior relevância.

Posteriormente, desenvolveram um dos primeiros modelos de regressão para
prever o dano moral nesse mesmo contexto, validando a abordagem e
estabelecendo uma base de comparação de desempenho.

Essa escassez de literatura específica sobre regressão monetária, em
contraste com a abundância de classificadores, evidencia a complexidade
da tarefa: enquanto a classificação lida com categorias finitas
(procedente/improcedente), a regressão precisa mapear nuances subjetivas
em uma escala numérica contínua.

## Análise Comparativa dos Trabalhos Relacionados

A
Tabela [\[tab:trabalhos_relacionados\]](#tab:trabalhos_relacionados){reference-type="ref"
reference="tab:trabalhos_relacionados"} apresenta uma síntese
comparativa dos principais trabalhos relacionados identificados na
literatura.

## A Lacuna da Explicabilidade e a Contribuição Deste Trabalho

Apesar dos avanços na predição, a questão da transparência permanece um
desafio central. A preocupação com o efeito \"caixa-preta\" dos modelos
de IA no Direito é amplamente discutida na literatura.

Embora trabalhos como o de tenham abordado a importância dos fatores, a
aplicação de métodos robustos de XAI, como o *SHAP*, ainda é incipiente
na área, especialmente em modelos de regressão para o Direito do
Consumidor brasileiro.

Diante do exposto, a principal contribuição deste trabalho é preencher
essa lacuna, ao integrar sistematicamente três áreas:

1.  **A modelagem de regressão** para predição de valores de dano moral,
    aprofundando os resultados obtidos por ;

2.  **O contexto específico do Direito do Consumidor** brasileiro,
    utilizando uma base de dados estruturada por especialistas de
    domínio;

3.  **A aplicação de uma técnica de XAI mais elaborada para dados
    estruturados (*SHAP*)** para fornecer explicações locais e globais
    para as predições do modelo, tornando-o transparente e auditável
    para o usuário final.

Dessa forma, esta pesquisa não apenas desenvolve um modelo preditivo,
mas o apresenta como uma ferramenta explicável, alinhada às diretrizes
éticas para o uso de IA no Judiciário, e com potencial de aplicação em
plataformas de Resolução de Disputas Online (ODR) para auxiliar no
processo de conciliação.

# Metodologia {#ch:metodologia}

O desenvolvimento deste trabalho seguiu uma abordagem quantitativa para
o modelo e qualitativa para a explicabilidade; com a aplicação de
técnicas de Ciência de Dados e Aprendizado de Máquina para a construção
de um modelo preditivo de regressão e técnicas de Inteligência
Artificial Explicável para permitir a explicação e interpretação de
dados por usuários leigos.

No escopo específico deste trabalho, o foco recai sobre as etapas de
processamento, modelagem e explicabilidade, conforme destacado no fluxo
da Figura [4.1](#fig:project-pipeline){reference-type="ref"
reference="fig:project-pipeline"}

<figure id="fig:project-pipeline" data-latex-placement="H">
<img src="./images/Project-Pipeline.png" style="width:60.0%" />
<figcaption>Pipeline desse projeto</figcaption>
</figure>

Entretanto, o processo metodológico completo do projeto Concil-IA
inclui, além das etapas desse trabalho, a preparação dos dados e
disponibilização do modelo:

::: minipage
1.  Coleta de Dados (na forma de sentenças judiciais)

2.  Anonimização das sentenças (removendo dados sensíveis)

3.  Seleção de Features (via clusterização por palavras mais comuns)

4.  Estruturação dos Features por especialistas de domínio (alunos de
    Graduação e Pós-Graduação em Direito).

5.  (O presente trabalho)

6.  Disponibilização do modelo desenvolvido a partir dos dados em uma
    interface web pública
:::

\
\
As seções subsequentes detalham os recursos utilizados e as etapas
percorridas, partindo da origem dos dados jurídicos
([4.1](#sec:base_dados){reference-type="ref"
reference="sec:base_dados"}), passando pelas ferramentas computacionais
empregadas, e culminando no fluxo de engenharia de atributos e
treinamento dos modelos inteligentes.

## Base de Dados e Ferramentas Computacionais {#sec:base_dados}

A fundamentação empírica deste estudo reside em um conjunto de sentenças
judiciais reais e no ecossistema de bibliotecas da linguagem Python,
escolhidos para garantir a reprodutibilidade e a robustez das análises.

A seguir, detalha-se a composição do *dataset* e o ambiente de
desenvolvimento.

### Base de Dados {#sub:dataset}

A base de dados é composta por 1.178 sentenças proferidas pelo Juizado
Especial Cível da UFSC, versando especificamente sobre falhas na
prestação de serviços de transporte aéreo à luz do Código de Defesa do
Consumidor.

Os dados, anonimizados em conformidade com a Lei Geral de Proteção de
Dados (LGPD), foram estruturados e extraídos por especialistas de
domínio (alunos de Graduação e Pós-Graduação em Direito) para arquivos
no formato CSV (*comma-separated values*). Após a anonimização, que
garantiu a supressão de identificadores sensíveis das partes,
procedeu-se à extração das variáveis (ou *features*) relevantes para a
quantificação do dano. A tabela
[4.1](#tab:feature_desc){reference-type="ref"
reference="tab:feature_desc"} apresenta as variáveis estruturadas
utilizadas neste estudo.

::: {#tab:feature_desc}
  Feature                             Descrição
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  direito de arrependimento           O consumidor tentou cancelar ou alterar a compra no prazo de 7 dias, mas não lhe foi permitido fazê-lo.
  descumprimento de oferta            A empresa fornecedora não cumpriu com o ofertado ao consumidor(a), seja no valor da passagem, seja no assento no avião ou situações correlatas.
  extravio definitivo                 Uma ou mais bagagens foram extraviadas e nunca foram recuperadas.
  extravio temporário                 Uma ou mais bagagens foram extraviadas e posteriormente recuperadas.
  intervalo extravio temporário       O tempo decorrido até recuperar a bagagem, caso haja extravio temporário
  violação, furto ou avaria           Adulteração da bagagem ou um item dela
  cancelamento/alteração de destino   O consumidor não foi levado ao destino inicial
  atraso de vôo                       O consumidor foi levado ao destino inicial, mas com atraso maior que 4 horas
  intervalo atraso                    O tempo decorrido até o consumidor chegar ao seu destino, caso haja atraso de vôo
  culpa exclusiva consumidor          Todos os problemas relatados decorrem de ações ou inações do consumidor.
  condições climáticas / fechamento   Evento imprevisível e inevitável que comprovadamente impediu o aeroporto de operar.
  no show                             Cancelamento automático do vôo de retorno em razão exclusiva do não comparecimento à viagem de ida, sem concordância do consumidor.
  overbooking                         Venda de assentos em quantidade superior a comportada pela aeronave fazendo com que o consumidor não embarcasse.
  assistência cia aérea               A companhia aérea forneceu auxílio concreto ao consumidor para enfrentar o problema de atraso de voo ou cancelamento sem realocação/alteração de destino, e essa assistência inclui hospedagem, alimentação, ou transporte alternativo.
  hipervulnerável                     O consumidor era idoso, gestante, possuía deficiência, fazia uso de medicamentos ou estava acompanhado de criança (entende-se criança a(o) infante que tem até 12 anos incompletos).

  : Descrição das Features
:::

Ressalta-se que, embora o projeto Concil-IA possua iniciativas de
extração automatizada de dados [@pereira2025using], conforme descrito na
tabela [4.2](#tab:extraction_modes){reference-type="ref"
reference="tab:extraction_modes"}, este trabalho utiliza exclusivamente
o conjunto de dados estruturado e validado manualmente (*Gold
Standard*), visando minimizar ruídos decorrentes de erros de
interpretação automática de texto nesta fase de validação do modelo.

::: {#tab:extraction_modes}
  Modo de Extração   Número de Entradas
  ------------------ --------------------
  Manual             1178
  Automática         687

  : Proporção de modalidades de extração
:::

A tabela [4.3](#tab:features_distribution){reference-type="ref"
reference="tab:features_distribution"} mostra a distribuição de valores
para cada feature encontrada na base de dados manualmente extraída.

::: {#tab:features_distribution}
  Features:                       N        S
  ------------------------------- -------- --------
  direito de arrependimento       98,65%   1,35%
  descumprimento de oferta        99,15%   0,85%
  extravio definitivo             96,86%   3,14%
  extravio temporário             86,84%   13,16%
  violação furto avaria           95,67%   4,33%
  cancelamento                    85,48%   14,52%
  atraso                          51,19%   48,81%
  culpa exclusiva do consumidor   98,39%   1,61%
  fechamento do aeroporto         98,64%   1,36%
  no show                         96,43%   3,56%
  overbooking                     96,86%   3,14%
  assistência cia aérea           83,53%   16,47%
  hipervulnerável                 96,10%   3,90%

  : Distribuição dos features na base de dados manualmente extraída
:::

### Ferramentas Computacionais

A implementação do *pipeline* de Ciência de Dados foi realizada na
linguagem Python (versão 3.13), selecionada por sua ampla comunidade e
suporte a bibliotecas de Aprendizado de Máquina. A tabela
[4.4](#tab:python_libs){reference-type="ref"
reference="tab:python_libs"} resume as principais bibliotecas
empregadas.

::: {#tab:python_libs}
  Categoria                           Ferramentas/Bibliotecas                                                                                                                                       Usabilidade Principal
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------
  Manipulação e tratamento de dados   pandas, numpy, Boruta, scipy                                                                                                                                  Limpeza, filtragem e transformação de dados
  Modelagem preditiva                 scikit-learn (DecisionTreeRegressor, RandomForestRegressor, GradientBoostingRegressor, LinearRegression, MLPRegressor, GaussianNB, SVR, RandomizedSearchCV)   Construção, avaliação e seleção de modelos de regressão
  Visualização e exportação           matplotlib, graphviz, tree.plot_tree, tree.export_graphviz, joblib, seaborn                                                                                   Geração de gráficos e visualização de árvores de decisão
  Explicabilidade (XAI)               shap (shap.Explainer, shap.plots.waterfall, shap.plots.bar)                                                                                                   Interpretação e explicação dos resultados dos modelos
  Utilitários e suporte               joblib, json, tqdm, packaging, python-dateutil, pytz, typing_extensions, tzdata                                                                               Suporte à execução e ao ambiente computacional

  : Bibliotecas python utilizadas
:::

As versões, uso específico, detalhamento e bibliotecas adicionais
encontram-se no Apêndice [8](#ch:python_versions){reference-type="ref"
reference="ch:python_versions"}.

## Pipeline de Desenvolvimento do Modelo

O desenvolvimento do modelo preditivo seguiu um fluxo iterativo composto
por três grandes fases

1.  Filtragem de dados e seleção de *features*,

2.  Pré-processamento dos dados brutos,

3.  Treinamento e seleção de algoritmos,

4.  Implementação da camada de explicabilidade.

Cada uma destas fases envolveu decisões de projeto visando equilibrar a
precisão estatística com a coerência jurídica.

### Pré-processamento e Engenharia de Atributos

Como detalhado na seção [4.1.1](#sub:dataset){reference-type="ref"
reference="sub:dataset"}, a base de dados pela qual o modelo se guiará
foi estruturada em tabelas de dados (por especialistas de domínio) a
partir de sentenças judiciais (anonimizadas) de processos movidos por
consumidores à companhias aéreas.

Inicialmente, realizou-se a discretização das variáveis contínuas de
tempo (atraso e extravio de bagagem), conforme os intervalos tipicamente
utilizados na jurisprudência, apresentados nas tabelas
[4.5](#tab:faixas-intervalo-de-extravio){reference-type="ref"
reference="tab:faixas-intervalo-de-extravio"} e
[4.6](#tab:faixas-intervalo-de-atraso){reference-type="ref"
reference="tab:faixas-intervalo-de-atraso"}.

::: {#tab:faixas-intervalo-de-extravio}
  Faixa   Intervalo do Extravio (Horas)   Frequência na Base de Dados Manualmente Extraída
  ------- ------------------------------- --------------------------------------------------
  0       0                               86,59 %
  1       1 - 24                          3,06 %
  2       25 - 72                         4,57 %
  3       73 - 168                        3,23 %
  4       169                             2,55 %

  : Faixas de Intervalo de Extravio
:::

::: {#tab:faixas-intervalo-de-atraso}
  Faixa   Intervalo de Atraso (HH:MM)        Frequência na Base de Dados Manualmente Extraída
  ------- ---------------------------------- --------------------------------------------------
  -1      Consumidor não chegou ao destino   14,52 %
  0       0                                  50,25 %
  1       0:01 - 3:59                        2,38 %
  2       4:00 - 7:59:00                     10,70 %
  3       8:00 - 11:59                       10,78 %
  4       12:00 - 15:59                      7,56 %
  5       16:00 - 23:59                      6,03 %
  6       24:00 - 27:59                      8,74 %
  7       28:00                              3,56 %

  : Faixas utilizadas no feature intervalo de atraso
:::

##### Tratamento de Variáveis e Filtros Lógicos

::: {#tab:start_data}
  sentenca                        1
  ------------------------------- --------------
  direito_de_arrependimento       N
  descumprimento_de_oferta        N
  extravio_definitivo             N
  extravio_temporario             S
  intervalo_extravio_temporario   2:00
  violacao_furto_avaria           S
  cancelamento                    N
  atraso                          S
  intervalo_atraso                4:00
  culpa_exclusiva_consumidor      N
  fechamento_aeroporto            N
  noshow                          N
  overbooking                     N
  assistencia_cia_aerea           N
  hipervulneravel                 N
  Dano-Moral                      R\$ 10000,00

  : Exemplo de entrada inicial
:::

A tabela [4.7](#tab:start_data){reference-type="ref"
reference="tab:start_data"} demonstra a formatação inicial, organizada
pelos especialistas de domínio, após a qual realizou-se a conversão de
variáveis categóricas para formatos numéricos categóricos e a remoção
estratégica de colunas, conforme detalhado adiante.

*Features* categóricos foram convertidos em numéricos mediante
substituição binária --- \"Sim\" ou \"S\" é substituído por '1', 'Não'
ou \"N\" por '0' e valores não identificados por '0' também --- ao passo
que atributos contínuos, como os intervalos temporais mencionados acima,
foram discretizados em faixas baseadas na distribuição observada, usando
o método dos quartis [@pinheiro2009estatistica].

Optou-se pela exclusão de casos improcedentes e de variáveis que atuam
como \"fatores de anulação\" do dano moral. Essa decisão justifica-se
pois tais fatores são determinísticos: sua presença implica,
juridicamente, a inexistência de dever de indenizar.

Portanto, os *features* \"culpa exclusiva do consumidor\" e \"condições
climáticas/fechamento do aeroporto\" são verificadas na interface do
*website* e não no modelo. --- Ou seja, antes do usuário poder inserir
os fatores específicos do seu caso, ele é questionado sobre as condições
climáticas do momento de seu vôo e se os problemas não decorrem de suas
ações. Caso responda sim, é informado diretamente que a indenização por
dano moral provavelmente será nula e desencorajado de usar o modelo.

Adicionalmente, aplicou-se uma inversão lógica no atributo \"assistência
da companhia aérea\". Originalmente um fator atenuante, ele foi
transformado na variável \"desamparo\", que é contabilizada apenas
quando a empresa falha em prestar auxílio. Com isso, buscou-se uma
monotonicidade positiva, onde a presença de qualquer *feature* no vetor
de entrada contribui positivamente para o aumento do valor predito.

Os *features* \"extravio temporário de bagagem\" (binário) e \"intervalo
de extravio de bagagem\" foram combinados (se não houve extravio de
bagagem, o intervalo é 0). Da mesma forma, \"atraso\" e \"intervalo de
atraso\" foram combinados.

Variáveis redundantes ou correlatas foram fundidas ou removidas para
reduzir a dimensionalidade. Os *features* binários \"extravio temporário
de bagagem\" e \"atraso\" foram removidos, uma vez que sua informação já
é contida nas variáveis de intervalo.

Já os *Features* \"cancelamento de voo\" e \"noshow\" foram incorporado
à variável atraso de vôo (faixa '-1'), simplificando a interpretação do
modelo.

Um exemplo do resultado final pode ser observado na tabela
[4.8](#tab:end_data){reference-type="ref" reference="tab:end_data"}:

::: {#tab:end_data}
  sentença                     1
  ---------------------------- -------
  direito de arrependimento    0
  descumprimento de oferta     0
  extravio definitivo          0
  intervalo extravio (faixa)   2
  violação furto avaria        1
  intervalo atraso (faixa)     2
  overbooking                  0
  desamparo                    1
  hipervulnerável              0
  Dano-Moral                   10000

  : Exemplo de entrada com todas as variáveis formatadas
:::

##### *Feature Selection*

A implementação desta etapa foi realizada por meio da classe *Variance
Threshold* [@abiodun2025variance] da biblioteca *Scikit-learn*, com
limiar de variância igual a 0.5.

Foram calculadas as variâncias de todas as 9 variáveis presentes no
conjunto de dados após o pré-processamento, cujos valores de variância
encontram-se detalhados na Tabela
[4.9](#tab:variance){reference-type="ref" reference="tab:variance"}.

::: {#tab:variance}
  Feature                         Variância
  ------------------------------- -----------
  intervalo atraso                6.441
  intervalo extravio temporário   0.974
  desamparo                       0.240
  violação furto avaria           0.042
  hipervulnerável                 0.039
  extravio definitivo             0.036
  overbooking                     0.027
  direito de arrependimento       0.016
  descumprimento de oferta        0.010

  : Valores de Variância encontrados durante a Seleção de Features
:::

Como resultado da aplicação do limiar, 7 variáveis foram eliminadas do
conjunto de treinamento, a saber: desamparo, violação/furto/avaria,
hipervulnerável, extravio definitivo, *overbooking*, direito de
arrependimento e descumprimento de oferta.

A maioria dos atributos apresentaram variância inferior a 5%, indicando
que suas distribuições eram excessivamente concentradas em um único
valor e, portanto, insuficientes para discriminar os casos de forma
estatisticamente relevante. Mesmo a variável desamparo era rara se
comparada ao total, com sua presença reduzindo a performance.

Adicionalmente, adotou-se uma estratégia mais restritiva do que a
simples exclusão de colunas: todas as instâncias para as quais as
features removidas assumiam valor diferente de zero foram também
eliminadas do conjunto de dados. A justificativa para esta decisão
reside no fato de que tais instâncias representavam casos atípicos cuja
caracterização dependia exatamente das variáveis de baixa variância
descartadas --- variáveis que, embora raras, definiam um subconjunto de
casos para os quais o modelo não poderia ser treinado de maneira
confiável.

Após essa filtragem, o conjunto resultante contava com 257 amostras
válidas e o subconjunto removido 726 amostras.

##### Tratamento de *Outliers* e Estratificação

Valores discrepantes (*outliers* [@hawkins1980identification]) foram
identificados pelo método dos quantis [@wilcox2012introduction] e
tratados com remoção seletiva de 107 casos (restando 150).

Os valores-alvo foram divididos em 7 faixas, decididas automaticamente
visando manter o intervalo das classes menor que 1000; para que a baixa
representatividade na distribuição de valores alvo, como visto na Figura
[4.2](#fig:value_distribution){reference-type="ref"
reference="fig:value_distribution"}), não levasse a classes vazias na
divisão dos dados.

Todas as divisões de dados a seguir respeitam as proporções de classes
originais, utilizando uma estratégia de amostragem estratificada para
garantir que a distribuição das classes de valor fosse preservada nas
amostras.

<figure id="fig:value_distribution" data-latex-placement="h">
<img src="./images/dano-moral-distribuicao.png" style="width:100.0%" />
<figcaption>Distribuição de Valores para o Dano moral</figcaption>
</figure>

##### Divisões do Conjunto de Dados

O método usado foi *Nested Cross-Validation* [@huang2025applying], como
indicado na figura [4.3](#fig:data_split){reference-type="ref"
reference="fig:data_split"}: O conjunto de dados já filtrado é dividido
em 5 partes, uma separada para teste e as outras 4 enviadas para a
seleção de modelo. Esse processo é repetido para cada uma das 5 partes
(ou seja, processos de teste serão realizados com todas as 5 partes, com
as 4 restantes sendo enviadas a uma nova seleção de modelo toda vez.

Dentro da seleção de modelo, as 4 partes serão unidas e divididas
novamente em 5; 1 para validação (16% do conjunto original) e 4 (64%)
para treino) [@ng2018machine].

<figure id="fig:data_split" data-latex-placement="h">
<p><img src="./images/Data-Split.png" style="width:100.0%"
alt="image" /> <span id="fig:data_split"
data-label="fig:data_split"></span></p>
<figcaption>Processo de Divisão do Conjunto de Dados</figcaption>
</figure>

### Treinamento e Seleção do Modelo

Nesta etapa, foram treinados e avaliados os seguintes algoritmos de
regressão da biblioteca *scikit-learn*: *Decision Tree Regressor*,
*Random Forest Regressor*, *Gradient Boost Regressor*, *Linear
Regression*, *Multi-Layer Perceptron*, *Support Vector Machine* e *Naive
Bayes*.

A otimização dos hiperparâmetros de cada modelo foi, devido à limitações
em poder computacional, realizada por meio de testagem randômica, usando
*RandomizedSearchCV* da biblioteca *scikit-learn*.

Essa ferramenta divide os dados enviados (que nesse caso são 80% dos
originais) em 5 partes, seleciona combinações aleatórias dos
hiperparâmetros, treina cada modelo com esses parâmetros em 4 das 5
partes (64% dos dados originais) e avalia o desempenho do modelo
resultante na parte que ficou de fora. Esse processo ocorre 5 vezes,
variando qual a parte usada para mensurar, e o modelo selecionado é o
que melhor performa na média dos 5 treinamentos.

### Avaliação de Desempenho {#sub:desempenho}

A validação do modelo não se restringiu à precisão numérica,
incorporando também critérios de transparência algorítmica e performance
computacional

O critério principal para escolha do modelo e dos hiperparâmetros foi o
Erro Quadrático Médio Raiz (RMSE), métrica amplamente utilizada em
problemas de regressão por penalizar de forma mais intensa erros de
grande magnitude [@zhang2023compare].

A escolha dessa métrica está diretamente relacionada ao objetivo da
ferramenta desenvolvida. Diferentemente de aplicações em que o interesse
reside exclusivamente na minimização do erro médio global, o presente
trabalho busca oferecer aos usuários uma estimativa confiável do valor
potencial da indenização como subsídio ao processo de negociação. Nesse
contexto, previsões com desvios extremos podem gerar expectativas
irreais e comprometer a utilidade prática do sistema.

A plataforma pretende apresentar uma faixa estimada de valores que possa
servir como referência para as partes avaliarem possíveis acordos. Em
negociações, essa referência auxilia na compreensão daquilo que seria
uma alternativa plausível caso não haja composição entre os envolvidos,
conceito denominado na literatura de negociação como Melhor Alternativa
Para um Acordo Negociado (MAPAN) [@fisher2018chegar]. Assim, reduzir a
ocorrência de erros muito elevados torna-se mais importante do que obter
pequenas melhorias no erro médio geral, justificando a adoção do RMSE
como principal métrica de seleção dos modelos.

Além dele, foram coletados o Erro Absoluto Percentual Médio (MAPE) para
mensurar a margem de erro média em relação ao valor predito (o que é uma
maneira mais precisa de informar ao usuário final o quão confiáveis são
os resultados).

A seleção do modelo final considerou também fatores secundários, como a
complexidade do algoritmo (com preferência pela simplicidade, que
costuma generalizar melhor) e a interpretabilidade inerente de cada
algoritmo, sendo este último um critério útil para os objetivos do
projeto (transparência). Mesmo com a explicabilidade fornecida pelo
SHAP, a interpretabilidade é extremamente útil para a transparência e
entendimento das decisões, adicionando auditabilidade ao modelo final.

O modelo de Árvore de Decisão Regressora é o que mais adequa-se ao
objetivo do projeto (por encontrar o valor médio dentre os oferecidos à
mesma combinação de variáveis), além de extremamente interpretável e
simples; fazendo com que, salvo performance significativamente inferior,
seja o preferido.

### Implementação da Explicabilidade (XAI)

Para garantir a transparência das predições, foi implementado o
*framework* SHAP (*SHapley Additive exPlanations*
[@lundberg2017unified]), devido aos dados de entrada serem estruturados
e não textuais (contexto no qual outros *frameworks* são preferidos) .

Utilizando o método *Explainer*, o sistema calcula a contribuição
marginal de cada fato jurídico (ex: tempo de atraso, extravio) para o
valor final da indenização, gerando visualizações como o *waterfall
plot*. Isso permite que o usuário compreenda não apenas \"quanto\"
receberá, mas \"por que\" aquele valor foi sugerido.

Essa ferramenta foi decidida em estágios iniciais do projeto, antes de
acrescentar a *Feature Selection* à metodologia. Com 15 variáveis, a
ferramenta era muito mais relevante, fornecendo uma estimativa do efeito
combinado de muitas variáveis; mas que é muito menos útil com apenas as
2 selecionadas.

# Resultados e Discussão

Este capítulo apresenta os resultados obtidos a partir da aplicação da
metodologia descrita anteriormente. A exposição está dividida em duas
seções principais.

A primeira seção aborda o desempenho quantitativo dos modelos de
regressão treinados, detalhando as métricas de avaliação e justificando
a escolha do modelo final.

A segunda seção dedica-se à análise qualitativa da explicabilidade do
modelo selecionado, demonstrando como as técnicas de XAI permitem
interpretar as predições geradas.

## Desempenho dos Modelos de Regressão

Conforme a metodologia, os algoritmos de regressão foram treinados e
avaliados utilizando o conjunto de dados de 1.178 sentenças extraídas
manualmente.

O desempenho de cada modelo foi mensurado pelas métricas de Erro
Quadrático Médio Raiz (RMSE), Erro Absoluto Percentual Médio (MAPE) e
Erro Absoluto Médio (MAE) do modelo escolhido, mas o processo de
treinamento coleta dados para todas as diferentes versões de cada
modelo, razão pela qual a Tabela
[5.1](#tab:metricas){reference-type="ref" reference="tab:metricas"}, com
os resultados consolidados, inclui o RMSE médio obtido no treinamento,
não apenas o RMSE do modelo selecionado.

::: {#tab:metricas}
  Modelo                    RMSE          MAE           MAPE         AVG RMSE
  ------------------------- ------------- ------------- ------------ -------------
  Multi-Layer Perceptron    **1331.58**   **1055.19**   **20.56%**   **1442.52**
  Gradient Boost            *1410.60*     1145.68       *25.36%*     *1443.67*
  Random Forest Regressor   1424.97       1143.14       25.37%       1453.82
  Linear Regression         1425.42       1228.00       27.58%       1535.89
  Decision Tree Regressor   1428.20       *1162.35*     25.63%       1446.27
  Support Vector Machine    1513.85       1271.54       28.54%       1539.43
  Naive Bayes               2193.42       1561.33       37.39%       2146.43

  : Resultados alcançados com os modelos testados\
  Melhor resultado em negrito, segundo melhor em itálico
:::

A análise comparativa dos resultados indica uma vantagem performática
para o modelo de Perceptron Multi-Camadas (MLP) e diferença
negligenciável entre os modelos *Gradient Boost*, *Random Forest*,
*Linear Regression* e *Decision Tree*.

Embora o MLP tenha sobressaído-se, é também o algoritmo mais complexo,
bastante computacionalmente exigente (ele é composto por cerca de 200
modelos de regressão linear) e o menos interpretável (configurando um
modelo *Black-Box*).

Similarmente, *Gradient Boost* e *Random Forest* são meras combinações
de centenas de árvores de decisão, sendo pouco interpretáveis (ainda que
os métodos de explicabilidade sejam aplicáveis), com pequena melhoria em
desempenho e maior aumento no custo computacional.

Já *Linear Regression* é até mais simples que a Árvore de Decisão,
baseando-se na mera multiplicação e soma dos valores de entrada, mas não
extraí a lógica interna de como o modelo avalia o caso (o que fornece
informações de como o Juiz o faz).

O modelo *Support Vector Machine* (SVM), além de desempenho pior,
destaca-se por priorizar a performance nos exemplos mais \"difíceis\" de
prever, o que pouco adequa-se a ideia do projeto (no qual alta
variabilidade é esperada e os exemplos com \"menor margem\" dificilmente
serão representativos).

*Naive Bayes*, com sua abordagem probabilística, obteve a pior
performance e é o menos adequado ao problema pesquisado (no qual
deseja-se uma estimativa do caso médio, não uma probabilidade).

Diante do exposto, o modelo **Decision Tree Regressor** foi selecionado
como o preferido, com no máximo 10% de desvantagem em relação ao melhor
colocado.

A escolha foi pautada por três fatores principais:

1.  **Melhor Desempenho:** Apresentou valores de RMSE relativamente
    próximos aos do melhor colocado e com baixíssima diferença para os
    outros em melhores posições.

2.  **Interpretabilidade Inerente:** Como um modelo de árvore única, sua
    lógica interna pode ser visualizada diretamente, o que se alinha ao
    objetivo central do projeto de garantir a máxima transparência ao
    usuário final.

3.  **Mecanismo Coerente:** Seu funcionamento, obtendo o valor médio de
    múltiplos casos com as mesmas combinações de variáveis, é o mais
    alinhado com o propósito do projeto (justamente encontrar
    estimativas médias baseadas em casos anteriores).

## Análise da Explicabilidade do Modelo (XAI)

Após a avaliação de cada modelo, foi aplicado o *framework* SHAP para
analisar como o modelo utiliza os fatores do caso para realizar suas
predições. Como apenas 2 dos fatores foram usados no modelo final (ainda
que 1 deles represente outros 3), a utilidade dos métodos de
explicabilidade é severamente reduzida, limitando-se à informar qual dos
2 fatores é o mais efetivo.

Esta análise foi conduzida em duas frentes: a importância global dos
atributos e a explicação de um caso específico.

### Importância Global dos Atributos

A análise global permite compreender quais fatores, em média, possuem
maior impacto nas predições do modelo em todo o conjunto de dados. O
gráfico de barras apresentado na Figura
[5.1](#fig:global_feature_importance){reference-type="ref"
reference="fig:global_feature_importance"} ilustra a importância média
de cada variável.

<figure id="fig:global_feature_importance" data-latex-placement="h">
<img src="./images/shap_global.png" style="width:100.0%" />
<figcaption>Importância Global dos Atributos</figcaption>
</figure>

Observa-se que o fator mais influente para a determinação do valor do
dano moral é o **Intervalo de Atraso**, que representa o tempo de atraso
do voo ou o seu cancelamento. Depois, há o **Intervalo de Extravio
Temporário de Bagagem**, que mensura por quanto tempo uma bagagem foi
perdida e depois recuperada.

A alta frequência dessas variáveis na base de dados, conforme a Figura
[4.2](#fig:value_distribution){reference-type="ref"
reference="fig:value_distribution"}, contribui para que o modelo aprenda
com maior robustez sobre seus impactos.

O gráfico de enxame (*bee-swarm plot*) mostrado na Figura
[5.2](#fig:global_bee_swarm){reference-type="ref"
reference="fig:global_bee_swarm"} complementa essa análise, mostrando
não apenas a importância, mas também a direção do impacto de cada fator
e a densidade de ocorrências. Cada ponto é uma sentença. A cor indica o
valor da variável (Vermelho = Alto, Azul = Baixo). O eixo X indica o
impacto no valor final (à direita implica em um aumento da indenização,
e à esquerda em uma redução). Observa-se claramente que altos tempos de
atraso (pontos vermelhos) se acumulam no lado direito, elevando a
predição e valores baixos no lado esquerdo, reduzindo a precisão.

<figure id="fig:global_bee_swarm" data-latex-placement="h">
<img src="./images/shap_beeswarm.png" style="width:100.0%" />
<figcaption>Gráfico de Enxame</figcaption>
</figure>

### Análise de um Caso Específico (Explicação Local)

A principal vantagem do SHAP é sua capacidade de gerar explicações para
predições individuais. A Figura
[5.3](#fig:shap_example_case){reference-type="ref"
reference="fig:shap_example_case"} apresenta um gráfico de cascata
(*waterfall plot*) que detalha como o modelo chegou à predição de R\$
6.153,84 para um caso específico da base de dados.

<figure id="fig:shap_example_case" data-latex-placement="h">
<img src="./images/shap_sentenca_12.png" style="width:100.0%" />
<figcaption>Exemplo Shap (Sentença nº 12)</figcaption>
</figure>

A interpretação do gráfico se dá da seguinte forma:

- O ponto de partida é o valor base (*E\[f(x)\] = 5.543.24*), que
  representa a média de todas as predições do modelo.

- Cada fator do caso em análise adiciona (em vermelho) ou subtrai (em
  azul) um valor a essa base.

- O **Extravio de Bagagem** por parte da companhia aérea, isoladamente
  em relação a base, reduz R\$ 204,06.

- No exemplo, o fato de o **Intervalo de Atraso** ter sido de 15 a 24
  horas contribuiu com um acréscimo de R\$ 814,66 ao valor da
  indenização.

- Os demais fatores, por não estarem presentes neste caso específico,
  tiveram impacto nulo.

- A soma de todas essas contribuições resulta no valor final predito
  pelo modelo (*f(x)* = R\$ 6.153,84).

### Interpretabilidade

O modelo de árvore de decisão possibilita desconstruir sua lógica
interna, permitindo observar o processo de julgamento que os dados
parecem indicar:

::: landscape
:::

Na figura acima é possível verificar o funcionamento de uma árvore de
decisão, dividindo o conjunto de dados sequencialmente pelas
características de suas variáveis até um limite (seja não haverem mais
diferenças de valores de entrada ou seja uma profundidade máxima),
retornando a média dos valores agrupados.

Essa análise local demonstra a capacidade da ferramenta de fornecer uma
justificativa transparente e quantificada para cada estimativa, tornando
o resultado do algoritmo compreensível para um usuário leigo e
adicionando transparência até mesmo para as decisões judiciais.

## Discussão dos Resultados

Os resultados quantitativos demonstram que foi possível desenvolver um
modelo de regressão com uma margem de erro absoluta percentual média de
25.63%. Embora exista uma margem de erro inerente, o valor é considerado
satisfatório para o propósito de uma ferramenta de auxílio à
conciliação, onde se busca uma estimativa razoável, e não um valor
exato.

Mais importante que a precisão numérica, contudo, é a capacidade do
modelo de justificar suas predições de forma alinhada à intuição
jurídica. A análise de explicabilidade revelou que os fatores de maior
impacto no modelo (atraso/cancelamento e falta de assistência) são, de
fato, os elementos centrais na fundamentação das sentenças judiciais
reais para casos de transporte aéreo.

Isso confere validade e confiabilidade ao modelo, não apenas como uma
caixa-preta preditiva, mas como um sistema cujo raciocínio é
transparente e auditável. A combinação do desempenho preditivo com a
interpretabilidade e explicabilidade via SHAP resulta em uma ferramenta
com potencial para auxiliar as partes em uma negociação, fornecendo
estimativas seguras e transparentes de uma eventual indenização por dano
moral.

# Conclusão {#ch:conclusao}

Este trabalho de conclusão de curso propôs-se a enfrentar o desafio de
construir uma ferramenta de Inteligência Artificial Explicável para o
domínio jurídico, com foco na crescente litigiosidade em casos de
Direito do Consumidor.

A pesquisa foi definida pela hipótese de que é possível desenvolver um
modelo preditivo a partir de dados estruturados para estimar o valor
provável de indenização por danos morais com transparência e precisão
suficientes para seu uso em sessões de conciliação.

Cada objetivo estabelecido
([1.1.2](#sub:objetivos_spec){reference-type="ref"
reference="sub:objetivos_spec"}) produziu ao menos uma prova de conceito
capaz de fomentar futuras evoluções. Para alcançar tal propósito, foi
executado um fluxo de trabalho metodológico que partiu da utilização de
uma base de dados estruturada, extraída de 1.178 sentenças judiciais.

Em cumprimento ao **Objetivo Específico (i)**, foi desenvolvido e
treinado um modelo de regressão, o *DecisionTreeRegressor*, que se
mostrou apto a prever os valores de dano moral com uma margem de erro
considerada satisfatória para o contexto de auxílio à conciliação
[5.1](#tab:metricas){reference-type="ref" reference="tab:metricas"}.

A seleção deste modelo foi o resultado da análise comparativa de
diferentes algoritmos, que avaliou não apenas o desempenho preditivo,
mas também a eficiência computacional e a interpretabilidade inerente de
cada abordagem, atendendo ao **Objetivo Específico (ii)**.

A análise da importância das *features*, realizada por meio do
*framework* SHAP, permitiu identificar os fatores de maior impacto nas
decisões do modelo --- como o tempo de atraso do voo e extravio de
bagagem ---, cumprindo o **Objetivo Específico (iii)**. Esta etapa foi
crucial para validar que o \"raciocínio\" do modelo está alinhado à
prática jurídica, reforçando a confiabilidade da ferramenta.

O modelo resultante, por ser funcional, interpretável e explicável, está
tecnicamente pronto para ser integrado a uma plataforma web, como a do
projeto Concil-IA, o que viabiliza o cumprimento do **Objetivo
Específico (iv)** e disponibiliza a funcionalidade ao público. Isso
valida a ferramenta não apenas como um artefato de software, mas como um
instrumento alinhado à lógica jurídica do Juizado Especial Cível.

Conclui-se, portanto, que o trabalho atingiu seu objetivo principal,
entregando um modelo de Inteligência Artificial Explicável funcional e
transparente, e confirmou sua hipótese.

A ferramenta não apenas fornece estimativas de valor, mas o faz de forma
transparente, permitindo que as partes em uma conciliação compreendam os
fatores que influenciam uma possível decisão judicial, o que tem o
potencial de alinhar expectativas e facilitar a celebração de acordos.

## Limitações do Estudo

Apesar dos resultados positivos, o desenvolvimento do projeto encontrou
duas limitações principais.

- A primeira foi a escassez de recursos computacionais, que impediu a
  realização de uma busca exaustiva pela combinação ótima de
  hiperparâmetros do modelo.

- A segunda, e mais impactante, foi a frequência observada na maioria
  das variáveis, presentes em menos de 10% dos casos. Apesar disso,
  observou-se uma grande variedade de valores de dano moral para a mesma
  combinação de variáveis, de forma que incluí-las na previsão produz
  resultados muito inferiores comparados a usar apenas as variáveis de
  alta variância selecionadas.

## Trabalhos Futuros {#sec:trabalhos_futuros}

Considerando o cumprimento dos objetivos, gerais e específicos,
eventuais melhorias concentrar-se-ão no aprimoramento técnico,
estatístico e metodológico do modelo de inteligência artificial, visando
melhorar a performance e prepará-lo para casos menos frequentes e
variáveis mais raras.

- **Tratamento de Contextos Excepcionais:** Criação de *features*
  específicas para sinalizar períodos anômalos (como a pandemia de
  COVID-19) ou perfis de julgamento específicos, visando isolar vieses
  temporais ou de varas judiciais.

- **Correção Monetária:** Implementação de correção monetária dos
  valores de indenização para uma data base (e.g., 2026) utilizando
  índices oficiais como o IPCA, mitigando distorções causadas pela
  inflação e mudanças de jurisprudência.

- **Gestão de *Outliers*:** Estudo aprofundado sobre a remoção ou
  segregação de *outliers*. Planeja-se analisar os casos removidos
  separadamente e, potencialmente, criar modelos específicos para tratar
  esses casos extremos, evitando que distorçam o aprendizado do padrão
  geral.

- **Modelos Particionados:** Investigação de arquiteturas de \"divisão e
  conquista\", onde modelos distintos são treinados para tipos
  específicos de lide (no caso criar um modelo separado para as
  variáveis que não foram selecionadas) e também realizar um segundo
  treinamento combinando as partes em um modelo abrangente.

- **Validação Estatística do SHAP:** Implementação de testes
  estatísticos para verificar se as *features* apontadas como
  importantes pelo SHAP possuem distribuições significativamente
  diferentes entre os casos de acerto e erro do modelo, validando a
  explicabilidade matemática frente à realidade dos dados. Além disso,
  mais pesquisa sobre o funcionamento do SHAP é necessária para
  interpretá-lo para o usuário leigo.

# Instruções para execução do fluxo de trabalho {#ch:build_instructions}

Após validação e aceitação, a ferramenta desenvolvida ao longo do
presente projeto será disponibilizada no website
<https://concilia.ufsc.br/>

O código para a reprodução do fluxo proposto pode ser encontrado no link
$\href{https://github.com/ConcilIA-EGOV/predictor_model_in_law_judgments}{https://github.com/ConcilIA-EGOV/predictor\_model\_in\_law\_judgments}$.

Para a correta execução, é necessário ter a versão 3.10 do *Python*, E o
gerenciador de dependências *pip*. Após instalado, crie um ambiente
virtual e instale as dependências necessárias:

  -  python -m venv caminho/para/novo/ambiente/virtual
  -  source caminho/para/novo/ambiente/virtual/bin/activate
  -  pip install -r requirements.txt

Com o ambiente virtual aberto e devidamente configurado, basta digitar o
comando *make* para ser informado das opções de uso.

Após incluir o arquivo *csv* com os dados que deseja treinar (deve ser
extraído de uma tabela e o rótulo de cada coluna deve coincidir com os
features aceitos em *SUPORTED_COLS* no arquivo *src/util/parameters.py*
(onde estão todos os parâmetros de treinamento)) na pasta *input*, basta
executar *make run* para obter todos os modelos (gerados na pasta
*\_Models* e os detalhes de treino).

As modificações feitas nos dados estarão em *\_logs* e dentro de
*\_Models* cada modelo testado possuirá uma pasta própria *model\_*,
contendo o arquivo do modelo, os dados de seu treinamento, performance e
parâmetros além de imagens contendo os valores *SHAP* de *beeswarm* e
*feature importance*. Além disso, na raiz da pasta *\_Models* estará
selecionado o melhor modelo (*\_Best_Model.pkl*) e uma tabela (arquivo
*csv*) comparando a performance de cada modelo em múltiplas métricas.

# Versões Específicas Usadas {#ch:python_versions}

  Biblioteca          Versão   Usabilidade Principal
  ------------------- -------- ------------------------------------------------------
  Boruta              0.4.3    Seleção de Features
  cloudpickle         3.1.1    Serialização de objetos Python
  contourpy           1.3.2    Geração de contornos para visualização
  cycler              0.12.1   Criação de ciclos para estilos de plotagem
  fonttools           4.57.0   Manipulação de fontes tipográficas
  graphviz            0.20.3   Visualização de grafos e árvores
  joblib              1.5.0    Persistência e paralelização de objetos Python
  kiwisolver          1.4.8    Resolução de restrições para gráficos
  llvmlite            0.44.0   Suporte à compilação JIT (usado pelo numba)
  matplotlib          3.10.1   Visualização de dados
  numba               0.61.2   Compilação JIT para aceleração de código Python
  numpy               2.2.5    Operações numéricas e manipulação de arrays
  packaging           25.0     Utilitários para empacotamento de pacotes Python
  pandas              2.2.3    Manipulação e análise de dados tabulares
  pillow              11.2.1   Processamento de imagens
  pip                 25.1.1   Gerenciador de pacotes Python
  pydot               4.0.1    Criação de Grafos
  pyparsing           3.2.3    Análise sintática de expressões
  python-dateutil     2.9.0    Manipulação avançada de datas
  pytz                2025.2   Suporte a fusos horários
  scikit-learn        1.6.1    Modelagem preditiva e algoritmos de machine learning
  scipy               1.15.2   Computação científica e estatística
  shap                0.47.2   Explicabilidade de modelos de machine learning
  six                 1.17.0   Compatibilidade entre Python 2 e 3
  sklearn-compat      0.1.3    Compatibilidade entre versões do scikit-learn
  slicer              0.0.8    Utilitário para slicing de dados
  threadpoolctl       3.6.0    Controle de pools de threads
  tqdm                4.67.1   Barra de progresso para loops
  typing_extensions   4.13.2   Extensões de tipagem para Python
  tzdata              2025.2   Base de dados de fusos horários

  : Detalhamento das bibliotecas python usadas
