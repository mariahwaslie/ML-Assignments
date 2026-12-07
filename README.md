# ML Assignments

This repository contains completed Jupyter notebook assignments for **CIDS 452 - Machine Learning**. The assignments progress from implementing core learning algorithms by hand to using scikit-learn and Keras/TensorFlow for regression, classification, and neural network models.

## Repository Structure

```text
ML-Assignments/
├── A3/Assignment 3/
│   ├── Assignment 3.ipynb
│   ├── winequality-red.csv
│   └── Figure*.png
├── A4/Assignment 4/
│   ├── Assignment 4.ipynb
│   ├── decay_rate.csv
│   └── Figure*.png
├── A5/Assignment 5/
│   ├── Assignment 5.ipynb
│   ├── pm25.csv
│   └── Figure*.png
├── A6/Assignment 6/
│   ├── Assignment 6.ipynb
│   └── Figure*.png
├── A7/Assignment 7/
│   ├── Assignment 7.ipynb
│   └── Figure*.png
└── A8/Assignment 8/
    ├── Assignment 8.ipynb
    └── Figure*.png
```

The `Figure*.png` files in each assignment folder are the course's reference images of the expected output. My own results are the outputs saved in each notebook.

## Assignment Overview

| Assignment | Main Topic | Description |
| --- | --- | --- |
| Assignment 3 | Batch Gradient Descent | Implements a custom Batch Gradient Descent class and applies it to red wine quality prediction using the UCI red wine quality dataset. |
| Assignment 4 | Regression with scikit-learn | Uses `StandardScaler`, train/validation/test splits, `SGDRegressor`, polynomial features, learning curves, and RMSE evaluation on a decay rate dataset. |
| Assignment 5 | PM2.5 Pollution Prediction | Builds preprocessing pipelines and regression models for Beijing PM2.5 pollution prediction using feature engineering, cross-validation, and grid search. |
| Assignment 6 | Binary Digit Classification | Trains a logistic regression-style binary classifier with `SGDClassifier` to recognize one MNIST digit against all others. |
| Assignment 7 | Shallow Neural Network | Builds a Keras shallow neural network for multi-class MNIST digit recognition using two hidden layers and softmax output. |
| Assignment 8 | Deep Neural Network | Builds a deeper Keras neural network for MNIST classification with ReLU layers, batch normalization, dropout, and softmax output. |

## Datasets

The repository includes these local datasets:

- `A3/Assignment 3/winequality-red.csv`
- `A4/Assignment 4/decay_rate.csv`
- `A5/Assignment 5/pm25.csv`

Assignments 6 through 8 use the MNIST dataset from Keras/TensorFlow. The dataset may be downloaded automatically the first time those notebooks are run.

## Requirements

The notebooks use Python and common machine learning libraries, including:

- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn`
- `scipy`
- `six`
- `tensorflow`
- `keras`
- `jupyter`

## Getting Started

1. Clone or download this repository.
2. Create and activate a Python environment.
3. Install the required packages:

```bash
pip install numpy pandas matplotlib scikit-learn scipy six tensorflow keras jupyter
```

4. Start Jupyter:

```bash
jupyter notebook
```

5. Open the desired assignment notebook and run the cells in order.

## Notes

- Each assignment notebook is intended to be run from inside its own assignment folder so relative dataset paths resolve correctly.
- Generated figures are included alongside the notebooks as reference outputs.
- Some notebooks rely on random seeds, so results should be similar across runs but may not match exactly on every system.
