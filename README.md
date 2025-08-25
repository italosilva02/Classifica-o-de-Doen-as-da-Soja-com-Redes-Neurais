# Análise e Classificação de Doenças em Plantas de Soja com Deep Learning

Este projeto utiliza **redes neurais profundas (Deep Learning)** para criar um modelo preditivo capaz de identificar doenças em plantas de soja a partir de dados ambientais e características da planta.

---

## 🚀 Tecnologias Utilizadas

O projeto foi desenvolvido em **Python 3.x** e faz uso das seguintes bibliotecas:

* **Manipulação e limpeza de dados**: `pandas` e `numpy`.
* **Visualização de dados**: `seaborn` e `matplotlib`.
* **Pré-processamento e métricas**: `scikit-learn`.
* **Construção do modelo**: `tensorflow` e `keras`.

---

## 📊 Etapas do Projeto

### 1. Preparação e Exploração dos Dados

* O dataset `soybean.csv` foi carregado e inspecionado para identificar o tipo de variáveis e a presença de dados faltantes.
* Valores ausentes (representados por `?`) foram substituídos por `NaN` e tratados com a **moda** de cada coluna.
* A variável-alvo, **`class`**, representa os diferentes tipos de doenças da soja. Outras variáveis-chave incluem: `date`, `plant-stand`, `precip`, `temp`, `hail`, `crop-hist`, `leafspots-halo`, `stem-cankers`, `fruit-pods` e `roots`.

### 2. Análise Exploratória (EDA)

A análise exploratória buscou entender a distribuição das variáveis e suas relações com a variável-alvo. Foram gerados gráficos para:
* Visualizar a distribuição das classes de doenças (`class`).
* Analisar a distribuição de variáveis-chave como `date`, `hail` e `temp`.
* Identificar a relação entre variáveis ambientais (`precip`, `temp`) e as doenças.

### 3. Pré-processamento dos Dados

Os dados foram transformados para o formato ideal de treinamento do modelo:
* **Codificação**:
    * Variáveis categóricas foram transformadas usando `OneHotEncoder`.
    * A variável-alvo foi codificada com `LabelEncoder`.
* **Padronização**: A escala dos dados foi padronizada com `StandardScaler` para otimizar o treinamento da rede neural.

### 4. Construção e Treinamento do Modelo

Uma rede neural com três camadas foi construída usando **Keras**:
* **Camada de entrada**: 128 neurônios, ativação `relu`.
* **Camada oculta**: 64 neurônios, ativação `relu`.
* **Camada de saída**: Número de neurônios igual ao número de classes, ativação `softmax`.
* **Otimizador**: `Adam`.
* **Função de perda**: `Sparse Categorical Crossentropy`.
* **Métrica**: `Acurácia`.

O modelo foi treinado por **1500 épocas** com um `batch size` de **32**, e **10%** dos dados de treino foram reservados para validação.

### 5. Avaliação do Desempenho

O desempenho do modelo foi avaliado com base em:
* **Acurácia** no conjunto de testes.
* **Matriz de confusão** para identificar erros de classificação entre as doenças.
* **Gráficos** mostrando a evolução da acurácia e da perda (loss) ao longo das épocas de treinamento e validação, indicando a estabilidade do aprendizado.

---

## 📈 Resultados e Conclusões

O modelo desenvolvido foi capaz de classificar diversas doenças da soja com **boa acurácia**. No entanto, a matriz de confusão revelou que o modelo ainda apresenta dificuldades para diferenciar algumas classes de doenças que são semelhantes entre si.

### Perguntas e Respostas Chave do Projeto:

* **Como é a distribuição das classes de doenças?**
    * A distribuição foi visualizada com gráficos de contagem, revelando classes com maior ou menor representatividade no dataset.
* **Existem variáveis com valores ausentes?**
    * Sim, valores faltantes foram tratados, garantindo a integridade dos dados.
* **Qual foi o desempenho do modelo?**
    * O modelo obteve uma boa acurácia, mas a análise da matriz de confusão aponta para a necessidade de melhorias.

---

## 🔮 Possíveis Melhorias Futuras

Para aprimorar o desempenho do modelo, as seguintes abordagens podem ser exploradas:
* **Arquitetura do modelo**: Testar redes neurais mais profundas ou otimizar os hiperparâmetros (número de épocas, `batch size`, etc.).
* **Regularização**: Adicionar camadas de `Dropout` ou `L2 Regularization` para evitar o overfitting.
* **Balanceamento de classes**: Implementar técnicas como *data augmentation* para classes minoritárias.
* **Outros modelos**: Testar algoritmos de aprendizado de máquina alternativos, como `Random Forest`, `XGBoost` ou `LightGBM`.
* **Implantação**: Criar uma API de predição (com `FastAPI` ou `Flask`) para disponibilizar o modelo.
