# Priorización de viviendas para evaluación energética

Proyecto básico de machine learning con certificados energéticos de Aragón, España. El notebook recorre la carga de datos, la limpieza, el entrenamiento y la evaluación de un modelo para decidir qué viviendas visitar primero.

## Problema de negocio

Un equipo de rehabilitación energética tiene capacidad para visitar solo al **20 % de su cartera**. Su objetivo es encontrar la mayor cantidad posible de viviendas con calificación de consumo energético **F o G** dentro de ese cupo.

El proyecto entrena un **árbol de decisión** que ordena los casos según su probabilidad estimada de pertenecer a F o G. Usa cuatro datos disponibles antes de la visita: año de construcción, superficie registrada, tipo de vivienda y provincia.

## Datos y metodología

- **Fuente.** El archivo `archive.zip` contiene `energia_aragon.csv` (base original, 192.145 filas) y `df_limpio.csv` (versión ya tratada). El notebook lee directamente el CSV original desde el ZIP.
- **Limpieza.** Se filtran viviendas existentes, se validan fechas y calificaciones, se corrigen formatos numéricos y se conserva una fila por certificado.
- **Variable objetivo.** `1` para certificados F o G y `0` para certificados A–E. El consumo calculado y las emisiones quedan fuera de las variables de entrada porque se conocen durante la certificación.
- **Validación temporal.** Se entrena con 121.620 certificados de 2013–2022 y se prueba con 13.579 de 2023. De la prueba se retiran los certificados con referencias catastrales ya vistas en el período anterior. Los valores faltantes numéricos se completan con la mediana del conjunto de entrenamiento.

## Resultados

Las tres estrategias se comparan con el mismo presupuesto de **2.715 visitas** en la prueba histórica de 2023.

| Estrategia | Casos F/G encontrados | Casos F/G entre los seleccionados | Cobertura del total F/G |
|---|---:|---:|---:|
| Selección al azar (valor esperado) | 626 | 23,1 % | 20,0 % |
| Visitar primero las viviendas más antiguas | 999 | 36,8 % | 31,9 % |
| Árbol de decisión | **1.214** | **44,7 %** | **38,8 %** |

El árbol identificó **215 casos F/G adicionales** frente a la regla de antigüedad, aproximadamente **8 más por cada 100 visitas**. El **ROC AUC fue 0,720**, lo que indica una capacidad moderada para ordenar los casos F/G por encima del resto.

La evaluación se hizo con certificados históricos. En una cartera nueva, el puntaje sirve para ordenar visitas y la calificación se confirma con la evaluación técnica.

## Cómo ejecutar el proyecto

1. Coloca `archive.zip` en la misma carpeta que [ML_Basico_Eficiencia_Energetica_Aragon.ipynb](ML_Basico_Eficiencia_Energetica_Aragon.ipynb).
2. Si vas a usar Jupyter en tu equipo, instala las dependencias y ábrelo:

   ```bash
   python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
   python -m jupyterlab
   ```

3. Abre el notebook y ejecuta todas las celdas en orden. Si usas Google Colab, abre el archivo `.ipynb`, sube `archive.zip` al panel **Archivos** de la sesión y ejecuta todas las celdas.

El notebook guarda los resultados de la ejecución e incluye un ejemplo con dos viviendas ficticias para mostrar cómo se construye el orden de visitas.
