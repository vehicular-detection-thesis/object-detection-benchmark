# Detección Vehicular en Tiempo Real usando Deep Learning

## Descripción General

Este repositorio respalda un proyecto de tesis enfocado en el benchmarking comparativo de modelos de detección de objetos aplicados a vigilancia vehicular, con énfasis en la clasificación de vehículos de **carga** versus **no carga** en un carril dedicado.

La branch actual está organizada alrededor de:

- notebooks de preprocessing
- notebooks limpios de experimentación
- resultados exportados de entrenamiento
- artefactos de inferencia del enfoque final seleccionado

## Modelos Comparados

- **YOLOv8**
- **Faster R-CNN** usando Detectron2
- **RT-DETR**

## Objetivo Principal

Comparar distintos paradigmas de detección bajo el mismo problema de monitoreo vehicular e identificar el mejor balance entre:

- exactitud de detección
- precision y recall
- mean average precision
- velocidad de inferencia / viabilidad en tiempo real

## Metodología

### 1. Preparación del Dataset

El dataset de trabajo se construye a partir de:

- fuentes públicas
- imágenes de tráfico recolectadas de forma propia

Las tareas de preprocessing incluyen:

- conversión de XML/VOC a YOLO
- remapeo de clases
- organización del dataset y creación de splits
- revisión de distribución de clases

Los datos crudos y de trabajo se almacenan en Google Drive, mientras que este repositorio conserva notebooks, configuraciones y artefactos derivados.

### 2. Benchmarking de Modelos

Cada familia de modelos se entrena y evalúa mediante notebooks específicos almacenados en `notebooks/`.

Actualmente la branch incluye notebooks limpios para:

- YOLOv8
- RT-DETR
- Faster R-CNN baseline
- Faster R-CNN advanced

### 3. Selección del Modelo

De acuerdo con el resumen actual de la tesis:

> **YOLOv8 fue seleccionado como el mejor modelo general**, al ofrecer el mejor equilibrio entre precisión y desempeño en tiempo real.

### 4. Sistema Práctico

Luego de seleccionar el modelo, se implementó un flujo de monitoreo por carriles usando zonas poligonales fijas sobre video.

Los outputs derivados, como frames anotados y logs de detección, ahora se agrupan bajo `artifacts/`.

## Hallazgos Principales

- YOLOv8 obtuvo el mejor balance entre precisión y latencia
- Faster R-CNN fue competitivo en accuracy, pero más lento para despliegue en tiempo real
- RT-DETR fue prometedor, pero menos eficiente que YOLOv8 en este caso de uso

## Limitaciones

- el monitoreo por carriles depende de polígonos fijos
- la estabilidad de la cámara es importante; rotaciones o desplazamientos afectan el desempeño
- la generalización puede variar según iluminación, perspectiva y condiciones de escena

## Trabajo Futuro

- estimación dinámica de carriles en lugar de polígonos fijos
- integración de tracking de objetos, por ejemplo con DeepSORT
- modularización futura de lógica repetida fuera de notebooks, si el proyecto evoluciona hacia una estructura más orientada a código
- mejor manejo de configuración mediante archivos dedicados en `configs/`
- extensión a versiones más nuevas de YOLO u otros modelos híbridos

## Reproducibilidad

La branch está alineada actualmente con la siguiente estructura de alto nivel:

- `preprocessing/` para preparación del dataset
- `notebooks/` para experimentos
- `configs/` para archivos de configuración reutilizables
- `results/` para salidas exportadas de entrenamiento y validación
- `artifacts/` para outputs de inferencia del sistema final
- `docs/` para documentación técnica y contexto de tesis

## Referencia de Datos

El almacenamiento principal del dataset referenciado por el proyecto se encuentra en:

- <https://drive.google.com/drive/folders/1tNCsP66nMceiMuKkGmakztsKvFeVhfAJ?usp=drive_link>

## Nota sobre la Branch Actual

Esta branch sigue siendo principalmente notebook-first. La siguiente evolución natural es ordenar mejor configuraciones, documentación y resultados, sin perder la trazabilidad y claridad experimental de los notebooks.
