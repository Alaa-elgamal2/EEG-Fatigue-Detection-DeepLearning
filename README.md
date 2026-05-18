# EEG-Fatigue-Detection-DeepLearning
#  EEG-Based Fatigue Detection using Deep Learning & Deep Fuzzy Logic

##  Overview

This project presents an advanced AI-based system for analyzing EEG brain signals and detecting fatigue states using deep learning, ensemble learning, explainable AI, and Deep Type-2 Fuzzy Logic.

Unlike traditional machine learning projects, this work focuses on noisy EEG signal data and combines signal processing with intelligent uncertainty-aware decision making.

The system performs a complete pipeline starting from raw EEG signals all the way to final interpretable predictions with confidence estimation.

---

#  Key Features

##  EEG Preprocessing Pipeline

* Missing value handling
* Band-pass filtering (0.5–40 Hz)
* 50Hz notch filtering
* Noise reduction
* Signal normalization
* Artifact handling
* Signal stabilization & clipping

---

##  EEG Signal Analysis

* Power Spectral Density (PSD)
* Relative band power analysis
* Delta / Theta / Alpha / Beta extraction
* Spectral entropy
* Peak frequency analysis
* FFT-based features
* Statistical feature extraction
* Zero-crossing analysis

---

##  Smart Data Preparation

* EEG segmentation
* Subject-wise train/validation/test split
* Data leakage prevention
* Balanced dataset generation

---

#  Deep Learning Models

Multiple architectures were designed and evaluated:

* BiLSTM
* GRU
* CNN-LSTM
* Attention-based LSTM
* Lightweight Transformer

---

#  Ensemble Learning

A weighted ensemble learning strategy was implemented to combine predictions from multiple deep learning models for more stable and robust performance.

---

#  Deep Type-2 Fuzzy Logic System

One of the most unique parts of the project.

Instead of forcing hard binary predictions, the system introduces uncertainty-aware reasoning using:

* Type-1 fuzzy memberships
* Type-2 uncertainty modeling
* Confidence-aware reasoning
* Soft decision boundaries
* Uncertain state detection

This allows the model to recognize ambiguous EEG patterns and estimate prediction confidence levels.

---

#  Explainable AI (XAI)

SHAP analysis was used to:

* Interpret model behavior
* Identify important EEG features
* Understand fatigue-related brain activity patterns

---

#  Visualizations

The project includes advanced visual analytics such as:

* ROC Curves
* Confusion Matrices
* PSD Comparisons
* EEG Band Analysis
* Membership Functions
* Type-2 Uncertainty Bands
* Deep Fuzzy Decision Regions
* Confidence Distribution Analysis

---

#  Interactive Dashboard

An interactive visualization dashboard was developed to display:

* EEG analysis
* Model predictions
* Confidence scores
* Uncertainty estimation
* Deep fuzzy outputs

---

#  Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* MNE
* Scikit-learn
* SHAP
* Matplotlib
* Signal Processing
* Deep Learning
* Fuzzy Logic

---

#  Project Pipeline

```text
Raw EEG Signals
        ↓
Preprocessing
        ↓
Feature Engineering
        ↓
Deep Learning Models
        ↓
Ensemble Learning
        ↓
Deep Type-2 Fuzzy Logic
        ↓
Confidence-Aware Decision Making
```

---

#  Key Learning Outcomes

One of the biggest challenges in this project was working with EEG signal data itself. EEG signals are highly noisy and fundamentally different from traditional datasets.

This project helped combine:

* Artificial Intelligence
* Signal Processing
* Deep Learning
* Explainable AI
* Fuzzy Logic

into one complete intelligent system.

---



for their support and guidance throughout this project.
