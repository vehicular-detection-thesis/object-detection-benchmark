# Real-Time Vehicle Detection Benchmark

Repositorio de tesis para comparar modelos de deteccion de vehiculos en vigilancia de trafico, con foco en clasificacion de `carga` vs `no_carga` y monitoreo por carriles.

## Alcance

Este repo conserva principalmente:

- notebooks de preprocessing
- notebooks limpios de benchmarking
- resultados exportados de entrenamiento y validacion
- artefactos de inferencia del sistema final

## Modelos Comparados

- YOLOv8
- Faster R-CNN con Detectron2
- RT-DETR

Segun el contexto actual de la tesis, YOLOv8 fue el modelo seleccionado por su mejor balance entre accuracy y latencia.

## Ubicación de la Data

La data principal no esta versionada en este repositorio. Se encuentra en Google Drive:

- <https://drive.google.com/drive/folders/1tNCsP66nMceiMuKkGmakztsKvFeVhfAJ?usp=drive_link>

En este repositorio solo se guardan referencias, configuraciones y artefactos derivados.

## Política de Pesos

Los weights (pesos) , checkpoints (puntos de control) y modelos finales no se subirán al repositorio por temas de espacio.

Eso incluye especialmente archivos como:

- `best.pt`
- `last.pt`
- `model_final.pth`

En esta branch se prioriza versionar:

- notebooks
- configuraciones
- métricas exportadas
- curvas y matrices relevantes
- artefactos ligeros de inferencia

## Estructura Actual

```text
.
├── artifacts/
│   └── lane_monitoring/
├── configs/
│   └── data.yaml
├── notebooks/
│   ├── YOLO_v8_model_clean.ipynb
│   ├── RT_DETR_model_clean.ipynb
│   ├── Fast_RCNN_baseline_clean.ipynb
│   └── Fast_RCNN_advanced_clean.ipynb
├── preprocessing/
│   ├── 01_VeRi_XML_to_YOLO.ipynb
│   ├── 02_Remap_YOLO_Class_IDs.ipynb
│   ├── 03_Organize_And_Split_Dataset.ipynb
│   └── 04_Count_YOLO_Classes.ipynb
├── results/
│   ├── faster_rcnn/
│   ├── yolo/
│   └── rt-detr/
├── docs/
├── README.md
├── SETUP.md
├── requirements.txt
└── ...
```

## Orden Recomendado de Notebooks

Preprocessing:

1. `preprocessing/01_VeRi_XML_to_YOLO.ipynb`
2. `preprocessing/02_Remap_YOLO_Class_IDs.ipynb`
3. `preprocessing/03_Organize_And_Split_Dataset.ipynb`
4. `preprocessing/04_Count_YOLO_Classes.ipynb`

Experimentos del modelo:

1. `notebooks/YOLO_v8_model_clean.ipynb`
2. `notebooks/RT_DETR_model_clean.ipynb`
3. `notebooks/Fast_RCNN_baseline_clean.ipynb`
4. `notebooks/Fast_RCNN_advanced_clean.ipynb`

## Propósito de la Carpeta

- `preprocessing/`: preparacion del dataset y control de clases
- `notebooks/`: experimentos y benchmarking por familia de modelo
- `configs/`: configuraciones compartidas, como rutas de dataset
- `results/`: salidas de entrenamiento y validacion exportadas por frameworks
- `artifacts/`: archivos derivados del sistema final, por ejemplo logs y frames anotados
- `docs/`: documentacion extendida de tesis y guias tecnicas

## Notas de Reproducibilidad

- El entorno objetivo mas estable para esta branch es Python `3.10.x`
- Para Detectron2, revisa [SETUP.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/SETUP.md:1)
- `configs/data.yaml` asume rutas en Google Drive y puede requerir ajuste segun tu entorno

## Documentación

La documentación extendida vive en `docs/`.

- [docs/README.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/docs/README.md:1)
- [docs/thesis_context.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/docs/thesis_context.md:1)
- [docs/notebooks_technical_guide.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/docs/notebooks_technical_guide.md:1)

En `docs/notebooks_technical_guide.md` puedes encontrar:

- qué hace cada notebook principal
- el flujo recomendado para ejecutarlos
- notas prácticas para correrlos en Colab Pro
- recomendaciones de uso de GPU entre NVIDIA A100 y NVIDIA L4
- contexto técnico tomado de outputs reales de notebooks históricos

## Resultado de Demo

El sistema final de monitoreo por carriles también tiene artefactos de salida asociados:

- log de detecciones: [artifacts/lane_monitoring/detection_log.csv](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/artifacts/lane_monitoring/detection_log.csv:1)
- video demo del sistema: <https://drive.google.com/file/d/1eup-ZbTosng1UAlA1uPWSruP2BqwRONX/view?usp=drive_link>
