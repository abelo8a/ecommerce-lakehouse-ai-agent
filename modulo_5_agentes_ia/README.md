# 🤖 Módulo 5: Agentes Autónomos de IA con Tool Calling

Este módulo integra los componentes previos del laboratorio en un **Agente Analista de Datos** capaz de interpretar preguntas de negocio, razonar qué herramienta necesita, generar y ejecutar código real (`SQL` y `Python`) y formular respuestas ejecutivas, operando 100% con modelos abiertos en GPU sin dependencia de API Keys externas.

---

## 🏗️ Flujo de Razonamiento del Agente (Agent Loop)

```mermaid
graph LR
    A[Pregunta de Negocio] --> B{Qwen 2.5 3B Instruct}
    B -->|Tool Call JSON| C[consultar_ventas_sql]
    B -->|Tool Call JSON| D[predecir_ticket_alto]
    C -->|SQLite SELECT| E[(Tabla ventas_gold)]
    D -->|Inferencia| F[Modelo Random Forest]
    E & F -->|Observación JSON| B
    B --> G[Respuesta Ejecutiva Final]
```

---

## ⚙️ Herramientas (Tools) y Seguridad Implementada
* **`consultar_ventas_sql`:** Traduce preguntas en lenguaje natural a consultas `SQL` (*Text-to-SQL*) sobre la tabla `ventas_gold`. Incluye un *guardrail* de seguridad que valida que la instrucción comience estrictamente con `SELECT`, bloqueando cualquier modificación o borrado de datos.
* **`predecir_ticket_alto`:** Conecta el clasificador supervisado del Módulo 3 (`RandomForestClassifier`) para evaluar carritos potenciales en tiempo real y devolver su probabilidad de conversión a Ticket Alto (`>= $5,000`).
* **Orquestación Nativa (*Agent Loop*):** Bucle implementado en Python puro que intercepta las etiquetas estructuradas `<tool_call>`, ejecuta la función correspondiente e inyecta el resultado en formato JSON de vuelta al contexto del LLM.

---

## 🚀 Cómo Ejecutarlo
1. Abre [`modulo5_agente_ia_tools.ipynb`](./modulo5_agente_ia_tools.ipynb) en **Google Colab**.
2. Activa la aceleración por hardware: **`Entorno de ejecución` > `Cambiar tipo de entorno de ejecución` > `GPU T4`**.
3. Ejecuta las celdas secuencialmente para inicializar la base de datos en memoria, entrenar el modelo base, cargar `Qwen/Qwen2.5-3B-Instruct` y correr las pruebas autónomas.
