# MLP — League of Legends

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)

Trabalho desenvolvido para a disciplina de Inteligência Artificial
do curso de Bacharelado em Ciência da Computação da FCT/UNESP.

## Objetivo

Implementar uma rede neural artificial do tipo Multilayer Perceptron
(MLP) e utilizá-la na classificação do resultado de partidas de
League of Legends em diferentes estágios de sua duração.

A rede neural foi implementada manualmente utilizando NumPy,
sem o uso de bibliotecas específicas de Machine Learning ou
Deep Learning, como Scikit-learn, TensorFlow e PyTorch.

## Implementação

A implementação da MLP contempla:

- Inicialização de pesos e bias;
- Funções de ativação ReLU e sigmoide;
- Forward propagation;
- Entropia cruzada binária (Binary Cross-Entropy);
- Backpropagation;
- Gradiente descendente;
- Treinamento por mini-batches;
- Arquitetura configurável;
- Previsão de probabilidades e classes.

## Base de dados

Foi utilizada uma base pública de partidas de League of Legends,
disponibilizada no Zenodo.

**Fonte:** https://zenodo.org/records/8303397

A base contém registros das partidas em cinco estágios relativos
à sua duração:

- 20%;
- 40%;
- 60%;
- 80%;
- 100%.

Cada arquivo contém originalmente 64.556 partidas.
Após a seleção das partidas do servidor brasileiro (BR1)
com duração mínima de 15 minutos, foram mantidas 60.828 partidas.

Entre os atributos utilizados estão informações sobre ouro,
abates, objetivos, torres, dragões e nível dos jogadores.

A variável-alvo representa o resultado da partida:

- 0: vitória da equipe vermelha;
- 1: vitória da equipe azul.

## Metodologia

### Pré-processamento

- Filtragem das partidas;
- Verificação da correspondência dos identificadores;
- Remoção de atributos desnecessários para a classificação;
- Remoção de atributos constantes;
- Padronização pelo método Z-score;
- Divisão dos dados utilizando seed 42.

Os parâmetros de padronização foram calculados exclusivamente
sobre o conjunto de treinamento.

As mesmas partidas foram mantidas nas respectivas partições
em todos os estágios analisados.

### Divisão dos dados

| Conjunto | Proporção | Quantidade de partidas |
|---|---:|---:|
| Treinamento | 70% | 42.579 |
| Validação | 20% | 12.166 |
| Teste | 10% | 6.083 |
| Total | 100% | 60.828 |

### Arquiteturas avaliadas

| Configuração | Camadas ocultas | Épocas |
|---|---|---:|
| Referência | 32 e 16 neurônios | 100 |
| Menos épocas | 32 e 16 neurônios | 50 |
| Rede menor | 16 e 8 neurônios | 100 |

Parâmetros mantidos durante os experimentos:

- Taxa de aprendizagem: 0,01;
- Tamanho do mini-batch: 32;
- Seed: 42;
- Ativação das camadas ocultas: ReLU;
- Ativação da camada de saída: sigmoide;
- Função de perda: entropia cruzada binária.

A seleção dos modelos foi realizada utilizando a menor perda
no conjunto de validação ao final do treinamento.
O conjunto de teste foi reservado para a avaliação final.

## Resultados

Resultados obtidos no conjunto de teste:

| Estágio | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| 20% | 62,06% | 62,85% | 61,76% | 62,30% |
| 40% | 69,88% | 71,38% | 67,91% | 69,60% |
| 60% | 78,00% | 77,78% | 79,34% | 78,55% |
| 80% | 85,58% | 86,50% | 84,84% | 85,66% |
| 100% | 98,22% | 98,28% | 98,22% | 98,25% |

A referência baseada exclusivamente na classe majoritária
apresentou acurácia de 50,76%.

Os resultados indicam um aumento do desempenho da classificação
conforme mais informações sobre a partida se tornam disponíveis.

### Limitações

Os estágios são definidos em relação à duração total das partidas,
o que caracteriza uma avaliação retrospectiva.

Portanto, os resultados não representam diretamente a capacidade
de realizar previsões em tempo real. O estágio de 100% corresponde
ao encerramento da partida e deve ser interpretado separadamente.

## Organização do repositório

| Arquivo | Descrição |
|---|---|
| `Redes_Neurais_IA_LOL.ipynb` | Implementação final, treinamento, avaliação e análise dos resultados |
| `MLP_Desenvolvimento_e_Testes.ipynb` | Material complementar com testes realizados durante o desenvolvimento da MLP |
| `full_data_20.csv` | Dados referentes ao estágio de 20% |
| `full_data_40.csv` | Dados referentes ao estágio de 40% |
| `full_data_60.csv` | Dados referentes ao estágio de 60% |
| `full_data_80.csv` | Dados referentes ao estágio de 80% |
| `full_data_100.csv` | Dados referentes ao estágio de 100% |

## Desenvolvimento e testes preliminares

Antes da aplicação na base de League of Legends, foram realizados
testes individuais dos principais componentes da rede neural.

Também foi utilizado o problema XOR para verificar a capacidade
de aprendizagem de relações não lineares.

| Neurônios na camada oculta | Acurácia no XOR |
|---|---:|
| 2 | 75% |
| 4 | 100% |
| 8 | 100% |

Esses resultados correspondem às quatro entradas utilizadas
no próprio treinamento, constituindo um teste funcional da rede,
e não uma avaliação de generalização.

Os experimentos estão disponíveis no notebook complementar.

## Como executar

### Google Colab

1. Baixe ou clone este repositório.
2. Abra o arquivo `Redes_Neurais_IA_LOL.ipynb` no Google Colab.
3. Faça o upload dos cinco arquivos CSV para o ambiente de execução.
4. Execute todas as células na ordem apresentada.

O notebook complementar pode ser executado independentemente
dos arquivos CSV.

### Bibliotecas utilizadas

- NumPy;
- Pandas;
- Matplotlib.

## Uso de inteligência artificial

O ChatGPT foi utilizado como ferramenta de apoio ao aprendizado,
à elaboração de testes, à revisão do código e à avaliação
experimental, conforme indicado nos notebooks.

## Autores

- Ígor Romero Nogueira
- Mariana Feitosa Perez

## Informações acadêmicas

- Universidade Estadual Paulista — UNESP
- Faculdade de Ciências e Tecnologia — FCT
- Bacharelado em Ciência da Computação
- Disciplina: Inteligência Artificial
- Professor: Danillo Roberto Pereira
- Ano: 2026
