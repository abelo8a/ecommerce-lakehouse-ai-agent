# 🚀 E-Commerce Lakehouse & AI Agent Pipeline

![Python](https://shields.io)
![Pandas](https://shields.io)
![PySpark](https://shields.io)
![Databricks](https://shields.io)
![PowerBI](https://shields.io)
![GenAI](https://shields.io)

Portafolio práctico *end-to-end* que integra **Ingeniería de Datos (Python, PySpark, Lakehouse)**, **Machine Learning Aplicado**, **LLMs (RAG)**, **Agentes Autónomos de IA** y **Business Intelligence (Power BI)** sobre un caso de negocio de comercio electrónico.

---

## 🏗️ Arquitectura General del Proyecto

El flujo cubre todo el ciclo de vida del dato: desde su extracción vía API y modelado en arquitectura Medallion, hasta alimentar modelos predictivos, sistemas de recuperación documental, agentes analistas y tableros ejecutivos de toma de decisiones.

```mermaid
graph LR
    A[APIs Públicas / Datos Crudos] -->|Python & Pandas| B(Capa Bronze / Parquet)
    B -->|PySpark & Delta Lake| C(Capas Silver & Gold)
    C -->|Scikit-Learn| D[Modelos Predictivos ML]
    C -->|Embeddings & Vector DB| E[Sistema RAG / LLMs]
    D & E -->|Tool Calling & SQL| F[Agente Analista de Datos]
    C -->|SQL Warehouse & DAX| G[Dashboard Ejecutivo Power BI]
```

---

## 📚 Módulos, Entregables y Enlaces Directos

| Módulo | Entregable y Enfoque Técnico | Stack Principal | Accesos Directos | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **01. Cimientos de Datos y APIs** | Pipeline ETL de e-commerce, *flattening* de JSON, cálculo de KPIs comerciales y exportación columnar. | `Python`, `Pandas`, `Requests`, `Parquet` | [📄 Docs](./modulo_1_etl_python) • [💻 Notebook](./modulo_1_etl_python/modulo1_etl_ecommerce.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **02. Procesamiento Distribuido** | Arquitectura Medallion (Bronze, Silver, Gold), Window Functions, Widgets interactivos y Liquid Clustering. | `PySpark`, `Databricks`, `Spark SQL`, `Delta Lake` | [📄 Docs](./modulo_2_pyspark_lakehouse) • [💻 Notebook](./modulo_2_pyspark_lakehouse) | ✅ Completado |
| **03. Machine Learning Aplicado** | Ingesta resiliente (*fallback*), *feature engineering*, clasificación Random Forest (95% accuracy) y serialización. | `Scikit-Learn`, `Pandas`, `NumPy`, `Joblib` | [📄 Docs](./modulo_3_ml_aplicado) • [💻 Notebook](./modulo_3_ml_aplicado/modulo3_ml_clasificacion.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **04. LLMs y Sistemas RAG** | Búsqueda semántica con embeddings multilingües, base vectorial ChromaDB y Qwen 2.5 con citas de fuente. | `Hugging Face`, `ChromaDB`, `Qwen 2.5`, `PyTorch` | [📄 Docs](./modulo_4_llms_rag) • [💻 Notebook](./modulo_4_llms_rag/modulo4_rag_ecommerce.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **05. Agentes de IA** | Agente analista con *Tool Calling* nativo para ejecutar consultas SQL/Python y modelos predictivos de ML. | `Qwen 2.5`, `Tool Calling`, `SQLite`, `Scikit-Learn` | [📄 Docs](./modulo_5_agentes_ia) • [💻 Notebook](./modulo_5_agentes_ia/modulo5_agente_ia_tools.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **06. Visualización & BI** | Conexión directa a Databricks Silver, gobierno de medidas DAX (`_Measures`), KPIs y formato condicional. | `Power BI`, `DAX`, `SQL Warehouse`, `Databricks` | [📄 Docs & Vista Previa](./modulo_6_bi_powerbi) • [📐 Medidas DAX](./modulo_6_bi_powerbi/dax_measures.md) • [📊 Archivo .PBIX](./modulo_6_bi_powerbi/ecommerce_silver_executive_dashboard.pbix) | ✅ Completado |

---

## 🛠️ Entorno de Desarrollo
* **Procesamiento y Experimentación:** Google Colab (GPU T4) & Jupyter Notebook
* **Big Data & Lakehouse:** Databricks Community Edition (Unity Catalog & SQL Warehouse)
* **Modelos y Vector Stores:** Scikit-Learn, Hugging Face Transformers, ChromaDB
* **Business Intelligence:** Power BI Desktop & DAX
* **Control de Versiones:** Git & GitHub
