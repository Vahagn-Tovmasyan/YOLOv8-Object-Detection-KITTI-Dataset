# KITTI YOLOv8 — Object Detection (Cars, Pedestrians, Cyclists)

A practical end-to-end pipeline for training **YOLOv8** on the **KITTI 2D Object Detection** dataset.  
This project prepares the dataset (download + label conversion), performs a deterministic 80/20 split, runs light EDA, trains YOLOv8 with checkpointing and resume, validates results, and saves sample predictions.

---

## Table of Contents

- [Overview](#overview)  
- [Key Features](#key-features)  
- [Installation](#installation)  
- [Usage](#usage)  
  - [1) Prepare the Dataset](#1-prepare-the-dataset)  
  - [2) Convert KITTI → YOLO Format](#2-convert-kitti--yolo-format)  
  - [3) Train and Resume](#3-train-and-resume)  
  - [4) Validate and Predict](#4-validate-and-predict)  
  - [5) (Optional) EDA and Export](#5-optional-eda-and-export)  
- [Project Structure](#project-structure)  
- [Contribution Guidelines](#contribution-guidelines)  
- [License](#license)  
- [Credits and Acknowledgements](#credits-and-acknowledgements)

---

## Overview

**Problem.** The KITTI dataset ships with labels in the KITTI format, which is not directly usable by YOLO. Practitioners need a clear, repeatable path to convert labels, split the data, visualize basics, train a detector, and safely resume training (e.g., in Colab).

**Purpose.** Provide a clean, minimal pipeline—local or cloud—that trains YOLOv8 on three consolidated classes:
- **car** (Car, Van, Truck, Tram)
- **pedestrian** (Pedestrian, Person_sitting)
- **cyclist** (Cyclist)

**Outcome.** Trained YOLOv8 checkpoints (best/last), validation metrics, saved predictions on sample images, and a simple EDA figure for sanity checks.

---

## Key Features

- **Direct KITTI support:** Download, unzip, and prepare official images and labels.  
- **Label conversion:** Automatic mapping from KITTI categories into three YOLO classes.  
- **Deterministic split:** 80/20 train/val with a fixed seed.  
- **Drive-safe training:** Periodic checkpoints and straightforward resume.  
- **Light EDA:** Class distribution, bounding-box sizes, and image sizes.  
- **Portable:** Works in local environments and hosted notebooks (e.g., Colab).

---

## Installation

1. **Clone** this repository to your machine.  
2. **Create and activate** a Python virtual environment (recommended).  
3. **Install dependencies** listed in *requirements.txt*.  
4. **GPU users:** Install a PyTorch build that matches your CUDA version.  
5. **(Optional, Colab):** Mount Google Drive and work inside your Drive folder to persist checkpoints and outputs.

> This README intentionally avoids command snippets. Use your preferred workflow (e.g., `venv` or `conda`) and standard Python package installation steps to set up the environment.

---

## Usage

> The repository includes notebook cells and/or scripts for each stage. Run them in order from the project root.

### 1) Prepare the Dataset

- Download the **KITTI 2D Object Detection** archives (images and labels) from the official source.  
- Unzip into a local folder (default used in this project is *kitti_raw*).  
- Expected contents (examples):  
  - *kitti_raw/data_object_image_2/training/image_2/*.png*  
  - *kitti_raw/data_object_image_2/testing/image_2/*.png* (no labels)  
  - *kitti_raw/data_object_label_2/training/label_2/*.txt*

### 2) Convert KITTI → YOLO Format

- Run the conversion step to create the YOLO dataset under *kitti_yolo*.  
- A dataset YAML (e.g., *kitti_yolo/kitti.yaml*) is written for YOLOv8.  
- The conversion merges KITTI classes into:
  - **0: car** (Car, Van, Truck, Tram)
  - **1: pedestrian** (Pedestrian, Person_sitting)
  - **2: cyclist** (Cyclist)

### 3) Train and Resume

- Start a YOLOv8 training run using the dataset YAML.  
- Checkpoints are saved periodically to a run directory (for example, inside *kitti_yolov8_project/<run_name>/weights/*).  
- To **resume**, point the trainer at the latest checkpoint (usually *weights/last.pt*) and enable resume mode.  
- **Important:** In Ultralytics, the *project* parameter is a folder name (not a full filesystem path). If you are in Colab, change into your Drive directory first so the run folder is created there.

### 4) Validate and Predict

- After (or during) training, run validation to view mAP, precision, and recall.  
- Generate sample predictions on validation images; outputs are saved under the run directory for quick inspection.

### 5) (Optional) EDA and Export

- Produce the EDA image (class distribution, bbox sizes, image sizes) to sanity-check the dataset and labels.  
- Export the trained model to other formats (for example, ONNX) if you plan to deploy.

---

## Project Structure

A typical layout after running the pipeline:

- *kitti_raw/* — raw KITTI zips and extracted folders  
- *kitti_yolo/* — YOLO dataset (images and labels for train/val)  
  - *kitti.yaml* — dataset definition (3 classes)  
  - *images/train*, *images/val*  
  - *labels/train*, *labels/val*  
- *kitti_yolov8_project/* — training runs (created by Ultralytics)  
  - *<run_name>/*  
    - *weights/best.pt*, *weights/last.pt*  
    - *results.csv*  
    - *predict/* (sample predictions)  
- *kitti_eda.png* — optional EDA figure

> Names and paths are configurable; adjust to your setup as needed.

---

## Contribution Guidelines

Contributions are welcome. To help:

1. **Open an issue** to discuss bugs, questions, or feature ideas.  
2. **Fork** the repository and create a descriptive branch for your change.  
3. Keep changes **small and focused**; add brief comments/docstrings for clarity.  
4. Update documentation if your change affects usage or parameters.  
5. **Submit a pull request** describing what changed and why, and link any related issue.

When reporting bugs, please include:
- A short description of expected vs. actual behavior  
- Steps to reproduce  
- Environment details (OS, Python, CUDA/GPU if applicable)  
- Relevant logs or screenshots

---

## License

- **Code:** MIT License (see the *LICENSE* file in this repository).  
- **Data:** The KITTI dataset has its **own license and terms**. You are responsible for complying with KITTI’s usage policy when downloading or using the data.

---

## Credits and Acknowledgements

- **Dataset:** KITTI Vision Benchmark Suite (Karlsruhe Institute of Technology & Toyota Technological Institute at Chicago)  
- **Model & Training API:** Ultralytics YOLOv8  
- **Core Libraries:** PyTorch, OpenCV, NumPy, Pandas, Matplotlib, TQDM  
- **Contributors:** Thanks to everyone who reports issues, improves docs, and shares results and configurations

---

*If you extend this project (for example, multi-scale training, larger backbones, or hyperparameter sweeps), consider contributing back notes or templates so others can benefit.*
