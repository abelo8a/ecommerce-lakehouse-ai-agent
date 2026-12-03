# 🚀 Laboratorio de Ingeniería de Datos e Inteligencia Artificial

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

## 📚 Módulos y Progreso

| Módulo | Enfoque Técnico | Stack Principal | Estado |
| :--- | :--- | :--- | :--- |
| **[01. Cimientos de Datos y APIs](./modulo_1_etl_python)** | Consumo de APIs REST, aplanamiento de JSON anidado (*flattening*), limpieza y almacenamiento columnar. | `Python`, `Pandas`, `Requests`, `Parquet` | ✅ Completado |
| **02. Procesamiento Distribuido y Lakehouse** | Arquitectura Medallion (Bronze, Silver, Gold), reglas de calidad de datos y particionamiento. | `PySpark`, `Databricks`, `Spark SQL`, `Delta Lake` | 🔄 En progreso |
| **03. Machine Learning Aplicado** | Preparación de variables (*feature engineering*), entrenamiento y evaluación de modelos predictivos de negocio. | `Scikit-Learn`, `Pandas`, `NumPy` | ⏳ Pendiente |
| **04. LLMs y Sistemas RAG** | Generación Aumentada por Recuperación sobre documentos y reportes empresariales con salidas estructuradas. | `LLMs API`, `Vector DB`, `Embeddings` | ⏳ Pendiente |
| **05. Desarrollo de Agentes de IA** | Agentes con *Tool Calling* capaces de traducir preguntas de negocio a consultas SQL/PySpark y analizar resultados. | `LangGraph` / `MCP`, `Python`, `PySpark` | ⏳ Pendiente |

---

## 🛠️ Entorno de Desarrollo
* **Procesamiento y Experimentación:** Google Colab & Jupyter Notebook
* **Big Data & Lakehouse:** Databricks Community Edition
* **Control de Versiones:** Git & GitHub
