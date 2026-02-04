# Brain Tumor Segmentation and Classification using Deep Learning

This project presents a deep learning–based approach for **brain tumor classification and segmentation** using MRI images. The system leverages **Convolutional Neural Networks (CNNs)** and **transfer learning** to automatically identify different types of brain tumors, reducing the dependency on manual medical image analysis.

---

## Introduction

Brain tumors are among the most serious neurological conditions and require accurate diagnosis for effective treatment planning. Traditional tumor detection from MRI scans is performed manually by radiologists, which can be time-consuming, subjective, and prone to human error.

This project aims to automate the detection and classification process using deep learning techniques, enabling faster and more consistent analysis of MRI brain images.

---

## Project Objectives

- Automate brain tumor detection from MRI images  
- Classify tumors into multiple categories  
- Apply transfer learning to improve performance with limited data  
- Build a scalable computer vision pipeline for medical imaging  

---

## Tumor Classes

The model classifies MRI images into the following categories:

- Glioma Tumor  
- Meningioma Tumor  
- Pituitary Tumor  
- No Tumor  

---

## Dataset Description

- MRI brain scan images
- Dataset organized into **Training** and **Testing** directories
- Each tumor category stored in a separate folder
- Folder names used as class labels

---

## Tools & Technologies

- Programming Language: **Python**  
- Deep Learning Framework: **TensorFlow / Keras**  
- Libraries: NumPy, Pandas, OpenCV, Matplotlib  
- Development Environment: Jupyter Notebook  

---


---

## Methodology

### 1. Data Loading
- MRI images loaded from directory paths
- Labels assigned automatically from folder names
- Image paths and labels stored in Pandas DataFrames

### 2. Data Preprocessing
- Image resizing to a fixed input size
- Pixel normalization
- Conversion to numerical arrays
- Train-validation split

### 3. Model Architecture
- MobileNetV2 pretrained on ImageNet
- Base layers frozen to retain learned features
- Custom classification head:
  - Global Average Pooling
  - Dense layer with Softmax activation

### 4. Model Training
- Optimizer: Adam  
- Loss Function: Categorical Crossentropy  
- Evaluation Metric: Accuracy  

### 5. Model Evaluation
- Tested on unseen MRI images
- Performance measured using accuracy and loss

---

## Results & Observations

- The model effectively learns discriminative features from MRI images
- Transfer learning improves training speed and stability
- Demonstrates strong classification performance on test data

> Results may vary depending on dataset quality, size, and training parameters.

---

