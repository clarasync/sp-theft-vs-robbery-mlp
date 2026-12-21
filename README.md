# Roubo ou Furto? Classificação de Ocorrências de Celulares em São Paulo com MLP

🇧🇷 [Português](#-português) · 🇺🇸 [English](#-english)

> **The repository's source code and project files are currently being translated into English. Coming soon!**

---

## 🇧🇷 Português

Projeto independente de Machine Learning que utiliza uma rede neural **MLP (Multi-Layer Perceptron)**, desenvolvida com TensorFlow/Keras, para classificar ocorrências de celulares subtraídos na cidade de São Paulo como **roubo ou furto**.

O projeto também conta com uma aplicação web desenvolvida em Flask, que permite inserir novos exemplos e visualizar as classificações geradas pelo modelo.

> **Importante:** O modelo classifica o tipo de uma ocorrência já registrada ou hipotética. Ele não prevê crimes nem estima o risco de um crime acontecer em determinado local ou horário.

**Aplicação web:** https://mlp-roubo-furto.onrender.com

### Resultados

O modelo foi avaliado em um conjunto de teste com 3.000 registros. A arquitetura M3 foi selecionada com base nos resultados de validação.

| Modelo | Acurácia | Precision | Recall | F1 (roubo) |
|---|---:|---:|---:|---:|
| **MLP M3 (128-64-32 + Dropout)** | 83,3% | 0,754 | 0,819 | 0,785 |
| Regressão logística (referência) | 83,4% | 0,761 | 0,808 | 0,784 |
| Sempre "furto" (baseline) | 62,8% | – | 0 | 0 |

Foram testadas quatro arquiteturas de redes neurais (M1, M2, M3 e M4), com diferentes configurações de camadas e técnicas de regularização. Os resultados foram próximos entre si e também em relação ao modelo de regressão logística.

Os detalhes da avaliação estão disponíveis em `notebooks/mlp_roubo_furto.ipynb` e `reports/comparacao_arquiteturas.csv`.

### Dados utilizados

Os dados foram obtidos no portal de estatísticas da **Secretaria da Segurança Pública de São Paulo (SSP-SP)**.

- **Fonte:** [SSP-SP — Portal de Estatísticas](https://www.ssp.sp.gov.br/estatistica/consultas)
- **Base utilizada:** Celulares Subtraídos (2025).
- **Arquivo:** `CelularesSubtraidos_2025.xlsx`
- **Aba:** `CELULAR_2025`

O conjunto de dados foi filtrado para incluir apenas ocorrências registradas na cidade de São Paulo, classificadas como roubo ou furto, considerando uma ocorrência por boletim e removendo registros ambíguos.

A amostra de 20.000 registros utilizada no treinamento está disponível em `data/amostra_sp_20k.csv`, permitindo reproduzir o projeto sem precisar baixar novamente a base original.

**Cuidados com os dados:**
- Informações que poderiam revelar diretamente a classificação da ocorrência não foram utilizadas como variáveis de entrada.
- Dados pessoais ou de localização específica, como logradouro, CEP e coordenadas, não foram utilizados.
- O processo de filtragem está documentado em `data/funil.json`.

### Tecnologias

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Flask
- Jupyter Notebook
- Scikit-learn

### Estrutura do projeto

```text
app/            Aplicação web desenvolvida com Flask
src/            Pré-processamento e preparação dos dados
notebooks/      Notebook com treinamento e avaliação dos modelos
model/          Modelo treinado, pesos e métricas
data/           Amostra de dados e informações sobre os filtros
reports/        Relatório técnico, gráficos e comparação dos modelos
tools/          Scripts auxiliares para geração de notebooks e relatórios
```

### Como executar

**1. Executar a aplicação web**

O modelo treinado já está incluído no repositório. Portanto, não é necessário executar o treinamento para testar a aplicação.

```bash
pip install -r requirements.txt
python app/app.py
```

Acesse: `http://127.0.0.1:5000`

**2. Reproduzir o treinamento**

Para executar o treinamento e a avaliação dos modelos:

```bash
pip install -r requirements-train.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace mlp_roubo_furto.ipynb
```

O notebook utiliza o arquivo original da SSP-SP, caso esteja disponível em `data/`. Caso contrário, utiliza a amostra de 20.000 registros incluída no projeto.

As sementes aleatórias foram fixadas em 42 para facilitar a reprodução dos resultados.

### Implementação do modelo

A aplicação Flask utiliza os pesos da rede neural treinada com Keras, exportados para `model/mlp_weights.npz`.

Para manter a aplicação leve, a arquitetura da rede é reproduzida diretamente com NumPy, utilizando as mesmas etapas de pré-processamento aplicadas durante o treinamento, disponíveis em `src/features.py`.

A implementação foi validada comparando suas saídas com as do modelo original em Keras, com diferença máxima inferior a 1e-7.

Dessa forma, a aplicação pode funcionar sem precisar instalar o TensorFlow no ambiente de produção.

### Uso de IA generativa

Claude (Anthropic) foi utilizado como ferramenta de apoio durante o desenvolvimento, incluindo exploração dos dados, implementação de código, treinamento do modelo, desenvolvimento da aplicação e documentação.

O código e os resultados foram revisados, incluindo verificações para evitar vazamento de dados.

---

## 🇺🇸 English

An independent Machine Learning project that uses a **Multi-Layer Perceptron (MLP)** neural network, developed with TensorFlow/Keras, to classify mobile phone theft incidents reported in the city of São Paulo, Brazil, as either **robbery or theft**.

The project also includes a web application built with Flask, allowing users to submit new examples and view the classifications generated by the model.

> **Important:** The model classifies the type of an already reported or hypothetical incident. It does not predict crimes or estimate the likelihood of a crime occurring at a specific location or time.

**Web application:** https://mlp-roubo-furto.onrender.com

### Results

The model was evaluated on a test set containing 3,000 records. Architecture M3 was selected based on validation results.

| Model | Accuracy | Precision | Recall | F1 (robbery) |
|---|---:|---:|---:|---:|
| **MLP M3 (128-64-32 + Dropout)** | 83.3% | 0.754 | 0.819 | 0.785 |
| Logistic Regression (baseline) | 83.4% | 0.761 | 0.808 | 0.784 |
| Always predict "theft" (baseline) | 62.8% | – | 0 | 0 |

Four neural network architectures (M1, M2, M3, and M4) were tested, using different layer configurations and regularization techniques. Results were relatively similar across architectures and compared to the logistic regression baseline.

Detailed evaluation results are available in `notebooks/mlp_roubo_furto.ipynb` and `reports/comparacao_arquiteturas.csv`.

### Data sources

The dataset was obtained from the official statistics portal of the **São Paulo State Public Security Department (SSP-SP)**.

- **Source:** [SSP-SP — Statistics Portal](https://www.ssp.sp.gov.br/estatistica/consultas)
- **Dataset:** Stolen Mobile Phones (2025).
- **File:** `CelularesSubtraidos_2025.xlsx`
- **Sheet:** `CELULAR_2025`

The dataset was filtered to include only incidents reported in the city of São Paulo, classified as robbery or theft. One record per police report was retained, and ambiguous records were excluded.

The sample of 20,000 records used for training is available in `data/amostra_sp_20k.csv`, allowing the project to be reproduced without downloading the original dataset again.

**Data handling considerations:**
- Features that could directly reveal the incident classification were excluded from model inputs.
- Personal and precise location data, such as street addresses, postal codes, and coordinates, were not used.
- The complete filtering process is documented in `data/funil.json`.

### Technologies

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Flask
- Jupyter Notebook
- Scikit-learn

### Project structure

```text
app/            Flask web application
src/            Data preprocessing and preparation
notebooks/      Model training and evaluation notebook
model/          Trained model, weights, and metrics
data/           Dataset sample and filtering information
reports/        Technical report, charts, and architecture comparison
tools/          Helper scripts for notebook and report generation
```

### How to run

**1. Run the web application**

The trained model is already included in the repository, so there is no need to run the training process to test the application.

```bash
pip install -r requirements.txt
python app/app.py
```

Open: `http://127.0.0.1:5000`

**2. Reproduce the training process**

To run model training and evaluation:

```bash
pip install -r requirements-train.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace mlp_roubo_furto.ipynb
```

The notebook uses the original SSP-SP dataset if it is available in `data/`. Otherwise, it uses the included sample of 20,000 records.

Random seeds are fixed at 42 to improve reproducibility.

### Model implementation

The Flask application loads the neural network weights trained with Keras and exported to `model/mlp_weights.npz`.

To keep the application lightweight, the neural network architecture is implemented directly in NumPy, using the same preprocessing steps applied during training, available in `src/features.py`.

The implementation was validated against the original Keras model, with a maximum output difference below 1e-7.

This approach allows the application to run without requiring TensorFlow in the production environment.

### Generative AI usage

Claude (Anthropic) was used as a supporting tool throughout development, including data exploration, code implementation, model training, application development, and documentation.

The code and results were reviewed, including checks to prevent data leakage.
