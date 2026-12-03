# ⚡ Módulo 2: Procesamiento Distribuido y Lakehouse (PySpark & Delta Lake)

Este módulo escala los datos limpios generados en el Módulo 1 implementando una **Arquitectura Medallion** (capas *Bronze*, *Silver* y *Gold*) sobre **Databricks** y **Delta Lake**, incorporando parametrización dinámica y técnicas modernas de optimización de almacenamiento.

---

## 🏗️ Flujo de la Arquitectura Medallion

1. **Capa Bronze (`ecommerce_bronze`):** Ingesta del archivo columnar Parquet desde Unity Catalog Volumes, añadiendo trazabilidad mediante estampas de tiempo (`fecha_ingesta_lakehouse`).
2. **Capa Silver (`ecommerce_silver`):** Deduplicación por llave compuesta (`id_venta`, `id_producto`), validación de reglas de negocio, cálculo de ahorro unitario y segmentación dinámica de tickets (`Alto`, `Medio`, `Bajo`).
3. **Capa Gold (`ecommerce_gold_productos`):** Agregación de métricas ejecutivas por producto y generación de rankings comerciales utilizando **Window Functions** (`dense_rank`).

---

## ⚙️ Optimización y Buenas Prácticas Aplicadas
* **Parametrización con Widgets (`dbutils.widgets`):** Selector interactivo de fecha (`fecha_proceso`) para ejecutar cargas incrementales o filtradas sin modificar el código fuente.
* **Liquid Clustering (`CLUSTER BY`):** Optimización física de la tabla Silver (`ecommerce_silver_clustered`) agrupando datos por `segmento_ticket` e `id_producto` para acelerar consultas analíticas y reducir costos de lectura.
* **Formato Delta Lake:** Transacciones ACID, evolución de esquema (`overwriteSchema`) y auditoría mediante `DESCRIBE DETAIL`.
