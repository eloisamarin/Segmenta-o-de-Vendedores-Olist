# 🛒 Segmentação de Vendedores Olist (RFM simplificado)

Este projeto implementa uma rotina de ETL (Extract, Transform, Load) e Machine Learning (ML) para **segmentar os vendedores** da plataforma Olist com base em suas métricas de receita e volume de vendas.

A segmentação é essencial para ações de marketing, programas de incentivo e alocação de recursos, permitindo que a empresa trate cada grupo de vendedores de forma personalizada.

## 🚀 Como Funciona

O fluxo de trabalho é executado diariamente (ou sob demanda) e consiste nas seguintes etapas (conforme o diagrama de fluxo):

1.  **Extract & Transform (SQL):** Os dados brutos são lidos do banco `olist.db`. Uma *query* agrega as transações dos vendedores para calcular:
    * `totalRevenue`: Receita total gerada.
    * `qtSalles`: Quantidade de vendas realizadas.
2.  **Load & Transform (Python):** O Python lê o resultado da *query* e aplica o algoritmo de clustering **K-Means**.
    * O modelo é treinado com 4 clusters ($n\_clusters=4$).
    * A label do cluster é adicionada como uma nova coluna (`cluster`) ao DataFrame.
3.  **Load (SQL):** O DataFrame resultante, contendo o `seller_id` e seu respectivo `cluster`, é gravado de volta no banco de dados `olist.db` em uma nova tabela chamada **`sellers_cluster`**.

## 🛠️ Tecnologias Utilizadas

* **Python:** Linguagem principal de execução.
* **Pandas:** Manipulação e processamento de dados.
* **SQLAlchemy:** Conexão com o banco de dados.
* **Scikit-learn:** Implementação do algoritmo K-Means.
* **SQLite:** Banco de dados de armazenamento (`olist.db`).

## ⚙️ Configuração e Execução

### Pré-requisitos

Certifique-se de ter o Python e as seguintes bibliotecas instaladas:

```bash
pip install pandas sqlalchemy scikit-learn
