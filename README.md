# Handwritten Digit Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Overview

This project demonstrates handwritten digit recognition using a Support Vector Machine (SVM). It uses Scikit-learn's built-in digits dataset, which contains 1,797 grayscale images of digits from `0` to `9`.

Each digit image is represented by an `8 × 8` pixel grid and flattened into 64 numerical features before training.

## Model Performance

The linear SVM classifier achieved:

- **Accuracy:** `97.11%`
- **Test samples:** `450`
- **Training samples:** `1,347`

## Features

- Loads and explores the Scikit-learn digits dataset
- Visualizes handwritten digit images
- Reshapes image data into model-ready feature vectors
- Splits data into training and testing sets
- Trains a linear Support Vector Machine classifier
- Predicts individual and test-set digits
- Evaluates performance with accuracy and classification metrics

## Project Structure

```text
Day5/
└── handwritten_digit_prediction.ipynb
```

## Workflow

1. Load the digits dataset.
2. Convert each `8 × 8` image into a 64-feature vector.
3. Split the data into training and testing sets.
4. Train an SVM model with a linear kernel.
5. Generate digit predictions.
6. Compare predictions with actual labels.
7. Calculate model accuracy and classification metrics.

## Technologies Used

- **Python**
- **NumPy**
- **Scikit-learn**
- **Matplotlib**
- **Jupyter Notebook**

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sanjai2005git/Handwritten-digits-prediction.git

```

### 2. Install dependencies

```bash
pip install numpy matplotlib scikit-learn jupyter
```

### 3. Run the notebook

```bash
jupyter notebook handwritten_digit_prediction.ipynb
```

You can also open the notebook directly in Google Colab or VS Code.

## Example

The notebook selects a sample digit, passes its flattened pixels to the trained model, and displays both the predicted label and the image.
