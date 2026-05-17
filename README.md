# Tunisian Arabizi Dialect Data - Sentiment Analysis

## Project Overview

This project focuses on Sentiment Analysis for the Tunisian Arabizi dialect using multiple Deep Learning and Natural Language Processing (NLP) techniques.

The objective is to classify Tunisian Arabizi text into sentiment categories such as:

- Positive
- Negative
- Neutral

The project explores several stages of the NLP pipeline including:

- Data Exploration
- Text Preprocessing
- Data Augmentation
- Tokenization & Sequence Preparation
- Deep Learning Modeling
- Hybrid Deep Learning Architectures
- Transformer-Based NLP Models
- Performance Evaluation & Visualization

---

# Dataset

The dataset used in this project is:

**Tunisian Arabizi Dialect Data for Sentiment Analysis**

The dataset contains:
- Tunisian Arabizi textual data
- Sentiment labels associated with each text sample

Main columns:
- `InputText`
- `SentimentLabel`

---

# Technologies & Libraries

The project was implemented using Python and the following libraries:

## Data Processing
- pandas
- numpy

## Visualization
- matplotlib
- seaborn

## NLP
- nltk
- spaCy

## Machine Learning
- scikit-learn
- imbalanced-learn (SMOTE)

## Deep Learning
- TensorFlow / Keras

## Transformer Models
- Hugging Face Transformers

---

# Project Pipeline

## 1. Data Exploration

The dataset was explored using:
- dataset shape inspection
- missing value analysis
- text length statistics
- sentiment class distribution visualization

### Visualizations
- Sentence length distribution
- Sentiment label distribution

---

# 2. Text Preprocessing

Several preprocessing operations were applied:

- Lowercasing text
- Removing special characters
- Cleaning punctuation
- Sequence normalization

---

# 3. Data Augmentation

To improve model generalization, data augmentation techniques were applied.

## Synonym Replacement
Words inside sentences were replaced using WordNet synonyms.

## Random Insertion
Random synonyms were inserted into text samples to increase linguistic variability.

---

# 4. Tokenization & Sequence Padding

Text was converted into numerical format using:

- Keras Tokenizer
- Sequence Encoding
- Padding Sequences

Configuration:
- Maximum vocabulary size: `20,000`
- Maximum sequence length: `100`

---

# 5. Label Encoding & Class Balancing

The following techniques were used:

## One-Hot Encoding
Sentiment labels were converted into categorical format.

## Class Weights
Balanced class weights were computed to reduce class imbalance effects.

## SMOTE Oversampling
SMOTE was applied in the hybrid model pipeline to balance minority classes.

---

# 6. Deep Learning Models

The project implements multiple deep learning architectures.

---

# Model 1 — Bidirectional LSTM (BiLSTM)

A Bidirectional LSTM architecture was implemented using:

- Embedding Layer
- Bidirectional LSTM Layers
- Dense Layers
- Dropout Regularization

### Features
- Context learning from both directions
- Sequential text understanding
- Overfitting reduction using dropout

---

# Model 2 — Hybrid CNN-BiGRU Model

A hybrid architecture combining:

- Convolutional Neural Networks (CNN)
- Bidirectional GRU (BiGRU)

### Architecture
- Embedding Layer
- Conv1D Layer
- MaxPooling Layer
- Bidirectional GRU Layers
- Dense Layers
- Dropout Layers

### Advantages
- CNN extracts local textual features
- BiGRU captures contextual dependencies
- Improved sequential feature learning

---

# 7. Transformer-Based NLP Model

A Transformer-based sentiment classifier was implemented using:

## RoBERTa Transformer

Using:
- Hugging Face Transformers
- RoBERTa tokenizer
- Pretrained Transformer architecture

### Transformer Pipeline
- Tokenization
- Attention Masks
- TensorFlow Dataset Creation
- Fine-Tuning Pretrained Transformer

---

# Training Configuration

## Common Parameters

| Parameter | Value |
|---|---|
| Batch Size | 32 |
| Epochs | 15 |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | Categorical Crossentropy |

Transformer configuration:

| Parameter | Value |
|---|---|
| Learning Rate | 2e-5 |
| Epochs | 3 |
| Max Sequence Length | 128 |

---

# Performance Evaluation

The models were evaluated using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

Visualization curves were generated to analyze:
- convergence behavior
- overfitting
- model stability

---

# Results

The project generates:
- Accuracy curves
- Loss curves
- Saved training performance figures
- Trained sentiment classification models

Saved outputs:
- `results/training_performance.png`
- Transformer model directory
- Tokenizer files

---

# Project Structure

```bash
project/
│
├── TuniziDataset.csv/
│   └── TuniziDataset.csv
│
├── results/
│   └── training_performance.png
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── models/
│   └── saved_models/
│
├── README.md
│
└── requirements.txt
