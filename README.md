# Dogs vs Cats Image Classification using CNN

A Deep Learning project that classifies images into two categories: Cats and Dogs using a Convolutional Neural Network (CNN).

## Project Overview

This project implements a CNN model using TensorFlow and Keras to identify whether an uploaded image contains a cat or a dog.

The dataset contains 25,000 images:
- 20,000 training images
- 5,000 validation images

Images are resized to 128 × 128 pixels and normalized before training.

## Technologies Used

- Python
- TensorFlow
- Keras
- Deep Learning
- Convolutional Neural Networks (CNN)
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Model Architecture

The CNN consists of:
- Three convolutional layers with 32, 64 and 128 filters.
- Max Pooling layers.
- Flatten layer.
- Dense layer with ReLU activation.
- Dropout layer.
- Sigmoid output layer for binary classification.

## Model Training

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Epochs: 3
- Batch Size: 32
- Input Image Size: 128 × 128 × 3

## Results

- Validation Accuracy: 80.38%
- Validation Loss: 0.4110
- Precision, Recall and F1-score evaluated using Scikit-learn.
- Confusion matrix generated for model evaluation.

## Prediction

The notebook allows users to upload a new image and predicts whether it contains a cat or a dog.

## How to Run

1. Open the notebook in Google Colab.
2. Download or provide access to the dataset.
3. Run the cells in sequence.
4. Train the CNN model.
5. Upload a test image to obtain a prediction.

## Future Improvements

- Data augmentation
- More training epochs and hyperparameter tuning
- Transfer learning
- Real-time image classification
- Web application deployment

## Author

Ashna Usmani

BSc Information Technology Student
