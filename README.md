# ⚽ Proyecto Integrador: Predicción de Partidos de la Copa del Mundo (1930-2022)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completado-green)

## 📖 Descripción

Este proyecto fue desarrollado para la asignatura de **Machine Learning e Inferencia Bayesiana** del _Centro Universitario de Guadalajara_.

El objetivo principal es analizar el historial de partidos de la Copa del Mundo de la FIFA (desde 1930 hasta 2022) para entrenar modelos de aprendizaje supervisado capaces de predecir el resultado de un partido: **Victoria Local (1)**, **Empate (0)** o **Victoria Visitante (-1)**.

Además, se integra un análisis no supervisado (Clustering) para encontrar patrones de comportamiento entre los distintos encuentros a lo largo de la historia.

## 👥 Integrantes del Equipo

- **Briseño Esparza Paloma Astrid**
- **López Martin Víctor Hugo**
- **Medrano González Christopher Josué**
- **Morales Cortes Miguel Isay**

**Profesor:** Iván A. Toledano Juárez

## 🚀 Contenido del Repositorio

- **`PROYECTO INTEGRADOR-.ipynb`**: Notebook principal que contiene todo el flujo de trabajo: limpieza, análisis exploratorio, entrenamiento de modelos y evaluación.
- **`matches_1930_2022.csv`**: Dataset base con información histórica de los partidos (necesario para ejecutar el código).

## ⚙️ Metodología

El flujo de trabajo seguido en el proyecto incluye:

1.  **Limpieza de Datos:** Eliminación de columnas que causan _data leakage_ (como los marcadores finales) para asegurar predicciones realistas _pre-partido_.
2.  **Ingeniería de Características:**
    - Variables predictoras: `home_team`, `away_team`, `Host`, `Venue`, `Round`, `Year`.
    - Transformación: `OneHotEncoder` para categóricas y `StandardScaler` para numéricas.
3.  **Aprendizaje Supervisado:** Comparación de 5 modelos de clasificación.
4.  **Aprendizaje No Supervisado:** Reducción de dimensionalidad con **PCA** y segmentación con **K-Means** y **Clustering Jerárquico**.

## 📊 Resultados de Modelos

Se evaluó el rendimiento utilizando métricas de **Accuracy** y **AUC (Macro)** en el conjunto de prueba:

| Modelo                  | Accuracy | AUC Macro | Conclusión                                |
| :---------------------- | :------: | :-------: | :---------------------------------------- |
| **Regresión Logística** | **0.57** | **0.65**  | **Mejor Modelo Global**                   |
| SVM (RBF Kernel)        |   0.56   |   0.65    | Muy competitivo, bueno detectando locales |
| Random Forest           |   0.52   |   0.62    | Ligero sobreajuste                        |
| KNN                     |   0.48   |   0.60    | Rendimiento intermedio                    |
| Árbol de Decisión       |   0.47   |   0.56    | Modelo base más débil                     |

> **Hallazgo:** La predicción de empates resultó ser el mayor desafío para todos los modelos debido al desbalance de clases natural en el fútbol.

## 🔍 Análisis de Clustering (No Supervisado)

- **Reducción de Dimensiones:** Se utilizó PCA para visualizar los datos en 2D.
- **K-Means:** El método del codo sugirió un **k óptimo de 3 clusters**.
- **Validación:** Se obtuvo un _Silhouette Score_ cercano a **0.51**, lo que indica una estructura de grupos moderadamente definida.

## 📦 Requisitos

Para ejecutar este proyecto localmente, necesitas las siguientes librerías de Python:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
