# Transfer Learning Benchmark

A head-to-head comparison of five ImageNet-pretrained convolutional networks —
**ResNet50, ResNet101, EfficientNetB0, VGG16, and DenseNet201** — evaluated on
the same multi-class image classification task under a common transfer-learning
pipeline. Models are ranked by precision, recall, F1, and ROC-AUC on a held-out
test set.

The case study used here is a 17-class jute pest dataset (~7,200 images), but
the pipeline is dataset-agnostic: drop any folder-structured image dataset into
`data/` and the notebook will train and benchmark all five backbones on it.

This work was completed as the final project for **USC DSCI 552 (Machine
Learning for Data Science), Fall 2025**.

---

## Key Features

| Feature | Detail |
|---|---|
| Task | 17-class image classification |
| Architectures | ResNet50, ResNet101, EfficientNetB0, VGG16, DenseNet201 |
| Pre-training | ImageNet weights (frozen base layers) |
| Data augmentation | Random flip, rotation, zoom, translation, contrast |
| Regularization | L2 (1e-4), Batch Normalization, Dropout (0.2) |
| Early stopping | Patience = 6 epochs, restores best weights |
| Evaluation | Macro precision, recall, F1, ROC-AUC |

**Best result — ResNet50 on the test set:**
- Precision: 0.9139 | Recall: 0.9052 | F1: 0.9065 | AUC: 0.9935

---

## Folder Structure

```
.
├── notebooks/
│   └── jute_pest_classification.ipynb   # full analysis & training
├── data/
│   ├── README.md                        # how to download the dataset
│   ├── train/   <-- not committed, download separately
│   ├── val/     <-- not committed
│   └── test/    <-- not committed
├── docs/
│   └── project_spec.pdf                 # original project specification
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/transfer-learning-benchmark.git
cd transfer-learning-benchmark
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> Tested with Python 3.12, TensorFlow 2.x / Keras 3.x, CUDA optional.

### 4. Download the dataset

See [data/README.md](data/README.md) for instructions. Place the extracted
folders at `data/train/`, `data/val/`, and `data/test/`.

---

## How to Run

Open and run the notebook top-to-bottom:

```bash
jupyter notebook notebooks/jute_pest_classification.ipynb
# or
jupyter lab notebooks/jute_pest_classification.ipynb
```

The notebook is self-contained and executes in order:

| Section | What it does |
|---|---|
| **1. Imports** | Installs/imports all libraries, verifies Keras backend |
| **2. Data loading** | Reads images from `data/` using `image_dataset_from_directory` |
| **3. EDA** | Class distribution, sample image grids |
| **4. Augmentation** | Defines the `tf.keras.Sequential` augmentation pipeline |
| **5. Model building** | Constructs all 5 transfer-learning models |
| **6. Training** | Trains each model with early stopping (50 epoch max) |
| **7. Evaluation** | Computes and tables precision / recall / F1 / AUC |

### Expected runtime (approximate, CPU)

| Model | Epochs run | Rough time (CPU) |
|---|---|---|
| ResNet50 | 32 | ~60–90 min |
| ResNet101 | 8 | ~20–30 min |
| EfficientNetB0 | 8 | ~15–25 min |
| VGG16 | 7 | ~15–25 min |
| DenseNet201 | 7 | ~20–30 min |

A GPU (CUDA-enabled) will reduce these times by 5–10×.

---

## Inputs / Outputs

**Input**
- JPEG images (224 × 224 px, RGB) organised into class subdirectories under
  `data/train/`, `data/val/`, `data/test/`
- Batch size: 5

**Output**
- Training / validation learning curves (loss and error plots)
- Per-model metric tables (precision, recall, F1, AUC) printed to the notebook
- No model weights are saved by default; add a `model.save()` call if needed

---

## Configuration

There are no external config files or environment variables. Key hyper-parameters
are defined as constants near the top of the notebook:

| Constant | Default | Description |
|---|---|---|
| `IMG_SIZE` | `(224, 224)` | Input image dimensions |
| `BATCH_SIZE` | `5` | Mini-batch size |
| `SEED` | `42` | Global random seed |
| `EPOCHS` | `50` | Maximum training epochs |
| `L2_REG` | `1e-4` | L2 regularisation factor |
| `DROPOUT` | `0.2` | Dropout rate |
| `PATIENCE` | `6` | Early-stopping patience |

Edit these cells before running if you want to experiment with different
configurations.

---

## Results Summary

| Model | Test Precision | Test Recall | Test F1 | Test AUC |
|---|---|---|---|---|
| **ResNet50** | **0.9139** | **0.9052** | **0.9065** | **0.9935** |
| EfficientNetB0 | 0.8525 | 0.8510 | 0.8490 | 0.9911 |
| VGG16 | 0.8632 | 0.8537 | 0.8507 | 0.9824 |
| ResNet101 | 0.8403 | 0.8285 | 0.8294 | 0.9843 |
| DenseNet201 | 0.8362 | 0.7875 | 0.7706 | 0.9851 |

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `FileNotFoundError: data/train` | Download the dataset — see [data/README.md](data/README.md) |
| `ModuleNotFoundError: keras` | Run `pip install -r requirements.txt` inside your venv |
| Out-of-memory (OOM) crash | Reduce `BATCH_SIZE` or use a smaller model first |
| Wrong Keras backend | The notebook checks and prints the backend; ensure TensorFlow is installed |
| Slow training on CPU | Use a GPU instance, or reduce `EPOCHS` for a quick test run |
