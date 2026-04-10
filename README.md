# Fashion-MNIST Neural Network Classification

This project applies neural networks to classify images from the Fashion-MNIST dataset (10 classes, 28x28 grayscale images).

## Overview

- Input features: 784 normalized pixel values
- Output: 10 clothing categories
- Dataset size: 10,000 samples

## Models

- **Simple Model**: Dense (128) → Output (10)
- **Deep Model**: Dense (256 → 128 → 64) with Dropout and Batch Normalization

## Workflow

1. Data loading and normalization
2. Train/test split (80/20)
3. Model training
4. Evaluation (accuracy, loss, confusion matrix)

## Technologies

- Python
- TensorFlow / Keras
- NumPy, Pandas
- Scikit-learn
- Matplotlib

## How to Run

```bash
pip install numpy pandas scikit-learn matplotlib tensorflow
jupyter notebook nn.ipynb
```
