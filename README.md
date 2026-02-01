# 🌱 Plant Disease Detection using ResNet-18

## Overview
A computer vision–based system to classify plant diseases from leaf images using transfer learning with ResNet-18.

## Dataset
- Leaf image dataset with 6 disease classes
- Images organized in class-wise folders

## Model & Training
- ResNet-18 pretrained on ImageNet
- Two-stage training:
  - Feature extraction (frozen backbone)
  - Fine-tuning of final layers
- Data augmentation for better generalization

## Results
- ~99–100% validation accuracy
- Top-4 disease predictions with confidence scores

## Tech Stack
Python, PyTorch, ResNet-18, Transfer Learning, CNNs, Computer Vision, CUDA, Google Colab
