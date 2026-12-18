# KNN Classificador — Wine Quality

Implementação do algoritmo **K-Nearest Neighbors (KNN)** para classificar vinhos de acordo com sua qualidade, utilizando Python e sem bibliotecas prontas de Machine Learning.

## Base de dados

O conjunto de dados utilizado é o **Wine Quality 6k4**, disponível no Hugging Face:

- [mnemoraorg/wine-quality-6k4](https://huggingface.co/datasets/mnemoraorg/wine-quality-6k4)

O notebook utiliza dois arquivos CSV, que devem estar na mesma pasta do arquivo `.ipynb`:

- `processed_winequality_red.csv`
- `processed_winequality_white.csv`

Os dados dos vinhos tintos e brancos são unidos em uma única base. Também é criada a coluna `is_red`, que identifica o tipo de vinho.

## O que foi feito

1. **Preparação dos dados:** união das bases de vinhos tintos e brancos, análise inicial, remoção de registros duplicados e criação da variável alvo.
2. **Classificação da qualidade:** a coluna `quality` foi transformada em duas classes: `good (1)`, para qualidade maior ou igual a 6, e `bad (0)`, para qualidade menor que 6.
3. **Separação dos atributos:** a coluna `quality` não é utilizada como entrada do modelo, evitando que a resposta seja fornecida diretamente ao classificador. A coluna `target` é utilizada como variável que o modelo deve prever.
4. **Treino e teste:** divisão estratificada dos dados em 80% para treino e 20% para teste, com semente aleatória igual a 42.
5. **Normalização:** implementação do Z-Score, calculando média e desvio padrão somente com os dados de treino.
6. **Implementação do KNN:** cálculo manual das distâncias, seleção dos vizinhos mais próximos e votação para definir a classe prevista.
7. **Validação cruzada:** comparação dos valores de K `[1, 3, 5, 7, 9, 11, 15]` utilizando 5 divisões estratificadas. O critério de escolha foi o maior F1-macro médio.
8. **Avaliação:** cálculo das métricas no conjunto de teste e geração da matriz de confusão e da curva ROC.

## Implementação

O algoritmo foi implementado no notebook, utilizando:

- **NumPy:** operações numéricas, distâncias e cálculos das métricas.
- **Pandas:** leitura, organização e análise dos dados.
- **Matplotlib:** criação dos gráficos.

Não foram utilizadas bibliotecas prontas de Machine Learning, como Scikit-learn, para implementar ou avaliar o classificador.

## Resultados

O valor escolhido na validação cruzada foi **K = 7**, por apresentar o maior F1-macro médio entre os valores testados (aproximadamente 0,7158).

No conjunto de teste, o modelo apresentou:

| Métrica | Resultado |
|---|---:|
| Acurácia | 0,7331 |
| Precisão macro | 0,7146 |
| Revocação macro | 0,7094 |
| F1-macro | 0,7117 |
| ROC-AUC | 0,7822 |

A matriz de confusão, com linhas representando a classe real e colunas a classe prevista, foi:

| Classe real \ Classe prevista | Ruim (0) | Bom (1) |
|---|---:|---:|
| Ruim (0) | 245 | 153 |
| Bom (1) | 131 | 535 |

Os resultados mostram que o modelo classificou corretamente 780 dos 1.064 exemplos de teste. Teve melhor recall para a classe `good` do que para a classe `bad`, ou seja, identificou com mais facilidade os vinhos bons do que os ruins.

## Uso de IA
Assistência de IA foi utilizada somente para revisão e refatoração, gráficos e para a criação deste documento. Todas linhas de códigos foram revisadas manualmente, e documentadas por mim mesmo.