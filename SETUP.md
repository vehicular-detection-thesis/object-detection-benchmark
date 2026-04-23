# Instrucciondes de Configuración

## Entorno Recomendado

- Python `3.10.x`
- `venv` local o Google Colab para ejecutar notebooks
- GPU recomendada para entrenamiento de YOLOv8, RT-DETR y Faster R-CNN

## Instalación Local en macOS

Debido a compatibilidad de `detectron2`, esta branch funciona mejor si instalas en este orden:

### 1. Crear y activar entorno virtual

```bash
python3.10 -m venv obj-detec
source obj-detec/bin/activate
```

### 2. Instalar PyTorch primero

```bash
pip install torch==2.4.0 torchvision==0.19.0
```

### 3. Instalar dependencias del repo

```bash
pip install -r requirements.txt
```

### 4. Instalar Detectron2 al final

```bash
pip install git+https://github.com/facebookresearch/detectron2.git
```

## Data y Rutas

La data principal vive en Google Drive y no en este repo:

- <https://drive.google.com/drive/folders/1tNCsP66nMceiMuKkGmakztsKvFeVhfAJ?usp=drive_link>

La configuracion YOLO actualmente versionada esta en:

- [configs/data.yaml](/Users/chperezpelaez/Documents/Github/object-detection-benchmark/configs/data.yaml:1)

Ese archivo apunta a rutas de Drive tipo:

```yaml
train: /content/drive/MyDrive/Model/data/train/images
val: /content/drive/MyDrive/Model/data/validation/images
test: /content/drive/MyDrive/Model/data/test/images
```

Si ejecutas localmente, probablemente necesitaras adaptar esas rutas.

## Guía de Ejecución

- `preprocessing/` contiene el pipeline de preparacion de datos
- `notebooks/` contiene los experimentos principales
- `results/` contiene salidas ya exportadas de algunos entrenamientos
- `artifacts/` contiene outputs del sistema final, como logs o frames anotados

## Notas de Detectron2

- `detectron2` necesita que `torch` ya exista antes de instalarse
- en macOS puede fallar si se instala todo en una sola corrida
- si usas Apple Silicon, valida compatibilidad de wheel y toolchain

## Siguiente Paso Sugerido

Si quieres estabilizar aun mas esta branch, el siguiente paso natural es crear:

- `configs/paths.example.yaml`
- `configs/classes.yaml`
- `configs/experiments.yaml`

Eso permitiria desacoplar rutas e hiperparametros de los notebooks.
