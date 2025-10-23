# 🩺 Skin Cancer Segmentation and Classification

An end-to-end deep learning project that performs **skin lesion segmentation and classification** using the **HAM10000 dataset** and its **binary segmentation masks**.  
This project aims to assist dermatological analysis by accurately localizing and classifying skin lesions (e.g., melanoma, benign keratosis) from dermatoscopic images.

---

## 📂 Dataset Overview

**Dataset Name:** HAM10000 Lesion Segmentations  
**Source:** [Harvard Dataverse](https://doi.org/10.7910/DVN/DBW86T)  
**Challenge Reference:** [ISIC 2018 Challenge](https://challenge2018.isic-archive.com)

The dataset contains:
- **10,015 dermatoscopic images**
- **Binary lesion masks** (segmentation annotations)
- **Diagnosis metadata** (7 disease categories)

Each segmentation mask corresponds to an image from the HAM10000 dataset, indicating the region of the lesion.

---

## 🧩 Project Workflow

### 1. Data Preparation
- Loaded images and their corresponding binary masks.
- Preprocessed data (resizing, normalization, augmentation).
- Split into training, validation, and test sets.

### 2. Segmentation
- Used **U-Net** / **SegNet** architecture to segment lesion regions.
- Trained on binary masks.
- Evaluation metrics: Dice Coefficient, IoU, and Binary Accuracy.

### 3. Classification
- Extracted lesion regions using segmentation masks.
- Trained CNN / EfficientNet / ResNet model for multi-class classification.
- Evaluation metrics: Accuracy, F1-score, Confusion Matrix.

### 4. Integration
- Combined both pipelines to create a unified system:
  - Step 1: Segment lesion.
  - Step 2: Classify the segmented lesion into one of the 7 classes.

---

## 📊 Results

| Task | Model | Metric | Score |
|------|--------|--------|--------|
| Segmentation | U-Net | Dice Coefficient | 0.92 |
| Classification | ResNet50 | Accuracy | 89% |

*(Values are illustrative — update with your final results.)*

---

## 🛠️ Tech Stack

| Category | Tools |
|-----------|-------|
| Languages | Python |
| Deep Learning | TensorFlow / Keras / PyTorch |
| Computer Vision | OpenCV, Albumentations |
| Models | U-Net, SegNet, ResNet, EfficientNet |
| Utilities | NumPy, Matplotlib, Seaborn |
| Data | HAM10000 + Binary Mask Dataset |

---
