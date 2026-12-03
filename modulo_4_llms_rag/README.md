# 🧠 Módulo 4: LLMs y Sistemas RAG (Generación Aumentada por Recuperación)

Este módulo implementa un sistema **RAG (*Retrieval-Augmented Generation*)** ejecutado 100% con modelos abiertos sobre GPU, capaz de responder consultas comerciales basándose exclusivamente en documentación interna del e-commerce y citando la fuente exacta para evitar alucinaciones.

---

## 🏗️ Arquitectura del Pipeline RAG

```mermaid
graph LR
    A[Documentos Internos] -->|SentenceTransformer| B[Embeddings Vectoriales]
    B --> C[(ChromaDB Vector Store)]
    D[Pregunta del Usuario] -->|Búsqueda Semántica Top-K| C
    C -->|Contexto + Metadatos| E[Prompt Estructurado]
    E -->|Qwen 2.5 3B Instruct| F[Respuesta con Citas de Fuente]
```

---

## ⚙️ Componentes Técnicos
* **Modelo de Embeddings:** `paraphrase-multilingual-MiniLM-L12-v2` para representación semántica en español.
* **Base de Datos Vectorial:** `ChromaDB` con almacenamiento de documentos y metadatos de trazabilidad (`fuente`).
* **LLM Open-Weights:** `Qwen/Qwen2.5-3B-Instruct` ejecutado en precisión `float16` sobre GPU T4 en Google Colab (sin dependencia de API keys externas).
* **Control de Alucinaciones (*Grounding*):** Configuración de baja temperatura (`0.1`) e instrucciones estrictas del sistema para rechazar preguntas fuera del dominio documental y citar siempre el archivo origen.

---

## 🚀 Cómo Ejecutarlo
1. Abre [`modulo4_rag_ecommerce.ipynb`](./modulo4_rag_ecommerce.ipynb) en **Google Colab**.
2. Activa la aceleración por hardware: **`Entorno de ejecución` > `Cambiar tipo de entorno de ejecución` > `GPU T4`**.
3. Ejecuta las celdas secuencialmente para indexar los documentos y probar las consultas de validación.
