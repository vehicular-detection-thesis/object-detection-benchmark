# Guía Técnica de Notebooks

Este documento resume qué hace cada notebook principal del proyecto, en qué orden conviene ejecutarlos y qué consideraciones prácticas aplicar al correrlos en **Google Colab Pro** con GPU **NVIDIA A100** o **NVIDIA L4**.

La idea es que esta guía funcione como documentación operativa del repositorio, separada del contexto académico de la tesis.

## 1. Vista General del Flujo

El flujo técnico recomendado de esta branch es:

1. preparar etiquetas y formato de datos
2. remapear clases si hace falta
3. consolidar imágenes y labels
4. crear splits `train`, `test` y `validation`
5. verificar conteos de clases
6. entrenar y evaluar modelos
7. correr la inferencia con carriles sobre el modelo final

En el repositorio actual eso se traduce en:

### Preprocessing

1. `preprocessing/01_VeRi_XML_to_YOLO.ipynb`
2. `preprocessing/02_Remap_YOLO_Class_IDs.ipynb`
3. `preprocessing/03_Organize_And_Split_Dataset.ipynb`
4. `preprocessing/04_Count_YOLO_Classes.ipynb`

### Benchmarking de modelos

1. `notebooks/YOLO_v8_model_clean.ipynb`
2. `notebooks/RT_DETR_model_clean.ipynb`
3. `notebooks/Fast_RCNN_baseline_clean.ipynb`
4. `notebooks/Fast_RCNN_advanced_clean.ipynb`

## 2. Notebooks de Preprocessing

### `01_VeRi_XML_to_YOLO.ipynb`

Propósito:

- convertir anotaciones desde VOC/XML hacia formato YOLO
- generar un `.txt` por imagen
- dejar una base compatible con el resto del pipeline

Cuándo usarlo:

- cuando el dataset de entrada está anotado en XML
- cuando todavía no existen labels YOLO por imagen

Salida esperada:

- archivos `.txt` en formato YOLO

### `02_Remap_YOLO_Class_IDs.ipynb`

Propósito:

- reindexar clases ya existentes en labels YOLO

Ejemplo de uso:

- `15 -> 0`
- `16 -> 1`

Cuándo usarlo:

- cuando distintas fuentes usan IDs de clase diferentes
- cuando quieres unificar el dataset final en `no_carga` y `carga`

### `03_Organize_And_Split_Dataset.ipynb`

Propósito:

- consolidar imágenes y labels desde múltiples carpetas
- convertir `.PNG` a `.jpg` si hace falta
- generar los splits de `train`, `test` y `validation`

Cuándo usarlo:

- después de tener labels YOLO consistentes
- antes de entrenar cualquiera de los modelos

Salida esperada:

- estructura de dataset final con splits

### `04_Count_YOLO_Classes.ipynb`

Propósito:

- contar instancias por clase
- contar imágenes por split usando los `.txt`
- validar balance y cobertura de clases

Cuándo usarlo:

- después del split
- antes de lanzar experimentos largos

## 3. Notebooks de Modelos

## YOLOv8

### Notebook limpio

- `notebooks/YOLO_v8_model_clean.ipynb`

### Notebook original de referencia

- `Colab Notebooks/Models/Testing/YOLO v8_model_W&B.ipynb`

### Qué hace

El notebook original combina:

- instalación de dependencias
- entrenamiento o reanudación de entrenamiento
- validación sobre `data.yaml`
- cálculo de FLOPs
- inferencia sobre video con carriles usando `supervision`
- exportación de logs de detección por carril

### Flujo lógico

1. montar Google Drive
2. instalar `ultralytics`
3. cargar o reanudar pesos (`last.pt` o entrenamiento base)
4. validar con `model.val(...)`
5. estimar FLOPs
6. instalar `supervision`
7. correr inferencia por carriles en video
8. guardar un CSV de detecciones

### Observaciones del notebook original

Se detectaron estas características al revisar el notebook fuente:

- instalación redundante de `wandb`
- instalación innecesaria de `detectron2` para el flujo principal de YOLO
- presencia de secciones de borrador para lane detection
- `supervision==0.2.0`
- uso de `data.yaml`

### Evidencia de outputs guardados

En ejecuciones históricas del notebook aparecen salidas como:

- `Ultralytics YOLOv8.2.48 ... Python-3.10.12 torch-2.3.0+cu121 CUDA:0 (NVIDIA L4, 22700MiB)`
- `Ultralytics YOLOv8.2.83 ... Python-3.10.12 torch-2.4.0+cu121 CUDA:0 (NVIDIA L4, 22700MiB)`
- también existe una corrida vieja en `Tesla T4` con `Python-3.12.13 torch-2.10.0+cu128`

Interpretación práctica:

- el flujo de trabajo más consistente guardado en esta tesis parece haber corrido con **Python 3.10.12** y **NVIDIA L4**
- para reproducibilidad conviene no mezclar entornos recientes de Ultralytics/Torch si no es necesario

## RT-DETR

### Notebook limpio

- `notebooks/RT_DETR_model_clean.ipynb`

### Notebook original de referencia

- `Colab Notebooks/Models/Testing/RT-DETR_model_W&B.ipynb`

### Qué hace

El notebook original combina:

- instalación de dependencias
- entrenamiento o reanudación con `RTDETR`
- validación sobre `data.yaml`
- cálculo de FLOPs
- una sección de inferencia con carriles
- varios borradores de detección automática de carriles

### Flujo lógico

1. montar Google Drive
2. instalar `ultralytics`
3. cargar pesos base `rtdetr-l.pt` o reanudar `last.pt`
4. entrenar o reanudar entrenamiento
5. validar con `model.val(...)`
6. estimar FLOPs
7. correr inferencia

### Observaciones del notebook original

- `wandb` aparece instalado pero no usado de forma consistente
- `detectron2` está instalado aunque no es necesario para RT-DETR
- la parte de carriles incluía código mezclado con YOLO y pruebas exploratorias
- el notebook limpio corrige eso y deja un flujo más claro

### Evidencia de outputs guardados

Se observaron salidas como:

- `torch: 2.4 ; cuda: cu121`
- `detectron2: 0.6`
- `Ultralytics YOLOv8.2.83 ... Python-3.10.12 torch-2.4.0+cu121 CUDA:0 (NVIDIA L4, 22700MiB)`
- `Setup complete ✅ (12 CPUs, 53.0 GB RAM, 32.6/201.2 GB disk)`

Interpretación práctica:

- RT-DETR también fue ejecutado de forma estable en **NVIDIA L4**
- por consumo y complejidad, si tienes acceso a **A100**, es razonable preferirla para entrenamientos largos o pruebas más pesadas

## Faster R-CNN

### Notebooks limpios

- `notebooks/Fast_RCNN_baseline_clean.ipynb`
- `notebooks/Fast_RCNN_advanced_clean.ipynb`

### Notebook original de referencia

- `Colab Notebooks/Models/Testing/Fast_RCNN_model.ipynb`

### Qué hace

El notebook original de Faster R-CNN es el más largo y más analítico. Incluye:

- instalación de `detectron2`
- conversión de labels YOLO a estructura en memoria compatible con Detectron2
- registro de datasets
- entrenamiento
- checkpoints intermedios
- selección de mejor modelo
- evaluación avanzada
- análisis con `pycocotools`
- inferencia y postproceso en video

### Diferencia entre baseline y advanced

`Fast_RCNN_baseline_clean.ipynb`:

- flujo simple
- `DefaultTrainer`
- train + validation
- evaluación básica

`Fast_RCNN_advanced_clean.ipynb`:

- flujo extendido
- `BestCheckpointTrainer`
- evaluación periódica
- guardado del mejor modelo
- soporte para `train`, `validation` y `test`

### Evidencia de outputs guardados

En el notebook original se observan salidas como:

- `CUDA Version: 12.2`
- `torch: 2.5 ; cuda: cu121`
- `detectron2: 0.6`
- ejecución sobre `Tesla T4`

Interpretación práctica:

- Faster R-CNN probablemente se beneficia más que YOLO del acceso a una GPU más potente
- si tienes **A100**, esta familia es buena candidata para correr ahí antes que en L4

## 4. Recomendaciones de GPU en Colab Pro

Dado que cuentas con **NVIDIA A100** y **NVIDIA L4**, esta es una estrategia razonable:

### Usar L4 para

- preprocessing
- validaciones cortas
- YOLOv8
- RT-DETR en pruebas controladas
- inferencia por video con carriles

### Usar A100 para

- Faster R-CNN avanzado
- entrenamientos largos o comparativos
- RT-DETR si haces ajustes pesados o más epochs
- experimentos donde quieras reducir tiempo total de iteración

## 5. Recomendaciones de Entorno

A partir de los outputs históricos, el entorno más consistente observado en los notebooks es:

- Python `3.10.12`
- PyTorch `2.3.x` o `2.4.x`
- CUDA `12.1` o `12.2`
- `detectron2 0.6`
- `supervision 0.2.0`

Recomendación práctica:

- para reproducibilidad académica, intenta fijar una sola combinación estable por modelo en lugar de mezclar muchas versiones

## 6. Flujo Técnico Recomendado para Correr la Tesis

### Etapa A. Preparación de dataset

1. convertir XML a YOLO si aplica
2. remapear clases
3. consolidar imágenes y labels
4. crear splits
5. contar clases y revisar balance

### Etapa B. Benchmarking

1. correr YOLOv8
2. correr RT-DETR
3. correr Faster R-CNN baseline
4. correr Faster R-CNN advanced si necesitas análisis más completo

### Etapa C. Sistema final

1. elegir el mejor checkpoint
2. correr inferencia con carriles
3. guardar logs CSV y frames anotados
4. exportar o consolidar resultados en `artifacts/` y `results/`

## 7. Archivos de Soporte Clave

- `configs/data.yaml`: rutas de dataset para YOLO
- `results/yolo/...`: resultados exportados de YOLO
- `results/rt-detr/...`: resultados exportados de RT-DETR
- `results/faster_rcnn/...`: resultados exportados o tablas de Faster R-CNN
- `artifacts/lane_monitoring/detection_log.csv`: ejemplo de log final
- `artifacts/lane_monitoring/detection_with_lanes_frame.png`: ejemplo de frame anotado

## 8. Recomendaciones para la Siguiente Iteración

Para que esta guía sea todavía más útil, sería ideal agregar después:

- un `docs/results_summary.md` con tabla final de métricas
- un `docs/dataset.md` con conteos oficiales por split
- un `configs/experiments.yaml` con hiperparámetros por modelo
- una tabla estable de qué notebook se corrió en A100 y cuál en L4

## 9. Nota Final

Los notebooks originales fueron valiosos para reconstruir el flujo real, pero contienen celdas exploratorias, instalaciones repetidas y partes mezcladas. Por eso la recomendación operativa de esta branch es:

- usar `preprocessing/` para preparar datos
- usar `notebooks/` para reproducir experimentos limpios
- usar los notebooks originales solo como referencia histórica o para recuperar detalles finos de una corrida antigua
