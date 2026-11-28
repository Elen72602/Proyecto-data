# Predicción de contratación de depósitos a plazo

Proyecto introductorio de machine learning con Python. El notebook recorre un caso de negocio completo, desde la descarga de datos reales por la API de Kaggle hasta la evaluación de un modelo de clasificación.

## Caso de negocio

Un banco quiere ofrecer depósitos a plazo por teléfono y necesita decidir a quién llamar primero. Si el equipo comercial tiene 1 000 contactos en su lista y capacidad para hacer 100 llamadas, puede usar el puntaje del modelo para ordenar la lista y empezar por los primeros 100.

El modelo aprende de campañas anteriores de un banco portugués. Usa información disponible antes de llamar, como la edad, los préstamos y el historial de campañas. La duración de la llamada queda fuera porque solo se conoce después del contacto.

## Datos y conexión a Kaggle

| Elemento | Detalle |
|---|---|
| Dataset | `henriqueyamahata/bank-marketing` |
| Método | `GET` |
| Endpoint | `https://www.kaggle.com/api/v1/datasets/download/henriqueyamahata/bank-marketing` |
| Archivo dentro del ZIP | `bank-additional-full.csv` |
| Autenticación | Descarga pública sin token |
| Tamaño original | 41 188 filas y 21 columnas |
| Variable objetivo | `y` — `yes` si contrató el depósito y `no` si no lo contrató |

El notebook descarga el ZIP con `requests` y lee el CSV directamente en memoria con `pandas`.

## Flujo del proyecto

1. **Exploración y limpieza.** Revisa los tipos de datos, identifica valores `unknown` y elimina 12 filas idénticas. Quedan 41 176 registros.
2. **Preparación.** Convierte la respuesta a `0` y `1`, divide los datos en 80 % para entrenamiento y 20 % para prueba, y prepara las variables numéricas y categóricas. El preprocesamiento se ajusta con los datos de entrenamiento.
3. **Entrenamiento.** Ajusta una regresión logística y la compara con una referencia que siempre predice la clase más frecuente.
4. **Evaluación.** Calcula las métricas, muestra la matriz de confusión y ordena los registros de prueba por puntaje de contratación.

## Resultados

| Modelo | Exactitud | Precisión | Recall | F1 |
|---|---:|---:|---:|---:|
| Clase mayoritaria | 88,7 % | 0,0 % | 0,0 % | 0,0 % |
| Regresión logística | 82,8 % | 29,4 % | 37,6 % | 33,0 % |

En el conjunto de prueba, la regresión marcó 1 186 registros para priorizar y 349 de ellos habían contratado el depósito. Esos 349 representan el 37,6 % de las 928 contrataciones reales. La referencia logró mayor exactitud al predecir siempre la respuesta más común y detectó cero contrataciones.

La evaluación usa una división aleatoria del histórico. Para estimar el desempeño en una campaña futura, habría que reservar un periodo posterior para la prueba.

## Cómo ejecutarlo

1. Descarga el [notebook del proyecto](./ML_Basico_Kaggle_Marketing_Bancario.ipynb).
2. Ábrelo en Google Colab con **Archivo → Subir cuaderno**, o en Jupyter con un kernel de Python 3.
3. Ejecuta todas las celdas en orden. La primera instala las dependencias y el notebook descarga los datos automáticamente. Se necesita conexión a internet.

## Fuentes

- [Bank Marketing en Kaggle](https://www.kaggle.com/datasets/henriqueyamahata/bank-marketing)
- [Dataset original y diccionario de variables en UCI Machine Learning Repository](https://doi.org/10.24432/C5K306)