# 🌱 Leaf Disease Detection using ResNet-18

## 📌 Project Overview
This project implements a deep learning–based system for detecting plant leaf diseases using computer vision and transfer learning.

A pretrained ResNet-18 model is fine-tuned on a multi-class leaf image dataset to classify plant diseases and healthy leaves. The system predicts the top-4 most probable diseases along with confidence scores for real-world images.

---

## 🎯 Objectives
- Build an accurate plant disease classification model using deep learning.
- Apply transfer learning to reduce training time and improve performance.
- Improve model generalization using data augmentation techniques.
- Develop a reliable inference pipeline for real-world image testing.

---

## 📂 Dataset
- Leaf image dataset organized into class-wise folders.
- Total Classes: 6
- Includes both healthy and diseased plant leaves.
- Images are preprocessed and augmented before training.

---
### Classes Used
The dataset contains the following 6 plant leaf categories:

- Apple – Black Rot
- Apple – Cedar Apple Rust
- Corn (Maize) – Common Rust
- Potato – Healthy
- Squash – Powdery Mildew
- Tomato – Yellow Leaf Curl Virus

Each class is stored in a separate folder and loaded using PyTorch ImageFolder.


## 🧠 Model Architecture & Training

### Model
- Architecture: ResNet-18 (Pretrained on ImageNet)
- Framework: PyTorch

### Training Strategy
The model is trained using a two-stage approach:

#### Stage 1: Feature Extraction
- Backbone network frozen
- Only classifier layers trained
- Helps learn disease-specific patterns

#### Stage 2: Fine-Tuning
- Last residual block unfrozen
- Trained with low learning rate
- Improves real-world performance

### Data Preprocessing & Augmentation
- Image resizing (224×224)
- Random horizontal flipping
- Random rotation
- Color jitter
- Normalization using ImageNet statistics

---

## 📊 Results & Performance
- Achieved ~99–100% validation accuracy.
- Stable learning behavior during training.
- Strong performance on unseen leaf images.
- High confidence predictions for clear disease patterns.

---

## 🔍 Inference System
The trained model supports single-image testing and provides:

- Top-4 disease predictions
- Confidence score for each class
- Visual display of input image

This helps improve user trust and usability in real-world applications.

---

## ⚙️ Tech Stack
- Python
- PyTorch
- ResNet-18
- Transfer Learning
- Convolutional Neural Networks (CNN)
- Computer Vision
- CUDA (GPU Acceleration)
- Google Colab
- VS Code

---

