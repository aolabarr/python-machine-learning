# Actividad 2: Resolución de un problema de regresión

Asignatura *Técnicas Multivariantes y Machine Learning*.

## Objetivo
Aplicar y comparar distintos métodos de regresión sobre un dataset sintético generado con `make_regression` de scikit-learn: 220 muestras, 21 variables predictoras (de las que 14 son informativas) y ruido gaussiano.

## Desarrollo
1. **Generación del dataset** a partir de una semilla fija (`dataset_creator.py` es el generador original de la asignatura; el notebook reproduce su lógica).
2. **Análisis exploratorio**: estadísticos, histogramas, correlaciones y VIF. No hay valores faltantes ni multicolinealidad.
3. **Regresión lineal simple** de la salida frente a cada predictor, con análisis de residuos (Q-Q, normalidad y homocedasticidad).
4. **Regresión lineal múltiple (OLS)** con *statsmodels* y **selección de variables stepwise** hacia atrás por p-valor.
5. **Regresiones penalizadas**: Ridge, LASSO y Red Elástica, ajustando el parámetro de regularización.
6. **Validación** con partición entrenamiento/test (200/20).

## Ficheros
- `Act_2.ipynb`: notebook con todo el análisis.
- `actividad_2_informe.pdf`: informe con la discusión de resultados y conclusiones.
- `dataset_creator.py`: generador de datos sintéticos proporcionado por la asignatura.