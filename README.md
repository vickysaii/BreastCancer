# Breast Cancer Prediction

A small neural network that predicts whether a breast tumour is **malignant** (cancer) or **benign** (not cancer) from 30 measurements.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vickysaii/BreastCancer/blob/main/BreastCancer.ipynb)

## Data
The breast cancer dataset that comes with scikit-learn. Nothing to download. Label `0` = malignant, `1` = benign.

## How it works
1. Load the data and explore it with pandas.
2. Split it: 80% for training, 20% for testing.
3. Scale all measurements to a similar range.
4. Train a neural network (30 inputs, one hidden layer of 20, 2 outputs) for 10 rounds.
5. Predict a new case from 30 values.

## Result
About **94.7% accuracy** on the test data.

## Run it
Open the Colab badge above and run all cells. To run locally:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow notebook
jupyter notebook BreastCancer.ipynb
```

> This is a learning project. It is not a medical tool.


## Author

Annarapu Virupaksh ([@vickysaii](https://github.com/vickysaii))
