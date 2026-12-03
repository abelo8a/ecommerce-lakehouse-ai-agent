# 🚀 Laboratorio de Ingeniería de Datos e Inteligencia Artificial

![Python](https://shields.io)
![Pandas](https://shields.io)
![PySpark](https://shields.io)
![Databricks](https://shields.io)
![GenAI](https://shields.io)

Portafolio práctico de proyectos *end-to-end* enfocados en las tecnologías más demandadas del mercado: **Ingeniería de Datos (Python, PySpark, Lakehouse)**, **Machine Learning Aplicado**, **LLMs (RAG)** y **Agentes Autónomos de IA**.

---

## 🏗️ Arquitectura General del Proyecto

El laboratorio sigue un flujo progresivo donde los datos crudos se ingieren, transforman y modelan hasta alimentar sistemas inteligentes capaces de responder preguntas y ejecutar consultas de negocio:

```mermaid
graph LR
    A[APIs Públicas / Datos Crudos] -->|Python & Pandas| B(Capa Bronze / Parquet)
    B -->|PySpark & Delta Lake| C(Capas Silver & Gold)
    C -->|Scikit-Learn| D[Modelos Predictivos ML]
    C -->|Embeddings & Vector DB| E[Sistema RAG / LLMs]
    D & E -->|Tool Calling & SQL| F[Agente Analista de Datos]
```

---

## 📚 Módulos, Entregables y Enlaces Directos

| Módulo | Entregable y Enfoque Técnico | Stack Principal | Accesos Directos | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **01. Cimientos de Datos y APIs** | Pipeline ETL de e-commerce, *flattening* de JSON, cálculo de KPIs comerciales y exportación columnar. | `Python`, `Pandas`, `Requests`, `Parquet` | [📄 Docs](./modulo_1_etl_python) • [💻 Notebook](./modulo_1_etl_python/modulo1_etl_ecommerce.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **02. Procesamiento Distribuido** | Arquitectura Medallion (Bronze, Silver, Gold), Window Functions, Widgets interactivos y Liquid Clustering. | `PySpark`, `Databricks`, `Spark SQL`, `Delta Lake` | [📄 Docs](./modulo_2_pyspark_lakehouse) • [💻 Notebook](./modulo_2_pyspark_lakehouse) | ✅ Completado |
| **03. Machine Learning Aplicado** | Ingesta resiliente (*fallback*), *feature engineering*, clasificación Random Forest (95% accuracy) y serialización. | `Scikit-Learn`, `Pandas`, `NumPy`, `Joblib` | [📄 Docs](./modulo_3_ml_aplicado) • [💻 Notebook](./modulo_3_ml_aplicado/modulo3_ml_clasificacion.ipynb) • [![Open In Colab](https://google.com)](https://google.com) | ✅ Completado |
| **04. LLMs y Sistemas RAG** | Generación Aumentada por Recuperación sobre reportes empresariales con salidas estructuradas. | `LLMs API`, `Vector DB`, `Embeddings` | *En desarrollo* | 🔄 En progreso |
| **05. Agentes de IA** | Agentes con *Tool Calling* para traducir preguntas de negocio a consultas SQL/PySpark. | `LangGraph` / `MCP`, `Python`, `PySpark` | *Próximamente* | ⏳ Pendiente |

---

## 🛠️ Entorno de Desarrollo
* **Procesamiento y Experimentación:** Google Colab & Jupyter Notebook
* **Big Data & Lakehouse:** Databricks Community Edition
* **Control de Versiones:** Git & GitHub
