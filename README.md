# INTELIGÊNCIA ARTIFICIAL PARA PREVISÃO DE PREÇOS DE VEÍCULOS AINDA NÃO LANÇADOS


![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge\&logo=python\&logoColor=ffdd54) 
![NumPy](https://img.shields.io/badge/NumPy-013243.svg?style=for-the-badge\&logo=numpy\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458.svg?style=for-the-badge\&logo=pandas\&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C.svg?style=for-the-badge&logo=apache-spark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621.svg?style=for-the-badge&logo=databricks&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Spark ML](https://img.shields.io/badge/Spark%20ML-Machine%20Learning-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge\&logo=plotly\&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge\&logo=kaggle\&logoColor=white)

---

## Sobre o Projeto

Este projeto utiliza técnicas de Machine Learning para estimar o preço de veículos ainda não lançados no mercado.

O modelo foi treinado com uma base contendo mais de 1 milhão de registros de veículos, permitindo identificar padrões entre características técnicas e o preço final praticado no mercado.

O projeto possui duas implementações do modelo:

* **Python + Scikit-Learn:** versão original desenvolvida para execução local, utilizando Pandas para tratamento dos dados e Scikit-Learn para treinamento do modelo.
* **Databricks + PySpark:** versão desenvolvida utilizando Apache Spark para processamento dos dados, arquitetura de dados em camadas Bronze, Silver e Gold e Spark ML para treinamento do modelo.

As duas implementações utilizam o algoritmo **Random Forest Regressor**, permitindo comparar a construção do mesmo projeto em um ambiente local e em uma plataforma de processamento distribuído.

> Para executar a versão utilizando Databricks e PySpark, consulte a seção [Executando o Projeto no Databricks](#executando-o-projeto-no-databricks).


A proposta é fornecer uma estimativa de valor para futuros lançamentos com base em informações como:

* Marca
* Modelo
* Potência do motor
* Tipo de combustível
* Tipo de transmissão
* Tipo de tração
* Tipo de carroceria
* Versão do veículo (Trim)
* Popularidade da marca

---

## O que a Inteligência Artificial Faz?

A aplicação recebe as características de um veículo e utiliza um modelo de Machine Learning para estimar seu preço.

O sistema gera uma previsão de preço baseada em padrões aprendidos durante o treinamento.

---

## Tecnologias Utilizadas

O projeto foi desenvolvido utilizando:

* Python
* Pandas
* NumPy
* Scikit-Learn
* Plotly
* Joblib

---

## Dataset

O conjunto de dados utilizado foi obtido através da plataforma Kaggle, postado pelo usuario Atul Kumar Choudhary.

Após a coleta, foi realizado um processo de tratamento para selecionar apenas veículos mais próximos de um cenário de lançamento.

Filtros aplicados:

* Veículos sem histórico de acidentes
* Veículos vendidos por concessionárias
* Veículos com até 1 ano de uso
* Veículos com até 1 proprietário
* Veículos com baixa quilometragem

Após o tratamento dos dados, o conjunto foi reduzido para aproximadamente 20 mil registros altamente relevantes para o objetivo do projeto.

O Dataset está disponivel em 

```text
https://doi.org/10.34740/kaggle/ds/8128198
```

---

## Modelo Utilizado

Foi utilizado o algoritmo Random Forest Regressor.

### Por que Random Forest?

O Random Forest consegue identificar esses padrões não lineares, resultando em previsões mais precisas.

Fatores como:

* Marca
* Modelo
* Tipo de carroceria
* Potência do motor
* Tipo de combustível

influenciam o preço de forma mais complexa.

---

## Estrutura do Projeto

```text
ia_price_prediction/
│
├── vehicle_price_prediction.csv
│
├── modelo_veiculos.pkl
│
├── ia.ipynb
│
├── README.md
│
├── LICENSE
│
└── requirements.txt
```

---

## Objetivo

Desenvolver um modelo de Inteligência Artificial capaz de prever o preço de veículos com base em suas características técnicas e comerciais.

O projeto utiliza técnicas de Machine Learning para identificar padrões em um conjunto de dados contendo informações de mais de 1 milhão de veículos.

---

## Instrução de Instalação

### Pré-requisitos

* Python 3.10 ou superior
* Pip

---

### Clonar o Repositório

```bash
git clone https://github.com/fernandodinizs/ia-vehicle-price-prediction.git
```

```bash
cd ia-vehicle-price-prediction
```

---

## Dependências

### Instalar Dependências

```bash
pip install -r requirements.txt
```

```txt
pandas
numpy
scikit-learn
plotly
joblib
```

---

## Instrução de Uso

1. Baixe o dataset e coloque na pasta do projeto.
2. Execute o notebook de treinamento.
3. Gere o arquivo do modelo (`modelo_veiculos.pkl`).
4. Informe os dados de um novo veículo.
5. Execute a previsão de preço.

Exemplo:

```python
novo_veiculo = {
    'make': 'Toyota',
    'model': 'Highlander EV',
    'year': 2027,
    'engine_hp': 338,
    'transmission': 'Automatic',
    'fuel_type': 'Electric',
    'drivetrain': 'AWD',
    'body_type': 'SUV',
    'trim': 'Limited'
}
```

Resultado:

```text
Preço previsto: USD XX,XXX.XX
```

---

## Resultados

O modelo foi avaliado utilizando:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score

Além disso, foram gerados gráficos para:

* Comparação entre valores reais e previstos
* Importância das variáveis utilizadas pelo modelo

---

## Contribuição

Contribuições são bem-vindas.

Caso encontre problemas ou tenha sugestões de melhoria, fique à vontade para abrir uma Issue ou Pull Request.


---

# Executando o Projeto no Databricks

Além da implementação original utilizando Pandas e Scikit-Learn, o projeto possui uma versão desenvolvida no **Databricks**, utilizando **PySpark, Apache Spark, Delta Lake e Spark ML**.

Nesta implementação, o processamento dos dados é realizado utilizando Spark e os dados são organizados seguindo a arquitetura de camadas:

```text
Bronze → Silver → Gold
```

O treinamento do modelo é realizado utilizando:

```python
pyspark.ml.regression.RandomForestRegressor
```

## Pré-requisitos

Para executar esta versão é necessário:

* Uma conta no Databricks;
* Um Compute compatível com PySpark;
* Git configurado no Databricks;
* Dataset `vehicle_price_prediction.csv`.

---

## 1. Importar o Repositório para o Databricks

No Databricks, acesse:

```text
Workspace
```

Crie uma **Git Folder** e utilize o repositório:

```text
https://github.com/fernandodinizs/ia-vehicle-price-prediction
```

Após conectar o GitHub, o projeto ficará disponível diretamente dentro do Workspace.

Abra o notebook referente à implementação Databricks.

---

## 2. Baixar o Dataset

O dataset não está incluído diretamente no repositório e deve ser baixado separadamente.

Ele está disponível no Kaggle:

```text
https://doi.org/10.34740/kaggle/ds/8128198
```

Após realizar o download, localize o arquivo:

```text
vehicle_price_prediction.csv
```

> Não execute o notebook antes de adicionar o dataset ao Databricks, pois o código utiliza um caminho do Databricks Volume para realizar a leitura do arquivo.

---

## 3. Criar o Volume

O volume é criado automaticamente na linha 3:

```python
spark.sql("""
    CREATE VOLUME IF NOT EXISTS workspace.default.vehicle_project
""")
```

Caso não seja criado. No Databricks, acesse:

```text
Catalog
└── workspace
    └── default
        └── Volumes
```

Dentro de `Volumes`, crie um Volume chamado:

```text
vehicle_project
```

O caminho do Volume será:

```text
/Volumes/workspace/default/vehicle_project/
```

---

## 4. Fazer Upload do Dataset

Faça o upload do arquivo:

```text
vehicle_price_prediction.csv
```

para o Volume:

```text
workspace
└── default
    └── Volumes
        └── vehicle_project
            └── vehicle_price_prediction.csv
```

O caminho completo esperado pelo notebook será:

```text
/Volumes/workspace/default/vehicle_project/vehicle_price_prediction.csv
```

O notebook realiza a leitura utilizando:

```python
df = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv(
        "/Volumes/workspace/default/vehicle_project/vehicle_price_prediction.csv"
    )
)
```

---

## 5. Estrutura dos Dados

Durante a execução do notebook, os dados são organizados em diferentes camadas.

A estrutura utilizada é:

```text
/Volumes/workspace/default/vehicle_project/

├── vehicle_price_prediction.csv
│
├── bronze/
│   └── vehicles
│
├── silver/
│   └── vehicles_clean
│
├── gold/
│   └── vehicle_features
│
└── models/
    └── modelo_veiculos
```

### Bronze

A camada Bronze armazena os dados brutos importados do dataset.

```text
/Volumes/workspace/default/vehicle_project/bronze/vehicles
```

### Silver

A camada Silver contém os dados após os processos de limpeza e tratamento.

```text
/Volumes/workspace/default/vehicle_project/silver/vehicles_clean
```

### Gold

A camada Gold contém os dados preparados para utilização pelo modelo de Machine Learning.

```text
/Volumes/workspace/default/vehicle_project/gold/vehicle_features
```

---

## 6. Treinamento do Modelo

Na versão Databricks, o modelo é treinado utilizando o Random Forest disponível no Spark ML:

```python
from pyspark.ml.regression import RandomForestRegressor
```

O conjunto de dados é dividido em:

```text
80% → Treinamento
20% → Teste
```

O modelo utiliza as características dos veículos para aprender padrões relacionados ao preço.

Após o treinamento, são calculadas as métricas:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score

---

## 7. Modelo Treinado

Após o treinamento, o modelo é armazenado dentro do Volume:

```text
/Volumes/workspace/default/vehicle_project/models/modelo_veiculos
```

O modelo é salvo utilizando:

```python
modelo_treinado.write() \
    .overwrite() \
    .save(
        "/Volumes/workspace/default/vehicle_project/models/modelo_veiculos"
    )
```

Para carregar novamente o modelo:

```python
from pyspark.ml.regression import RandomForestRegressionModel

modelo_treinado = RandomForestRegressionModel.load(
    "/Volumes/workspace/default/vehicle_project/models/modelo_veiculos"
)
```

---

## 8. Gráficos

A implementação Databricks também permite analisar os resultados do modelo por meio de gráficos.

São utilizados gráficos para:

* Comparação entre o valor real e o valor previsto;
* Importância das características utilizadas pelo modelo.

O projeto utiliza Plotly Express:

```python
import plotly.express as px
```

---

## 9. Executar o Notebook

Após configurar o Volume e realizar o upload do dataset:

1. Abra o notebook da versão Databricks.
2. Conecte o notebook a um Compute.
3. Confirme que o dataset está disponível em:

```text
/Volumes/workspace/default/vehicle_project/vehicle_price_prediction.csv
```

4. Execute as células do notebook em ordem.
5. Aguarde o processamento das camadas Bronze, Silver e Gold.
6. Execute o treinamento do Random Forest.
7. Analise as métricas e os gráficos.
8. Execute a previsão de preço para um novo veículo.

O fluxo completo da implementação é:

```text
Dataset
   ↓
Bronze
   ↓
Limpeza e Tratamento
   ↓
Silver
   ↓
Seleção e Preparação das Features
   ↓
Gold
   ↓
Encoding das Variáveis Categóricas
   ↓
Treino / Teste
   ↓
Random Forest Regressor
   ↓
MAE / RMSE / R²
   ↓
Previsão de Preço
```

> **Importante:** o caminho `/Volumes/workspace/default/vehicle_project/` é utilizado pelo notebook. Caso seja utilizado outro Catalog, Schema ou nome de Volume, os caminhos presentes no notebook também deverão ser alterados.

---

## Licença

MIT. Veja [LICENSE](LICENSE) para mais detalhes.
