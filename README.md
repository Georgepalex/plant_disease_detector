# 🌿 Plant Disease Detection using Transfer Learning

## Objective
Build a deep learning model that can detect plant diseases from leaf images using transfer learning.

## Dataset
PlantVillage dataset containing multiple plant leaf disease categories.

Dataset link:
https://www.kaggle.com/datasets/emmarex/plantdisease

## Approach
1. Load and preprocess plant leaf images
2. Normalize pixel values using ImageDataGenerator
3. Use MobileNetV2 pretrained CNN
4. Freeze base layers and train classification head
5. Evaluate model using training and validation metrics
6. Predict plant disease from new images

## Model
Transfer Learning using MobileNetV2

## Results
The model successfully classifies plant diseases with high accuracy using transfer learning.

## Technologies
Python  
TensorFlow / Keras  
Computer Vision  
Deep Learning