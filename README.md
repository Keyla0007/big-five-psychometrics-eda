# big-five-psychometrics-eda
Análisis psicométrico, limpieza de datos conductuales y validación (Alfa de Cronbach) del test Big Five en Python.

# Análisis Psicométrico y EDA del Factor Extraversión (Big Five)

## Objetivo
Implementar un pipeline reproducible en Python para la limpieza de datos conductuales, detección de respuestas descuidadas (*straight-lining*), recodificación de ítems inversos y validación de fiabilidad mediante Alfa de Cronbach.

## Metodología
1. **Control de Calidad:** Eliminación de valores nulos y participantes con varianza cero en sus respuestas.
2. **Transformación Psicométrica:** Inversión de ítems negativos (escala Likert 1-5).
3. **Validación:** Cálculo de consistencia interna con `pingouin`.

## Resultados
![Matriz de Correlación](reports/figures/correlation_matrix.png)
