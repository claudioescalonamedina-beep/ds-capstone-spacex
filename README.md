# Predicción del éxito de aterrizaje del primer escalón del Falcon 9 de SpaceX

Repositorio del proyecto final (*Capstone*) de Ciencia de Datos enfocado en estimar si el primer escalón del cohete Falcon 9 aterrizará con éxito tras un lanzamiento.

## Enlace del repositorio
https://github.com/claudioescalonamedina-beep/ds-capstone-spacex

## Contenido incluido
* `01-spacex-api.ipynb`: Recopilación y estructuración de datos de lanzamientos de Falcon 9.
* `03-data-wrangling.ipynb`: Limpieza de datos, imputación de valores faltantes y construcción de la variable binaria `Class` (0/1).
* `04-eda-sql.ipynb`: Consultas SQL sobre `Spacex.csv` (`SPACEXTBL`) para analizar sitios, cargas útiles, aterrizajes y tendencias temporales.
* `05-eda-dataviz.ipynb`: Análisis exploratorio visual con gráficos de dispersión, barras y evolución anual.
* `08-machine-learning.ipynb`: Entrenamiento, validación cruzada (`GridSearchCV`) y evaluación de Regresión Logística, SVM, Árbol de Decisión y KNN (~83.33 % de exactitud en prueba).
* `dataset_part_1.csv`, `dataset_part_2.csv`, `Spacex.csv`: Conjuntos de datos del proyecto.
