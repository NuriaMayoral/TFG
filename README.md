# TFG NÚRIA MAYORAL PALLARÉS

# Detección de Cáncer de Mama mediante Deep Learning y Termografía Infrarroja

Repositorio asociado al Trabajo de Fin de Grado centrado en la aplicación de técnicas de Deep Learning sobre imágenes termográficas mamarias para la clasificación de lesiones benignas y malignas.

## Descripción del proyecto

Este proyecto explora el uso de arquitecturas avanzadas de Deep Learning aplicadas a imágenes de termografía infrarroja de mama. El objetivo principal es evaluar el potencial diagnóstico de distintos modelos de clasificación entrenados sobre imágenes térmicas reales y sintéticas.

El trabajo incluye:

* Preprocesamiento completo de imágenes termográficas.
* Extracción de regiones de interés (ROI).
* Generación de imágenes sintéticas mediante SNGAN.
* Evaluación de diferentes arquitecturas de Deep Learning.
* Comparativa entre escenarios con, sin aumento sintético y ratio 1:1.
* Validación mediante K-Fold estratificado y test ciego final.

## Modelos evaluados

Las arquitecturas analizadas durante el desarrollo del proyecto fueron:

* EfficientNetV2 (CNN)
* Vision Transformer (ViT)
* MambaOut

Se crearon imágenes sintéticas para balancear el conjunto de datos original con:

* SNGAN

## Dataset utilizado

El proyecto emplea el dataset:

**Breast Thermography Dataset (Mendeley Data)**

Incluye imágenes termográficas mamarias utilizadas para clasificación binaria:

* Benigno
* Maligno

## Pipeline general

El flujo general seguido en el proyecto fue:

1. Carga de imágenes termográficas.
2. Conversión y normalización térmica.
3. Segmentación de la región mamaria.
4. Aplicación de padding y redimensionado.
5. Conversión mediante mapa de color Inferno.
6. Entrenamiento de modelos de clasificación.
7. Generación sintética con SNGAN.
8. Evaluación modelos en 3 escenarios y análisis resultados.

## Tecnologías utilizadas

* Python
* PyTorch
* timm
* NumPy
* Pandas
* OpenCV
* Matplotlib
* Scikit-learn

## Entorno de entrenamiento

El entrenamiento de los modelos se realizó en:

* Clúster de computación de alto rendimiento.
* Google Colab Enterprise con GPUs NVIDIA T4 y L4.

## Estructura del repositorio

```text
TFG/
│
├── CNN/
├── ViT/
├── Mamba/
├── SNGAN/
├── Preprocesamiento/
├── README.md
```

## Metodología experimental

El proyecto sigue una metodología iterativa basada en prototipado evolutivo. Cada arquitectura fue evaluada bajo distintos escenarios:

* Solo imágenes reales.
* Dataset ampliado con SNGAN completo.
* Ratio sintético 1:1.

La evaluación se realizó mediante:

* Validación cruzada estratificada de 5 particiones.
* Hold-out final ciego del 20%.
* Métricas de Accuracy, Recall, F1-score y AUC-ROC.


## Autoría y desarrollo

El desarrollo del proyecto, diseño experimental y adaptación de modelos fueron realizados por la autora del TFG.

Parte del código se apoyó en implementaciones propias, adaptación de repositorios de código abierto y asistencia puntual de herramientas de inteligencia artificial para tareas de depuración, revisión y optimización del código.

## Trabajo académico

Este repositorio forma parte del Trabajo de Fin de Grado relacionado con aplicaciones de inteligencia artificial en imagen médica y diagnóstico asistido por computador.

## Licencia

Repositorio de uso académico y educativo.
