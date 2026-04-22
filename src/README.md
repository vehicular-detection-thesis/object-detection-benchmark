# src

Esta carpeta queda preparada para migrar la lógica que hoy vive en notebooks hacia módulos `.py`.

Propuesta de uso:

- `src/preprocessing/`: conversión de datasets, remapeo de clases, split y validaciones.
- `src/models/`: funciones auxiliares para entrenamiento e inferencia de YOLOv8, Faster R-CNN y RT-DETR.
- `src/evaluation/`: métricas, conteos, exportación de resultados y benchmarking.
- `src/utils/`: rutas, constantes, helpers de archivos y utilidades compartidas.

La idea no es reescribir todo ahora, sino dejar un destino claro para extraer funciones desde los notebooks cuando toque.

