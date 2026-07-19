# Handwritten Character Recognition

## Overview
A deep learning project that recognizes handwritten digits (0-9) using a 
Convolutional Neural Network (CNN). Built as part of the CodeAlpha Machine 
Learning Internship.

## Dataset
- **Source:** MNIST Dataset (downloaded automatically via Keras)
- **Size:** 70,000 images (60,000 training, 10,000 testing)
- **Image Size:** 28x28 pixels, grayscale
- **Classes:** 10 digits (0-9)

## Approach
1. Loaded MNIST dataset directly from Keras
2. Normalized pixel values from 0-255 to 0-1
3. Reshaped images to (28, 28, 1) for CNN input
4. Built and trained a CNN model
5. Evaluated on 10,000 test images
6. Visualized predictions and confusion matrix

## Model Architecture
- Conv2D (32 filters, 3x3) + ReLU
- MaxPooling2D (2x2)
- Conv2D (64 filters, 3x3) + ReLU
- MaxPooling2D (2x2)
- Flatten
- Dense (128) + ReLU
- Dropout (0.5)
- Dense (10) + Softmax

## Results
| Metric | Score |
|---|---|
| Test Accuracy | 98.86% |
| Test Loss | 0.0339 |
| Training Epochs | 5 |

## Key Observations
- Model correctly identifies 98.86% of handwritten digits
- Most common errors occur between visually similar digits (8 and 9, 4 and 9)
- Model errors mirror human confusion patterns for handwritten digits
- No overfitting — training and validation accuracy converge smoothly

## Libraries Used
- tensorflow/keras
- numpy
- matplotlib
- seaborn
- scikit-learn

## Project Structure
```
CodeAlpha_HandwrittenCharacterRecognition/
├── notebooks/
│   └── handwritten_recognition.ipynb
├── models/
│   └── mnist_cnn_model.keras
├── requirements.txt
└── README.md
```
