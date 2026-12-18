# Predição de Commits Problemáticos com Decision Tree

Este projeto implementa manualmente uma **Decision Tree** (sem bibliotecas de Machine Learning como `scikit-learn`) para prever se um commit de software introduziu um defeito no código utilizando o dataset **ApacheJIT**.

## Problema a resolver

O trabalho aborda a tarefa de *Just-In-Time Defect Prediction* (previsão de defeitos no momento do commit). A partir de métricas extraídas de commits de projetos Apache (2003 a 2019), o objetivo é classificar cada alteração como **buggy** (`1`, introduz defeito) ou **clean** (`0`, não introduz defeito) utilizando divisões binárias sobre atributos numéricos.

## Estrutura do projeto

Os principais arquivos do repositório são:

- `Decision Tree.ipynb`: notebook com toda a implementação manual da árvore de decisão, carregamento dos dados, avaliação e visualização.
- `Relatorio_Uso_IA.md`: descrição transparente do uso de Inteligência Artificial como apoio no desenvolvimento.
- `apachejit/dataset/`: arquivos CSV oficiais do dataset (`apachejit_train.csv` para treino e `apachejit_test_large.csv` para teste, mantidos separados).
- `README.md`: documentação geral do projeto.

### Organização do código em `Decision Tree.ipynb`

1. **Estrutura da árvore (`No` e `ArvoreDecisao`):** definição dos nós (internos e folhas), construção recursiva com pré-poda (`max_depth`, `min_samples_split`, `min_samples_leaf`), predição e busca gulosa.
2. **Funções auxiliares e impureza:** contagem de classes, classe majoritária, **Impureza de Gini**, **Entropia de Shannon** e cálculo de **ganho de divisão**.
3. **Escolha de limiares (`melhor_limiar` e `encontrar_melhor_divisao`):** ordenação de valores únicos e teste de pontos médios consecutivos para atributos numéricos.
4. **Aplicação e avaliação:** carregamento das 13 features (`la`, `ld`, `nf`, `nd`, `ns`, `ent`, `ndev`, `age`, `nuc`, `aexp`, `arexp`, `asexp` e `fix`), removendo `commit_id`, `year`, `author_date` e `project` para evitar memorização e vazamento de dados; cálculo manual de matriz de confusão, acurácia, precisão, recall e F1-score (`avaliar_classificacao`); e desenho da árvore com `matplotlib` (`plotar_arvore`).

## Resultados obtidos

Para viabilizar o treinamento com a versão didática da busca de limiares ($O(n^2)$), o modelo foi treinado em uma amostra aleatória de **2.000 commits** de `apachejit_train.csv` (`random_state=42`) com `max_depth=5`, `min_samples_split=100` e `min_samples_leaf=50`, e avaliado em todos os **30.111 commits** de `apachejit_test_large.csv`:

- **Verdadeiros Positivos (VP):** `5.163`
- **Falsos Positivos (FP):** `11.066`
- **Verdadeiros Negativos (VN):** `13.227`
- **Falsos Negativos (FN):** `655`
- **Acurácia:** `61,07%`
- **Precisão:** `31,81%`
- **Recall:** `88,74%`
- **F1-Score:** `46,84%`

### Interpretação dos resultados

1. **Recall elevado (88,74%):** a árvore identificou quase 9 em cada 10 commits problemáticos reais no conjunto de teste.
2. **Precisão moderada (31,81%):** o conjunto de treino é balanceado (50% buggy), enquanto o conjunto de teste real é desbalanceado (19,32% buggy), o que faz o modelo sinalizar mais falsos positivos. Ainda assim, a precisão obtida é superior à taxa base do conjunto de teste.
3. **Comparação Gini vs. Entropia:** ambos os critérios alcançaram exatamente as mesmas métricas finais nessa configuração. Embora tenham escolhido cortes diferentes em sub-ramos internos, as folhas desses sub-ramos mantiveram a mesma classe majoritária (`0`), resultando nas mesmas predições finais.

## Por que o treino foi reduzido e como rodar o dataset inteiro

1. **Motivo da redução do treino:** na implementação didática da função `melhor_limiar`, para cada valor candidato de corte o código percorre novamente os exemplos do nó para dividir entre esquerda e direita (custo $O(n^2)$). Como o arquivo `apachejit_train.csv` tem **44.834 commits** e colunas contínuas com milhares de valores distintos (somando mais de 85 mil limiares só na raiz), o treinamento completo levaria cerca de 1 hora. Por isso, optou-se por treinar em uma amostra aleatória de **2.000 commits**, mantendo a avaliação sobre todos os **30.111 commits** de teste.
2. **Como rodar o dataset inteiro:** a saída é otimizar `melhor_limiar` para complexidade $O(n \log n)$ ordenando cada coluna uma única vez e atualizando as contagens das classes da esquerda e da direita de forma incremental a cada passo (movendo um exemplo por vez). Isso produz exatamente o mesmo resultado matemático, mas reduz o tempo de treinamento nos 44.834 commits para poucos segundos.

## Como executar

1. Instale as dependências básicas (`numpy`, `pandas` e `matplotlib`).
2. Abra o arquivo `Decision Tree.ipynb`.
3. Execute as células em ordem sequencial.
