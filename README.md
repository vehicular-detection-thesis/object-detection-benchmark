# Real-Time Vehicle Detection Benchmark

Repositorio de tesis para comparar modelos de deteccion de vehiculos en vigilancia de trafico, con foco en clasificacion de `carga` vs `no_carga` y monitoreo por carriles.

## Scope

Este repo conserva principalmente:

- notebooks de preprocessing
- notebooks limpios de benchmarking
- resultados exportados de entrenamiento y validacion
- artefactos de inferencia del sistema final
- una base minima en `src/` para migrar logica desde notebooks hacia modulos Python

## Models Compared

- YOLOv8
- Faster R-CNN con Detectron2
- RT-DETR

Segun el contexto actual de la tesis, YOLOv8 fue el modelo seleccionado por su mejor balance entre accuracy y latencia.

## Data Location

La data principal no esta versionada en este repositorio. Se encuentra en Google Drive:

- <https://drive.google.com/drive/folders/1tNCsP66nMceiMuKkGmakztsKvFeVhfAJ?usp=drive_link>

En el repo solo se guardan referencias, configuraciones y artefactos derivados.

## Current Structure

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
│   ├── yolo/
│   └── rt-detr/
├── src/
├── README.md
├── SETUP.md
├── requirements.txt
└── tesis_context.md
```

## Recommended Notebook Order

Preprocessing:

1. `preprocessing/01_VeRi_XML_to_YOLO.ipynb`
2. `preprocessing/02_Remap_YOLO_Class_IDs.ipynb`
3. `preprocessing/03_Organize_And_Split_Dataset.ipynb`
4. `preprocessing/04_Count_YOLO_Classes.ipynb`

Model experiments:

1. `notebooks/YOLO_v8_model_clean.ipynb`
2. `notebooks/RT_DETR_model_clean.ipynb`
3. `notebooks/Fast_RCNN_baseline_clean.ipynb`
4. `notebooks/Fast_RCNN_advanced_clean.ipynb`

## Folder Intent

- `preprocessing/`: preparacion del dataset y control de clases
- `notebooks/`: experimentos y benchmarking por familia de modelo
- `configs/`: configuraciones compartidas, como rutas de dataset
- `results/`: salidas de entrenamiento y validacion exportadas por frameworks
- `artifacts/`: archivos derivados del sistema final, por ejemplo logs y frames anotados
- `src/`: espacio para modularizar funciones reutilizables en el futuro

## Reproducibility Notes

- El entorno objetivo mas estable para esta branch es Python `3.10.x`
- Para Detectron2, revisa [SETUP.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/SETUP.md:1)
- `configs/data.yaml` asume rutas en Google Drive y puede requerir ajuste segun tu entorno

## Documentation

La documentacion extendida vive en `docs/`.

- [docs/README.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/docs/README.md:1)
- [docs/thesis_context.md](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/docs/thesis_context.md:1)
