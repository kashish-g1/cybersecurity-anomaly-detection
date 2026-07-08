# Cybersecurity Anomaly Detection

A neural autoencoder that learns what *normal* network traffic looks like and flags anything that deviates from it as a potential intrusion — trained and evaluated on the NSL-KDD dataset.

## Overview

Traditional intrusion detection relies on labeled attack signatures, which struggles against new or unseen attack types. This project takes an unsupervised approach instead: an autoencoder is trained **only on normal traffic**, so it learns to reconstruct normal patterns well. When it sees traffic that doesn't fit that pattern (an attack), the reconstruction error spikes — and anything above a learned threshold is flagged as anomalous.

## Dataset

- **NSL-KDD** (an improved version of the classic KDD Cup 1999 dataset), provided in `data/` as `KDDTrain+.txt` and `KDDTest+.txt`.
- 41 features per connection record (protocol type, service, flag, byte counts, error rates, host-based traffic stats, etc.) plus an attack-type label.
- Labels are collapsed into a binary target: `0 = normal`, `1 = attack` (all attack subtypes merged).
- Categorical features (`protocol_type`, `service`, `flag`) are one-hot encoded; train/test columns are aligned to handle categories that appear in one split but not the other.
- Features are scaled to `[0, 1]` with `MinMaxScaler`.

## Approach

1. Load, clean, and explore the data (class balance, correlations, feature distributions).
2. Preprocess: drop the difficulty column, binarize labels, one-hot encode categoricals, align train/test schemas, scale features.
3. Train a **dense autoencoder** on normal-only samples from the training set:
   - `122 → 64 → 32 → 16 (bottleneck) → 32 → 64 → 122`
   - ~21K parameters, MSE loss, Adam optimizer, 20 epochs.
4. Compute reconstruction error (MSE) for the normal training samples and set the anomaly **threshold at the 95th percentile** of that error.
5. Score the held-out test set (which contains both normal and attack traffic) by reconstruction error, and classify anything above the threshold as an attack.
6. Evaluate with accuracy, precision, recall, F1, ROC-AUC, a confusion matrix, and an ROC curve.

## Results

Evaluated on the NSL-KDD test set (22,544 connections: 9,711 normal / 12,833 attack):

| Metric | Score |
|---|---|
| Accuracy | 0.872 |
| Precision | 0.924 |
| Recall | 0.845 |
| F1 score | 0.883 |
| ROC-AUC | 0.961 |

The model catches the large majority of attacks while keeping false positives on normal traffic relatively low, purely from learning what "normal" looks like — no attack labels were used during training.

## Repository structure

```
.
├── anomaly_detection.ipynb   # Full pipeline: EDA, preprocessing, model, training, evaluation
├── data/
│   ├── KDDTrain+.txt          # NSL-KDD training set
│   └── KDDTest+.txt           # NSL-KDD test set
├── models/
│   ├── autoencoder.keras       # Trained autoencoder
│   └── scaler.pkl               # Fitted MinMaxScaler for preprocessing new data
└── README.md
```

## Getting started

1. Clone the repo and create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # on Windows: venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow joblib
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook anomaly_detection.ipynb
   ```
   Run all cells top to bottom — it loads the data from `data/`, trains the autoencoder, evaluates it, and saves the model + scaler to `models/`.

## Using the saved model

```python
import joblib
from tensorflow.keras.models import load_model

autoencoder = load_model("models/autoencoder.keras")
scaler = joblib.load("models/scaler.pkl")

# preprocess new data the same way as training (one-hot encode, align columns, then:)
X_scaled = scaler.transform(X_new)
reconstruction_error = ((X_scaled - autoencoder.predict(X_scaled)) ** 2).mean(axis=1)
is_anomaly = reconstruction_error > threshold  # use the same threshold computed in the notebook
```

