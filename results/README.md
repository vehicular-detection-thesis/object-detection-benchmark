# results

Resultados exportados de entrenamiento y validacion.

Estructura actual:

- `results/faster_rcnn/`: salidas y archivos derivados de Faster R-CNN
- `results/yolo/`: salidas de YOLOv8
- `results/rt-detr/`: salidas de RT-DETR

Tipicamente aqui viven:

- `args.yaml`
- `results.csv`
- curvas PR/F1/P/R
- matrices de confusion
- batch previews
- checkpoints `best.pt` y `last.pt`

Estos archivos son artefactos de experimentacion, no configuraciones fuente.
