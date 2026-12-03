# 🤖 Módulo 3: Machine Learning Aplicado (Clasificación de Ticket Alto)

Este módulo construye un flujo completo de **Machine Learning Supervisado** utilizando `Scikit-Learn` para predecir si una orden de compra pertenecerá al segmento de **Ticket Alto** (`total_neto >= $5,000`), incorporando resiliencia en la ingesta y serialización del modelo para producción.

---

## ⚙️ Flujo Técnico Implementado
1. **Ingesta Resiliente (*Fallback*):** Consumo de API REST con manejo de excepciones (`try/except`) y generación automática de datos sintéticos controlados en caso de indisponibilidad externa.
2. **Feature Engineering:** Creación de la variable objetivo binaria `es_ticket_alto` a partir del comportamiento transaccional (`precio_unitario`, `cantidad`, `descuento_pct`).
3. **Entrenamiento y Validación:** División estratificada (`80%` entrenamiento / `20%` prueba) y entrenamiento de un clasificador **Random Forest** (`n_estimators=100`), alcanzando un **95% de Accuracy y F1-Score**.
4. **Inferencia y Serialización:** Simulación de predicciones con probabilidades (`predict_proba`) sobre carritos nuevos y exportación del modelo entrenado mediante `joblib` (`modelo_ticket_alto_rf.joblib`).
