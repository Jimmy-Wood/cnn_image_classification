# Medical Image Classification with CNNs

This project explores the use of convolutional neural networks (CNNs) and transfer learning
to classify gastrointestinal endoscopic images from the Kvasir dataset.

## Overview
The goal was to compare custom CNN architectures with pretrained models (VGG16, ResNet50,
InceptionV3) and evaluate their performance on a real-world medical imaging task.

## Approach
- Image preprocessing and augmentation
- Custom CNN baseline model
- Transfer learning with pretrained CNNs
- Model evaluation using accuracy, loss, and confusion matrices

## Results
Transfer learning significantly outperformed custom models.
A fine-tuned VGG16 model achieved approximately 90% test accuracy.

## Considerations
The project also discusses challenges relevant to real-world medical deployment,
including data bias, generalisation, interpretability, and ethical concerns.

## Files
- `Medical Image Classification with CNNs.ipynb` – Full training and evaluation workflow
- `Medical Image Classification with CNNs.pdf` – Detailed project report and analysis
