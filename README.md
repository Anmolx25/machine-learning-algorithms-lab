# Machine Learning Algorithms Lab

A hands-on collection of Machine Learning experiments, algorithm implementations, data preprocessing workflows, NLP techniques, and introductory Large Language Model development using Python.

This repository serves as a practical learning reference for exploring Machine Learning concepts, understanding model behavior, experimenting with different algorithms, and implementing ML workflows using real-world and educational datasets.

## Overview

The repository contains Jupyter notebooks covering supervised learning, dimensionality reduction, sequence modeling, natural language processing, tokenization, and introductory LLM data preparation.

The implementations focus on practical experimentation, understanding algorithmic concepts, data preparation, model training, and evaluation.

## Topics Covered

- Supervised Machine Learning
- Classification and Regression
- Naive Bayes Classification
- Linear Regression Regularization
- Ridge and Lasso Regression
- Random Forest Classification
- Support Vector Machines
- Logistic Regression
- Principal Component Analysis (PCA)
- Feature Engineering and Data Preprocessing
- Model Training and Evaluation
- Natural Language Processing (NLP)
- Text Tokenization and Token IDs
- Byte Pair Encoding (BPE)
- SentencePiece Tokenization
- Token and Positional Embeddings
- PyTorch Dataset and DataLoader
- Long Short-Term Memory Networks (LSTM)
- Sequence Modeling
- Introductory LLM Data Preparation

## Algorithms and Experiments

### 1. Classification

Practical implementations of classification algorithms using structured and text-based datasets.

- Gaussian Naive Bayes
- Multinomial Naive Bayes
- Random Forest Classifier
- Support Vector Classifier (SVC)
- Logistic Regression

### 2. Regression

Experiments with regression models for continuous-value prediction.

- Ridge Regression
- Lasso Regression
- Feature Scaling
- Data Preprocessing Pipelines
- Hyperparameter Optimization using GridSearchCV
- Regression Evaluation using MAE, MSE, and R² Score

### 3. Dimensionality Reduction

- Principal Component Analysis (PCA)
- Feature Scaling
- Data Transformation
- Classification Experiments with Reduced Feature Dimensions

### 4. Deep Learning and Sequence Modeling

- PyTorch-based Dataset and DataLoader implementation
- Sequence Preparation using Sliding Windows
- LSTM Network Architecture
- Model Training using Backpropagation
- Loss Optimization
- Sequence Prediction Experiments

### 5. NLP and LLM Fundamentals

- Text Preprocessing
- Tokenization
- Vocabulary Construction
- Token-to-ID Mapping
- Special Context Tokens
- Byte Pair Encoding (BPE)
- SentencePiece Tokenization
- Token Embeddings
- Positional Embeddings
- Input-Target Sequence Preparation
- Text Data Preparation for Language Model Training

## Repository Structure

```text
machine-learning-algorithms-lab/
│
├── notebooks/
│   ├── Position Embeddings.ipynb
│   ├── Tokenizer.ipynb
│   ├── heart_pca.ipynb
│   ├── kolam.ipynb
│   ├── melbournehousemarketing.ipynb
│   ├── modellm.ipynb
│   ├── spam.ipynb
│   └── titanic_NaiveBayes.ipynb
│
├── datasets/
│   ├── MELBOURNE_HOUSE_PRICES_LESS.csv
│   ├── Melbourne_housing_FULL.csv
│   ├── heart.csv
│   ├── kolam19.csv
│   ├── spam.csv
│   ├── test.csv
│   └── titanic.csv
│
├── text-data/
│   └── the-verdict.txt
│
├── README.md
└── .gitignore
```

*Note: The structure above represents a suggested organization. Notebook dataset paths should be updated if files are moved into subdirectories.*

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Interactive experimentation |
| NumPy | Numerical computing |
| Pandas | Data manipulation and preprocessing |
| Scikit-learn | Machine Learning algorithms and evaluation |
| PyTorch | Deep Learning and sequence modeling |
| SciPy | Statistical computing |
| SentencePiece | Subword tokenization |
| tiktoken | Tokenization experiments |
| Matplotlib | Data visualization |

## Datasets

The repository includes datasets used for experimentation and model training.

- Melbourne Housing Dataset — Regression and housing price prediction
- Heart Disease Dataset — Classification and dimensionality reduction
- Titanic Dataset — Survival prediction using Naive Bayes
- SMS Spam Dataset — Text classification and spam detection
- Kolam Dataset — Sequence modeling and trajectory prediction experiments
- The Verdict — Text processing and tokenizer experiments

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/machine-learning-algorithms-lab.git
```

### 2. Navigate to the Project

```bash
cd machine-learning-algorithms-lab
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on Linux or macOS:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install numpy pandas scipy scikit-learn matplotlib jupyter notebook torch tiktoken sentencepiece
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required notebook and execute the cells sequentially.

## Learning Objectives

- Understand the fundamentals of Machine Learning algorithms through practical implementation.
- Explore different approaches to classification and regression.
- Learn data preprocessing, feature engineering, and dimensionality reduction.
- Experiment with Deep Learning architectures and sequence modeling.
- Understand NLP preprocessing, tokenization, embeddings, and introductory LLM concepts.
- Develop familiarity with model training, evaluation, and experimentation workflows.

## Repository Status

This repository is an ongoing collection of hands-on Machine Learning experiments and learning implementations.

It is intended as a practical reference for algorithm exploration, experimentation, and continued learning in Machine Learning, Deep Learning, NLP, and LLM development.

## Author

**Anmol Sharma**

GitHub: [YOUR_GITHUB_USERNAME](https://github.com/YOUR_GITHUB_USERNAME)

LinkedIn: [YOUR_LINKEDIN_PROFILE](YOUR_LINKEDIN_URL)
