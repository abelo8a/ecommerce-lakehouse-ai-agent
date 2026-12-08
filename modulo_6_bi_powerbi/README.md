# 📊 Módulo 6: Visualización Ejecutiva & BI (Power BI + Databricks Silver)

Este módulo conecta **Power BI Desktop** directamente a la capa **Silver** del Lakehouse en Databricks (`ecommerce_silver`), transformando los datos transaccionales procesados con PySpark en un tablero ejecutivo interactivo con métricas DAX avanzadas.

---

## 🖼️ Vista Previa del Dashboard

![Dashboard Ejecutivo Capa Silver](./dashboard_preview.png)

---

## 📂 Entregables del Módulo
* **[`ecommerce_silver_executive_dashboard.pbix`](./ecommerce_silver_executive_dashboard.pbix):** Archivo fuente de Power BI Desktop con el modelo de datos, visuales interactivos y formato condicional.
* **[`dax_measures.md`](./dax_measures.md):** Catálogo técnico completo con todas las fórmulas DAX de la tabla `_Measures`, organizadas por carpetas de visualización (*Display Folders*).

---

## ⚙️ Arquitectura e Integración
* **Origen de Datos:** Conexión nativa mediante el conector **Azure Databricks** utilizando un *SQL Warehouse* y autenticación segura por *Personal Access Token* con permisos restringidos de lectura (`BI Tools`).
* **Modo de Conectividad (`Import`):** Importación optimizada en memoria (motor VertiPaq) para garantizar tiempos de respuesta instantáneos sin depender de que el clúster gratuito de Databricks permanezca activo.
* **Gobierno de Medidas (`_Measures`):** Tabla dedicada y organizada mediante **Display Folders** (`01. Ventas e Ingresos`, `02. Descuentos y Precios`, `03. Ordenes y Volumen`, `04. Segmento Ticket Alto`, `05. Rankings`).

---

## 📐 KPIs y Fórmulas DAX Destacadas
* **Ingresos Netos y Ventas Brutas:** Seguimiento de facturación real vs. bruta y ahorro acumulado trasladado al cliente (`$104.65K`).
* **Ticket Promedio:** Relación dinámica entre ingresos netos y órdenes únicas (`DIVIDE([Ingresos Netos], [Ordenes Unicas])`).
* **Análisis vs. Promedio Global:** Uso de iteradores y modificadores de contexto (`AVERAGEX`, `ALL`, `ALLSELECTED`) para calcular la desviación porcentual de cada producto frente a la media del catálogo (`Var vs Promedio Global %`), resaltada mediante formato condicional dinámico.
* **Drill-Down Jerárquico:** Matriz interactiva estructurada por `segmento_ticket` $\rightarrow$ `producto`.
