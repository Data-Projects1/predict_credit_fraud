# Detecção de Fraudes em Transações com Cartão de Crédito

![card_safe](/img/secure_payment.jpg "Card Safety")

Neste projeto, trabalhei na identificação de transações com maior risco de fraude, utilizando análise exploratória, preparação dos dados, comparação de modelos de classificação e ajuste de hiperparâmetros.

O objetivo foi estimar a probabilidade de fraude de cada transação, apoiando a priorização de operações que podem exigir uma verificação adicional.

O trabalho utiliza os dados da competição **Predicting Credit Card Fraud**, do Kaggle.

[Versão dos resultados apresentados](https://github.com/Data-Projects1/predict_credit_fraud/blob/b181ad9d3565d0c56b0ea20bd9a27b556d8a2b77/notebooks/predict_credit_fraud.ipynb) · [Competição no Kaggle](https://www.kaggle.com/competitions/playground-series-s6e11/overview)

O projeto aborda etapas importantes do ciclo CRISP-SP de um modelo de Machine Learning:

1. Questão de negócio
2. Entendimento do negócio
3. Coleta de dados
4. Limpeza de dados
5. Exploração de dados (EDA)
6. Modelagem de dados
7. Algoritmos de Machine Learning (treinamento de modelos de classificação)
8. Avaliação dos algoritmos (otimização de hiperparâmetros)
9. Exportação do modelo

## Estrutura das pastas

| Pasta            | Descrição                                                             |
| ---------------- | --------------------------------------------------------------------- |
| img              | Imagens utilizadas no projeto                                         |
| notebook         | Notebook com processo de análise de dados e desenvolviemnto do modelo |
| src              | Versionamento do python                                               |
| .gitignore       | Arquivos com dados a serem ignorados na publicação                    |
| README.md        | Documentação do projeto                                               |
| requirements.txt | Requisitos mínimos para executar o projeto                            |

## Análise curva ROC

A avaliação da análise será com base na área sob a curva ROC (Receiver Operating Characteristic), para avaliar o desempenho de modelos de classificação de satisfação de forma binária na comparação do cálculo de probabilidade prevista e o resultado observado através de modelos de Machine Learning como Logistic Regression, Random Forest, XGBoost e LightGBM.

### Problema de Negócio

O resultado deve fazer a previsão da probabilidade para a variável de fraude com cartão de crédito.

## Dados

A base disponibilizada na competição [Predicting Credit Card Fraud](https://www.kaggle.com/competitions/playground-series-s6e11/overview) contém:

| Arquivo                 | Registros | Colunas | Finalidade                                |
| ----------------------- | --------: | ------: | ----------------------------------------- |
| `train.csv`             |   699.960 |      26 | Desenvolvimento e avaliação local         |
| `test.csv`              |   299.984 |      25 | Geração das probabilidades para submissão |
| 'sample_submission.csv' |   699.960 |       2 | Desenvolvimento de arquivo de submissão   |

A variável resposta é `is_fraud`: **1 para fraude e 0 para transação não fraudulenta**.

Na base rotulada, existem **11.689 fraudes**, aproximadamente **1,67% dos registros**. Esse desbalanceamento torna a acurácia insuficiente para avaliar o modelo: classificar todas as transações como não fraudulentas já produziria uma acurácia próxima de 98,33%.

Os atributos incluem valor da transação, frequência de operações, tentativas de CVV, risco do estabelecimento, método de autenticação e indicadores de divergências na transação.

## Desenvolvimento

Organizei o trabalho nas seguintes etapas:

1. Inspeção dos dados e análise do desbalanceamento.
2. Divisão estratificada em **80% para treino e 20% para validação**.
3. Análise exploratória das distribuições e das associações com fraude.
4. Seleção de atributos.
5. Transformação com **Yeo-Johnson**, escalonamento com **RobustScaler** e codificação com **One-Hot Encoding**.
6. Representação cíclica da hora e do dia da semana com seno e cosseno.
7. Comparação dos modelos na validação separada e com validação cruzada estratificada de cinco folds.
8. Ajuste do LightGBM com **RandomizedSearchCV e Optuna**.
9. Geração das probabilidades para submissão.

A divisão inicial resultou em **559.968 registros de treino** e **139.992 de validação** nos seguintes campos de dados:

- id - ID que representa uma transação do conjunto de teste.<br/>
- amount_usd - Montante em USD na transação.<br/>
- hours_since_last_txn - Tempo desde a última transação em horas.<br/>
- txn_count_last_24h - Número de transações nas últimas 24h.<br/>
- distance_from_home_km - Distância entre o comerciante e residência.<br/>
- card_age_months - Idade do cartão de crédito.<br/>
- customer_age - Idade do comprador.<br/>
- account_balance_usd - Saldo da conta em USD.<br/>
- cvv_retry_count - Número detentativas do uso do código de segurança do cartão.<br/>
- velocity_score - Índice de velocidade de transações por intervalo de tempo.<br/>
- time_of_day_hour - Hora da transação no dia.<br/>
- day_of_week - Dia da semana da transação.<br/>
- merchant_risk_score - Índice de risco do comerciante.<br/>
- prior_disputes - Índice de contestação do comprador. <br/>
- merchant_category - Categoria do comerciante. <br/>
- card_type - Tipo do cartão de crédito.<br/>
- auth_method - Método de autenticação da transação. <br/>
- channel - Canal da transação.<br/>
- device_type - Dispositivo da transação.<br/>
- is_foreign_transaction - Transação internacional<br/>
- is_new_merchant - Primeira transação no comerciante.<br/>
- used_vpn - Uso de VPN na transação.<br/>
- ip_country_mismatch - Divergência país do IP e origem.<br/>
- billing_shipping_mismatch - Divergência de endereço de cobrança e envio.<br/>
- is_ai_generated_scam_attempt - Tentativa de fraude por IA<br/>
- is_fraud - Indicativo de Fraude. <br/>

## Comparação inicial dos modelos

Comparei **Regressão Logística, Random Forest, LightGBM e XGBoost**.

| Modelo              | ROC AUC — validação separada | ROC AUC — validação cruzada |
| ------------------- | ---------------------------: | --------------------------: |
| Regressão Logística |                       0,9392 |             0,9412 ± 0,0040 |
| Random Forest       |                       0,9257 |             0,9297 ± 0,0034 |
| LightGBM            |                   **0,9430** |         **0,9437 ± 0,0041** |
| XGBoost             |                       0,9321 |             0,9320 ± 0,0037 |

A validação separada utiliza os 20% reservados inicialmente. Na validação cruzada, os valores representam a média e o desvio padrão entre cinco folds do treino.

O LightGBM apresentou o maior ROC AUC nas duas avaliações e foi utilizado nos experimentos de ajuste de hiperparâmetros.

Também avaliei precision, recall, F1, Log Loss e Brier Score para complementar a análise das classificações e das probabilidades.

## Resultados da otimização

Explorei duas estratégias de busca de hiperparâmetros para o LightGBM:

| Estratégia         | Melhor ROC AUC registrado na validação cruzada |
| ------------------ | ---------------------------------------------: |
| RandomizedSearchCV |                                     **0,9465** |
| Optuna — TPE       |                                     **0,9453** |

O melhor resultado registrado no RandomizedSearchCV foi **0,946548**, com desvio padrão de **0,002470** entre os folds. O estudo concluído do Optuna registrou **0,9453**.

As buscas utilizaram conjuntos diferentes: o RandomizedSearchCV reuniu treino e validação, enquanto o estudo citado do Optuna utilizou apenas o treino. Portanto, esses valores documentam os experimentos e não demonstram, isoladamente, a superioridade de uma estratégia sobre a outra.

São resultados locais de validação cruzada durante a otimização, não uma avaliação final independente nem uma pontuação oficial do Kaggle.

### Versão de referência

A comparação inicial e os resultados de otimização apresentados acima correspondem à versão de **28/11/2026**, identificada pelo commit `b181ad9`.

Essa versão utiliza uma seleção mais ampla de atributos. Posteriormente, o notebook passou a incluir um experimento reduzido para nove variáveis de origem, que resultam em 15 colunas após a preparação.

Os resultados dessas configurações devem ser mantidos separados. A versão de referência está vinculada no início deste README para permitir a consulta às saídas correspondentes.

## Entrega e aplicação ao negócio

O notebook contém etapas para treinar versões do LightGBM e gerar um arquivo CSV com **299.984 transações**, contendo:

- `id`: identificador da transação.
- `is_fraud`: probabilidade estimada de fraude.

As probabilidades permitem ordenar as transações pelo risco estimado e apoiar a seleção das operações que serão investigadas.

Uma aplicação operacional precisa considerar o custo de uma fraude não identificada e o impacto de sinalizar uma compra legítima. A definição do limiar para gerar um alerta depende desse equilíbrio e da capacidade da equipe de análise.

A redução de perdas financeiras e os efeitos sobre a experiência dos clientes não foram medidos neste projeto.

## Ferramentas utilizadas

Python, Pandas, NumPy, SciPy, Scikit-learn, Boruta, LightGBM, XGBoost, Optuna, Matplotlib, Seaborn e Jupyter Notebook.

## Como executar

Clone o repositório:

```bash
git clone https://github.com/Data-Projects1/predict_credit_fraud.git
cd predict_credit_fraud
```

Para consultar o código e as saídas da versão documentada nos resultados:

```bash
git checkout b181ad9d3565d0c56b0ea20bd9a27b556d8a2b77
```

Crie e ative um ambiente virtual.

**Windows — Prompt de Comando:**

```bat
py -3.12 -m venv .venv
.venv\Scripts\activate.bat
```

**Linux / macOS — com Python 3.12 instalado:**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
```

Baixe os arquivos na página da competição e organize-os na raiz do projeto:

```text
dataset/
    train.csv
    test.csv
    sample_submission.csv
```

Os dados não estão incluídos no repositório.

Abra o JupyterLab a partir da pasta `notebooks`, mantendo os caminhos relativos utilizados no código:

```bash
cd notebooks
python -m jupyterlab
```

Abra `predict_credit_fraud.ipynb`.

Na célula de exportação, substitua o caminho específico da máquina por:

```python
submission.to_csv("../dataset/submission.csv", index=False)
```

O notebook contém experimentos alternativos. O estudo adicional do Optuna que retorna simultaneamente média e desvio padrão precisa de correção e não deve ser confundido com a busca concluída que obteve ROC AUC de 0,9453.

## Autoria e colaboração

Projeto mantido na organização **Data-Projects1**.

[Ver contribuidores](https://github.com/Data-Projects1/predict_credit_fraud/graphs/contributors)

**Fonte dos dados:** [Kaggle — Predicting Credit Card Fraud](https://www.kaggle.com/competitions/playground-series-s6e11/overview).
