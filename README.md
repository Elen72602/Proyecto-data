# Priorización de clientes para reactivación en comercio electrónico

**Pregunta de negocio.** Si el equipo comercial puede contactar al 20 % de los clientes inactivos elegibles, ¿el historial de compra ayuda a priorizar a quienes volverán a comprar dentro de 30 días?

## Resultados

En noviembre de 2011 la red, elegida en la validación de octubre, concentró **204 recompras observadas en 369 cupos**. La regla de recencia concentró 159 y el árbol alcanzó 205. El experimento evalúa el orden de los clientes con sus compras posteriores. Medir el efecto del contacto requeriría un grupo de control.

| Estrategia | Recompras en 369 cupos | Precisión al cupo | Cobertura | ROC AUC |
|---|---:|---:|---:|---:|
| Regla de recencia | 159 | 43,1 % | 26,1 % | 0,610 |
| Árbol de decisión | 205 | 55,6 % | 33,6 % | 0,661 |
| Red neuronal | 204 | 55,3 % | 33,4 % | 0,660 |

Una selección aleatoria tendría una precisión esperada de 33,0 %, igual a la tasa de recompra entre los clientes elegibles.

## Cómo ejecutarlo

1. Descomprime el paquete y abre la carpeta del proyecto en JupyterLab o VS Code. El entorno probado usa Python 3.12.16.
2. Instala las dependencias con `python -m pip install -r requirements.txt` y ejecuta [Online_Retail_FAIR.ipynb](Online_Retail_FAIR.ipynb) en orden.
3. En Colab, sube el notebook y ejecuta todo. La primera celda descarga el archivo de Kaggle por API si falta. Si la descarga falla, crea `datos/` en el panel Archivos y sube el ZIP de datos incluido.
4. Los resultados se guardan en `resultados/`. El PDF y el PowerPoint acompañan la exposición.

## Método

La unidad original es una línea de factura. El modelo usa una fila por cliente y fecha de corte. Un cliente es elegible si compró dentro de los 180 días históricos y lleva al menos 30 días sin comprar. Se usan recencia, frecuencia de facturas, monto bruto y ticket medio. El objetivo es registrar una compra válida en los siguientes 30 días.

Junio a septiembre entrenan los dos modelos. Octubre decide la estrategia por precisión al cupo. Se reentrenan ambos modelos con junio a octubre y se prueba noviembre. La semilla para desempates es 42.

## Datos FAIR y citación

El identificador de Kaggle y el DOI de UCI localizan la fuente. La copia local y el API permiten el acceso. Los datos y el diccionario usan CSV, los metadatos usan JSON y se registran la licencia, la huella SHA-256 y las dependencias.

Crédito de datos: Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. [DOI 10.24432/C5BW33](https://doi.org/10.24432/C5BW33) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Distribución en Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data). Los CSV coinciden tras aplicar la codificación correspondiente a cada copia.

Para archivar el proyecto, completa la autoría en `CITATION.cff.ejemplo` y guarda el archivo como `CITATION.cff`. Define la licencia del código con su titular. Sube la carpeta a GitHub, activa Zenodo y publica el release `v1.0.0`. Añade el DOI que emita Zenodo para esa versión. [Guía de Zenodo](https://help.zenodo.org/docs/vcs/enable-repository/)
