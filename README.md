# INTELIGÊNCIA ARTIFICIAL PARA PREVISÃO DE PREÇOS DE VEÍCULOS AINDA NÃO LANÇADOS


![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge\&logo=python\&logoColor=ffdd54) 
![NumPy](https://img.shields.io/badge/NumPy-013243.svg?style=for-the-badge\&logo=numpy\&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge\&logo=plotly\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458.svg?style=for-the-badge\&logo=pandas\&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge\&logo=kaggle\&logoColor=white)

---

## Sobre o Projeto

Este projeto utiliza técnicas de Machine Learning para estimar o preço de veículos ainda não lançados no mercado.

O modelo foi treinado com uma base contendo mais de 1 milhão de registros de veículos, permitindo identificar padrões entre características técnicas e o preço final praticado no mercado.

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

## Licença

MIT. Veja [LICENSE](LICENSE) para mais detalhes.
