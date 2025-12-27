# Fraud Detection with DBSCAN (Banking Transactions)

Detección de anomalías financieras utilizando DBSCAN y reducción de dimensionalidad (PCA), con enfoque en decisiones operativas y trade-offs de negocio.

## Objetivo de negocio
Identificar transacciones anómalas (potenciales fraudes) que se desvían del comportamiento normal de los clientes, maximizando la detección efectiva sin generar una carga operativa excesiva ni afectar negativamente la experiencia del cliente.

## Metodología
- Preprocesamiento con transformación logarítmica en variables monetarias
- Estandarización de variables
- Reducción de dimensionalidad con PCA
- Detección de anomalías mediante DBSCAN
- Evaluación con métricas de negocio (Precisión y Recall)

## Estructura del repositorio
- `notebooks/` → Notebook principal del modelo
- `docs/` → Documento explicativo del proyecto
- `database/` → Instrucciones para el dataset

## Ejecución
```bash
pip install -r requirements.txt
jupyter notebook

