# Datasets

Este proyecto utiliza dos datasets transaccionales bancarios:

## 1️⃣ Dataset sin etiqueta (entrenamiento)
- Archivo: `datos_oficiales_unlabeled.csv`
- Uso: Entrenamiento del modelo DBSCAN
- Características:
  - No contiene la variable `fraude_confirmado`
  - Permite un enfoque 100% no supervisado

## 2️⃣ Dataset con etiqueta (evaluación)
- Archivo: `datos_oficiales_labeled.csv`
- Uso: Evaluación del modelo
- Características:
  - Incluye la variable `fraude_confirmado`
  - Se utiliza únicamente para calcular métricas de negocio (Precisión y Recall)

📌 Nota:
La variable objetivo **no se utiliza durante el entrenamiento**, garantizando un enfoque no supervisado real.
