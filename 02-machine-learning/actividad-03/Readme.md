# Actividad 3: Resolución de un problema de clasificación

Asignatura *Técnicas Multivariantes y Machine Learning*.

## Objetivo
Predecir el fármaco más adecuado para un paciente (5 clases: drugA, drugB, drugC, drugX y drugY) a partir de su edad, sexo, presión arterial, colesterol y ratio sodio/potasio en sangre. Dataset de 200 pacientes (`../datasets/act3_drugs.xlsx`).

## Desarrollo
1. **Análisis exploratorio**: distribución de las variables, balance de clases y gráficos de dispersión por pares coloreados por fármaco.
2. **Preprocesado**: codificación ordinal de la presión arterial y el colesterol, y *one-hot* del sexo. Partición entrenamiento/test 75/25.
3. **Árboles de decisión** con distintas restricciones y comparación de su precisión y sobreajuste.
4. **Métodos de ensamble**: Bagging, Pasting, Random Forest y Gradient Boosting.
5. **Ajuste de hiperparámetros** de Gradient Boosting (*learning rate* y profundidad) e importancia de las variables.

## Ficheros
- `Act_3.ipynb`: notebook con todo el análisis.
- `actividad_3_informe.pdf`: informe con la discusión de resultados y conclusiones.