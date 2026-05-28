# GEI Feature Extraction using ResNet50

## Overview
This project implements an end-to-end pipeline for feature extraction and classification of Gait Energy Images (GEI) using a deep learning approach based on ResNet50.

## Objective
To evaluate the effectiveness of transfer learning for gait-based biometric recognition.

## Methodology
1. GEI generation from gait sequences
2. Image normalization and preprocessing
3. Transfer learning with ResNet50
4. Fine-tuning final classification layer
5. Evaluation using accuracy and F1-score

## Tech Stack
- Python
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## Results
| Model  | Epochs     | Accuracy | Loss     | PCA    |    LDA | CCA    |
|--------|------------|---------|-----------|--------|--------|--------|
| VGG16   | 30       | 0.9762    | **0.0661**     | 0.4018   | 0.3322   | 0.2853   |
| ResNet50    | 50       | 0.9798    | 0.0893      | 0.8429   | **0.9990**   | **0.9996**   |
| Inceptionv3    | 20       | 0.9695    | 0.0833      | 0.2544   | 0.9977   | 0.9901   |

