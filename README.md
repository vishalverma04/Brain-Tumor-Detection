# Brain Tumor Detection using CNN and Transfer Learning 🧠🩺

This project aims to classify MRI brain scan images into **tumor** and **non-tumor** categories using **Convolutional Neural Networks (CNN)** with **Transfer Learning (VGG16)**.

## 🔍 Overview

- **Goal**: Detect presence of a brain tumor in MRI images.
- **Framework**: TensorFlow / Keras
- **Accuracy Achieved**: ✅ **96%** on validation set
- **Data Augmentation**: Used to generalize model and prevent overfitting.

---

## 📂 Dataset

The dataset consists of brain MRI images categorized into:
- `yes/` → Tumor present
- `no/` → No tumor

> Source: [Kaggle Brain MRI Dataset](https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection)

---

## ⚙️ Features

- Preprocessed image data using **Keras ImageDataGenerator**.
- Applied **data augmentation**: rotation, zoom, shear, width/height shift, and flipping.
- Used **Transfer Learning** (VGG16) to improve accuracy and reduce training time.
- Trained using **Adam Optimizer**, **categorical_crossentropy**, and early stopping.
- Visualized training curves and confusion matrix.

---

## 🧠 Model Architecture

- **Base Model**: VGG16 (pre-trained on ImageNet)
- **Custom Layers**:
  - Global Average Pooling
  - Dense layers with ReLU activation
  - Dropout regularization
  - Final Dense layer with softmax (2 classes)

---

## 🧪 Results

- ✅ **Validation Accuracy**: 96%
- 🧾 **Loss Function**: Categorical Crossentropy
- 📈 **Training Epochs**: 25–30
- 🔍 **Evaluation Metrics**: Accuracy, Confusion Matrix

---

## 📊 Visualizations

- **Training vs Validation Accuracy/Loss**
- **Sample Predictions**
- **Confusion Matrix**

---

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy, Matplotlib, Seaborn
- Jupyter Notebook

pip install -r requirements.txt
jupyter notebook
