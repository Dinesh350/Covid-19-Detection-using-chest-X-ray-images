# Covid Detection System (Medical Imaging AI)

[![GitHub](https://img.shields.io/badge/GitHub-Dinesh350-blue)](https://github.com/Dinesh350/Covid-19-Detection-using-chest-X-ray-images)

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Future Work](#future-work)
- [License](#license)

## Overview
This project implements a **Convolutional Neural Network (CNN)** to detect **COVID-19** from chest X-ray images. The system leverages deep learning techniques to assist medical professionals in early detection and diagnosis.

## Features
- Automatic detection of COVID-19 from chest X-ray images.
- High accuracy achieved through hyperparameter tuning and data augmentation.
- Scalable pipeline to work with multiple datasets.
- Supports GPU acceleration for faster training.

## Dataset
The model is trained on publicly available chest X-ray datasets, including COVID-19 positive, normal, and pneumonia cases. Each image is labeled as follows:

| Class Label       | Description                       |
|------------------|-----------------------------------|
| COVID-19          | X-ray image of COVID-19 patient   |
| Normal            | X-ray image of a healthy patient  |
| Pneumonia         | X-ray image of non-COVID pneumonia|

> Note: Ensure images are preprocessed (resized and normalized) before training.

## Model Architecture
- **Framework:** TensorFlow / Keras  
- **Architecture:** Convolutional Neural Network (CNN) with multiple convolutional and pooling layers.  
- **Activation Function:** ReLU  
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Metrics:** Accuracy

### Summary of Layers
1. Input Layer: 224x224x3 images  
2. Conv2D + MaxPooling layers for feature extraction  
3. Flatten layer  
4. Fully Connected Dense layers  
5. Output Layer: Softmax activation for multi-class classification

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Dinesh350/Covid-19-Detection-using-chest-X-ray-images.git
   cd Covid-19-Detection-using-chest-X-ray-images
