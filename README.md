# E-commerce Data Warehouse — Analytics-Ready Sales Data

[![CI](https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml)

A dimensional data warehouse demonstration that transforms operational sales records into a star schema for BI and reporting.

**Business use case:** consolidate customer, product, date and channel information into a consistent sales model for revenue and performance analysis.

## Architecture and deliverables

- Four dimensions: customer, product, date and channel.
- Sales fact table with surrogate keys, quantities, prices, discounts and monetary measures.
- Python ETL, SQLite schema, analytical SQL and automated tests.

**Stack:** Python, Pandas, SQLite, SQL, dimensional modeling.

## Run locally

```bash
pip install -r requirements.txt
python scripts/generate_source.py
python src/load_dw.py
python -m unittest discover -s tests -v
```

Review [schema.sql](sql/schema.sql) and [analytics.sql](sql/analytics.sql). The database is generated in `data/output/ecommerce_dw.db`.

**Scope:** local demonstration warehouse, not a production incremental-load or orchestration platform.

[Leia a documentação em português](#português-brasil)

---

## Português (Brasil)

# E-commerce Data Warehouse

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-ETL-3776AB?logo=python&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-Star%20Schema-4479A1">
  <img alt="Data Warehouse" src="https://img.shields.io/badge/Data%20Warehouse-Dimensional-6B46C1">
  <a href="https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml/badge.svg"></a>
</p>


[![CI](https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/ecommerce-datawarehouse/actions/workflows/ci.yml)

Mini **Data Warehouse em modelo estrela** para análise de vendas. O projeto transforma arquivos operacionais em dimensões e tabela fato, aplica ETL em Python e disponibiliza consultas analíticas em SQL.

## 🎯 Objetivo

Demonstrar a passagem de dados operacionais para uma estrutura dimensional mais adequada a Business Intelligence e análise.

## 🛠️ Stack

**Python · Pandas · SQL · SQLite · ETL · Modelagem Dimensional**

## 🧩 Modelo dimensional

```mermaid
flowchart LR
    C[dim_customer] --> F[fact_sales]
    P[dim_product] --> F
    D[dim_date] --> F
    CH[dim_channel] --> F
```

### Dimensões

- `dim_customer`
- `dim_product`
- `dim_date`
- `dim_channel`

### Fato

- `fact_sales`: quantidade, preço unitário, desconto, valor bruto e valor líquido.

## 🔄 Pipeline ETL

```text
CSVs operacionais
      ↓
Pandas
      ↓
Construção de dimensões
      ↓
Geração das surrogate keys
      ↓
Construção da fact_sales
      ↓
SQLite / Star Schema
      ↓
Consultas analíticas
```

## 📂 Estrutura

```text
ecommerce-datawarehouse/
├── data/
│   ├── raw/
│   └── output/
├── scripts/generate_source.py
├── sql/
│   ├── schema.sql
│   └── analytics.sql
├── src/load_dw.py
├── tests/test_dw.py
├── requirements.txt
└── README.md
```

## ▶️ Como executar

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/generate_source.py
python src/load_dw.py
sqlite3 data/output/ecommerce_dw.db < sql/analytics.sql
```

### Testes

```bash
python -m unittest discover -s tests -v
```

## 🧠 O que este projeto demonstra

- ETL com Python e Pandas;
- modelagem dimensional e Star Schema;
- surrogate keys;
- tabela fato e dimensões;
- integridade referencial;
- índices para consultas analíticas;
- SQL voltado a métricas de negócio.

## ⚠️ Limitações

O projeto utiliza SQLite e dados sintéticos para manter a execução local simples. Uma evolução natural seria migrar o DW para PostgreSQL ou uma plataforma cloud e adicionar orquestração e cargas incrementais.

---

Desenvolvido por **Eduardo de Toledo Dias**.

[Portfólio](https://dudxzz-25.github.io/portfolio-web/) · [GitHub](https://github.com/dudxzz-25) · [LinkedIn](https://www.linkedin.com/in/eduardo-de-toledo-dias-880b9834b/)

## Qualidade e limitações operacionais

O ETL dimensional usa surrogate keys e junções internas. A carga rejeita perdas de linhas na construção da fato para impedir que vendas sem dimensão desapareçam silenciosamente. Confira contagem de vendas, receita bruta/líquida e integridade referencial antes de promover uma carga.
