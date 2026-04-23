# WGAN Anime Face Generation

Implementación y entrenamiento de una Wasserstein GAN (WGAN) 
para generación sintética de rostros animados, desarrollado 
como proyecto del curso Computación Gráfica (UNI, 2024).

## Dataset
- Imágenes de rostros anime obtenidas desde Google Drive
- Preprocesamiento: redimensionamiento, normalización con PIL y NumPy

## Arquitectura
- **Generador:** capas convolucionales transpuestas + batch normalization
- **Discriminador (Crítico):** capas convolucionales + batch normalization
- **Función de pérdida:** Wasserstein loss para entrenamiento estable

## Pipeline
- Carga y preprocesamiento del dataset desde Google Drive
- Definición de arquitecturas generador y discriminador con Keras
- Entrenamiento con pérdida de Wasserstein en entorno GPU (Google Colab)
- Visualización de imágenes generadas por época

## Tecnologías
TensorFlow · Keras · NumPy · PIL · Matplotlib · Google Colab
