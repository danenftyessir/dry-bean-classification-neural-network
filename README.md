# Dry Bean Classification

> **Perceptron & Feedforward Neural Network**
> Multiclass classification of dry bean varieties using morphological features

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Competition-green.svg)](https://www.kaggle.com/)

---

## Project Overview

This project explores the effectiveness of **linear (Perceptron)** and **deep (FFNN)** neural network models for **multiclass classification** on tabular data — the Dry Bean Dataset from the UCI Machine Learning Repository.

| Aspect | Detail |
|---|---|
| **Dataset** | Dry Bean Dataset (UCI ML Repository) |
| **Features** | 16 numerical morphological features |
| **Target** | 7 dry bean varieties |
| **Task** | Multiclass classification |
| **Course** | IF3270 — Machine Learning, Institut Teknologi Bandung |

---

## Objectives

1. **Compare linear vs. deep models** — understand the performance jump from a single-layer Perceptron to multi-layer FFNNs
2. **Analyze feature importance** — identify which morphological features are most discriminative across bean varieties
3. **Evaluate model complexity trade-offs** — balance bias/variance, number of parameters, and generalization

---

## Dataset at a Glance

| Property | Value |
|---|---|
| Total samples | ~13,611 |
| Features | 16 numerical (shape & texture) |
| Target classes | 7 (Dermason, Bombay, Seker, Horoz, Cali, Barbunya, Sari) |
| Class imbalance ratio | ~6:1 (largest vs. smallest) |

Key morphological features:
- **Shape:** Area, Perimeter, MajorAxisLength, MinorAxisLength, ConvexArea, EquivDiameter
- **Texture:** Eccentricity, Solidity, Compactness, ShapeFactor 1–4

---

## Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  1. Exploratory Data Analysis (EDA)                        │
│     ├── Class distribution & imbalance check               │
│     ├── Feature statistics (mean, std, min, max)           │
│     ├── ANOVA F-statistic for feature importance          │
│     └── PCA analysis for variance explained               │
├─────────────────────────────────────────────────────────────┤
│  2. Data Preprocessing                                      │
│     ├── Label encoding (string → integer)                 │
│     ├── Train / Validation / Test split (70/15/15, stratify)│
│     └── StandardScaler (fit on train only → avoid leakage)│
├─────────────────────────────────────────────────────────────┤
│  3. Modeling                                                │
│     ├── Perceptron (baseline — single layer, no hidden)    │
│     ├── FFNN Model A — 1 hidden layer (shallow)            │
│     └── FFNN Model B — ≥ 3 hidden layers (deep)            │
├─────────────────────────────────────────────────────────────┤
│  4. Evaluation                                               │
│     ├── Macro F1-score (primary metric)                    │
│     ├── Confusion matrix (7×7)                             │
│     ├── Per-class precision, recall, F1                     │
│     └── Training vs. validation loss curves                 │
├─────────────────────────────────────────────────────────────┤
│  5. Analysis                                                 │
│     ├── Bias-variance diagnosis (learning curves)           │
│     ├── Per-class F1 comparison across models              │
│     └── Complexity vs. performance trade-off                │
└─────────────────────────────────────────────────────────────┘
```

---

## Models

| Model | Architecture | Parameters | Notes |
|---|---|---|---|
| **Perceptron** | Input → Output (7) | ~112 | Baseline, linear decision boundary |
| **FFNN Model A** | Input → 1 Hidden Layer → Output | ~varies | Shallow network, sigmoid/tanh |
| **FFNN Model B** | Input → 256 → 128 → 64 → Output | ~varies | Deep network, ReLU + BatchNorm |

---

## Tech Stack

<p>

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3.8.0+-4EA8DE?style=flat)

</p>

---

## Collaborators

| Name | NIM |
|---|---|
| Jonathan Kenan Budianto | 13523139 |
| Danendra Shafi Athallah | 13523136 |

**Group:** 33 | **Course:** IF3270 Machine Learning — Institut Teknologi Bandung

---

## 📎 References

- [Dry Bean Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset)
- Koklu, M. & Ozkan, I.A. (2020). Multiclass classification of dry beans using computer vision. *Expert Systems with Applications*.