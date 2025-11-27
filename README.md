# ⚽ Predicción de Resultados de la Copa del Mundo FIFA (1930-2022)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Terminado-green)

## 📋 Descripción del Proyecto

Este es el **Proyecto Integrador** para la materia de _Machine Learning e Inferencia Bayesiana_ del **Centro Universitario de Guadalajara**.

El objetivo principal es analizar datos históricos de los partidos de la Copa del Mundo de la FIFA (1930–2022) para desarrollar modelos de Machine Learning capaces de predecir el resultado de un encuentro (**Victoria Local**, **Empate**, **Victoria Visitante**).

Se implementó un enfoque riguroso para evitar la fuga de datos (data leakage), utilizando únicamente variables disponibles antes del inicio del partido. Además, se exploraron técnicas de aprendizaje no supervisado para encontrar patrones ocultos en los encuentros.

## 📂 Contenido del Repositorio

- **`PROYECTO_INTEGRADOR_.ipynb`**: Notebook principal con todo el código de limpieza, análisis y modelado.
- **`matches_1930_2022.csv`**: Dataset utilizado (asegúrate de tener este archivo o el link a Kaggle).

## 🛠️ Tecnologías Utilizadas

- **Lenguaje:** Python
- **Manipulación de Datos:** Pandas, Numpy
- **Visualización:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (Pipeline, Preprocessing, Metrics)

## ⚙️ Metodología

1.  **Limpieza de Datos:** Tratamiento de valores nulos y eliminación de columnas que contenían el marcador final para evitar _leakage_.
2.  **Ingeniería de Características:** Selección de variables predictoras (`home_team`, `away_team`, `Host`, `Venue`, `Round`, `Year`) y codificación (OneHotEncoder).
3.  **Modelado Supervisado:** Entrenamiento y comparación de 5 algoritmos de clasificación multiclase.
4.  **Modelado No Supervisado:** Reducción de dimensionalidad con **PCA** y segmentación de partidos usando **K-Means** y **Clustering Jerárquico**.

## 📊 Comparativa de Modelos (Resultados)

Se evaluaron los modelos utilizando métricas de Accuracy y AUC (Area Under Curve).

| Modelo                  | Accuracy | AUC Macro | Observación                 |
| :---------------------- | :------: | :-------: | :-------------------------- |
| **Regresión Logística** | **0.57** | **0.65**  | **Mejor desempeño general** |
| SVM (Kernel RBF)        |   0.56   |   0.65    | Muy competitivo y estable   |
| Random Forest           |   0.52   |   0.62    | Tiende al sobreajuste       |
| KNN                     |   0.48   |   0.60    | Rendimiento intermedio      |
| Árbol de Decisión       |   0.47   |   0.56    | Rendimiento más bajo        |

> **Conclusión:** Los modelos lineales y de margen (Regresión Logística y SVM) superaron a los basados en árboles para este dataset específico. La predicción de "Empates" resultó ser el mayor desafío para todos los algoritmos.

## 🔍 Análisis de Clustering

Se aplicó aprendizaje no supervisado para agrupar partidos por similitud de características:

- **Técnica:** PCA (2 componentes) + K-Means.
- **Resultado:** El método del codo sugirió **k=3 clusters** óptimos.
- **Métrica:** Silhouette Score de ~0.50, indicando una estructura moderada en los datos.

## 👥 Autores

- **Briseño Esparza Paloma Astrid**
- **López Martin Víctor Hugo**
- **Medrano González Christopher Josué**
- **Morales Cortes Miguel Isay**

---

_Este proyecto fue desarrollado con fines académicos para demostrar competencias en el ciclo completo de un proyecto de Ciencia de Datos._
