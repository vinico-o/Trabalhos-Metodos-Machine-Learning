# Predição de Custos Médicos com KNN Regressor (Do Zero)

Este projeto implementa o algoritmo **K-Nearest Neighbors (KNN) Regressor** do zero em Python, utilizando apenas bibliotecas básicas de manipulação de dados e cálculo numérico (NumPy e Pandas). O objetivo é prever o custo médico individual de pacientes com base em suas características demográficas e de saúde, além de analisar como diferentes hiperparâmetros afetam o desempenho do modelo.

---

## Sobre a Base de Dados

Utilizamos a base pública **Medical Cost Personal** (archive.zip), que reúne informações de beneficiários de planos de saúde:

* **Atributos de entrada (X):** idade (age), sexo (sex), índice de massa corporal (bmi), número de filhos (children), hábito de fumar (smoker) e região (region).
* **Variável alvo (y):** custo médico individual cobrado pelo plano (charges).

---

## Etapas do Projeto

1. **Preparação dos Dados:** Verificação de valores ausentes e conversão de variáveis de texto para formato numérico utilizando One-Hot Encoding (pd.get_dummies com drop_first=True).
2. **Divisão Treino e Teste:** Separação manual dos dados na proporção **70/30** com embaralhamento reprodutível (seed=42).
3. **Normalização:** Aplicação da padronização por *z-score* calculada apenas sobre os dados de treino, evitando o vazamento de dados (*data leakage*) para o conjunto de teste.
4. **Implementação do KNN Regressor:** Construção das funções de cálculo de distância (**Euclidiana** e **Manhattan**) e predição (**Média Simples** e **Média Ponderada pela Distância**).
5. **Busca de Hiperparâmetros e Avaliação:** Testes combinando diferentes valores de $K$, métricas de distância e tipos de peso, avaliados pelas métricas **MAE**, **MSE**, **RMSE** e **$R^2$**.
6. **Análise Gráfica:** Geração da curva de erro (RMSE vs. $K$) e do gráfico de comparação entre valores reais e valores previstos.

---

## Principais Resultados

Nos experimentos realizados, a melhor configuração encontrada foi:

* **Número de vizinhos (K):** 9
* **Métrica de distância:** Euclidiana
* **Tipo de peso:** Ponderado pela distância (distancia)

Com essa configuração, o modelo alcançou os seguintes resultados nos dados de teste:

* **RMSE:** 5611,87
* **MAE:** 3573,77
* **$R^2$:** 0,7897 (explicando quase 79% da variação dos custos médicos)

---

## Tecnologias Utilizadas

* **Python 3**
* **NumPy** (operações vetoriais, cálculo de distâncias e métricas)
* **Pandas** (leitura da base e preparação das colunas)
* **Matplotlib** (visualização dos gráficos de erro e dispersão)

---

## Como Executar

1. Clone este repositório para a sua máquina.
2. Certifique-se de ter o Python e as bibliotecas NumPy, Pandas e Matplotlib instalados.
3. Deixe o arquivo da base de dados (archive.zip) na mesma pasta do notebook.
4. Abra o arquivo .ipynb no Jupyter Notebook, VS Code ou Google Colab e execute todas as células em ordem.
