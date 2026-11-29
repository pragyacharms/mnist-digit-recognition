# Handwritten Digit Recognition Using Neural Networks (MNIST)

## Overview
A beginner-friendly Artificial Intelligence and Machine Learning project built with Python and TensorFlow/Keras to recognize handwritten digits (`0–9`) using the MNIST dataset.

## Dataset
- **Dataset:** MNIST Handwritten Digits Dataset
- **Total Samples:** 70,000 grayscale images (`28 x 28` pixels)
- **Split:** 60,000 training images and 10,000 testing images
- **Classes:** Digits `0` through `9`

## Workflow
1. **Data Collection:** Loaded the MNIST dataset and inspected training/testing shapes.
2. **Data Preprocessing:** Normalized pixel values from `0–255` to `0.0–1.0`.
3. **Model Development:** Built a neural network (`Input(28, 28)` -> `Flatten` -> `Dense(128, ReLU)` -> `Dense(64, ReLU)` -> `Dense(10, Softmax)`).
4. **Model Training:** Trained using the `Adam` optimizer and `sparse_categorical_crossentropy` loss.
5. **Evaluation & Prediction:** Evaluated accuracy on unseen test images, saved `accuracy_graph.png`, and tested digit predictions.

## Applications
- Bank cheque processing
- Postal/PIN code recognition
- Optical Character Recognition (OCR)
- Automated form digitization
