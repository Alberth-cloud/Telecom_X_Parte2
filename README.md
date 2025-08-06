#  Análisis de Cancelación de Clientes - TelecomX

Este proyecto tiene como objetivo predecir la cancelación de clientes (churn) en una empresa de telecomunicaciones, utilizando técnicas de **Machine Learning** y análisis exploratorio. Se implementan y comparan distintos modelos de clasificación para identificar los factores más relevantes que influyen en la decisión de un cliente de dejar el servicio.

---

## Contenido del Proyecto

- `TelecomX_Data2.csv`: Dataset con información de los clientes.
- `notebook.ipynb`: Análisis exploratorio, preparación de datos y entrenamiento de modelos.
  

---

## Objetivos del Proyecto

1. Predecir la cancelación de clientes utilizando modelos de clasificación.
2. Identificar variables clave que afectan la permanencia del cliente.
3. Proponer estrategias de retención basadas en los resultados obtenidos.

---

##  Modelos Utilizados

-  Regresión Logística
-  Random Forest


---

## Proceso

### 1. Carga y limpieza de datos
- Eliminación de valores nulos o inválidos.
- Conversión de variables categóricas (One-Hot Encoding).
- Conversión de campos como `TotalCharges` a valores numéricos.

### 2. Análisis Exploratorio (EDA)
- Visualización de variables como:
  - `tenure × Cancelación`
  - `TotalCharges × Cancelación`
  - Tipo de contrato (`Contract`)
  - Servicio de internet (`InternetService`)
- Uso de `boxplots`, `scatterplots` y `heatmaps`.

### 3. División del dataset
- Separación en conjuntos de entrenamiento y prueba (80%/20%).

### 4. Normalización
- Uso de `StandardScaler` para modelos sensibles a escala (como regresión logística).

### 5. Entrenamiento de modelos
- Entrenamiento de modelos y predicciones en el conjunto de prueba.

### 6. Evaluación
- Métricas utilizadas:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Matriz de Confusión

---

##  Resultados

###  Regresión Logística
- Accuracy: 0.80
- Recall: 0.52
- Mejor desempeño general en comparación con otros modelos.

###  Random Forest
- Accuracy: 0.78
- Recall: 0.44
- Potencial de mejora mediante ajuste de hiperparámetros.

---

##  Conclusiones

###  Factores clave que influyen en la cancelación:
- Tipo de contrato (mayor riesgo con contratos mensuales).
- Antigüedad del cliente (`tenure`).
- Cargos mensuales altos.
- Uso de facturación electrónica.

### 🛡 Estrategias de Retención Sugeridas:
- Incentivar contratos a largo plazo.
- Programas de fidelización para nuevos clientes.
- Revisión personalizada de tarifas.
- Mejorar experiencia en clientes con fibra óptica.
- Comunicación proactiva en facturación digital.

---

##  Requisitos Técnicos

- Python 3.8+
- Bibliotecas:
  - `pandas`
  - `numpy`
  - `matplotlib
