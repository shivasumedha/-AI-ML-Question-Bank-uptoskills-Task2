# 🤖 AI & ML Question Bank

> A domain-specific question dataset for Artificial Intelligence & Machine Learning — generated as part of Internship Task B2 (Assessment Content Creation Module).

---

## 📌 Project Overview

This repository contains a structured question bank of **254 unique questions** on the **AI & Machine Learning** domain, categorized into three difficulty levels: **Easy**, **Medium**, and **Hard**.

The dataset is designed to be reusable for:
- 📝 Online assessments and quizzes
- 🎓 LMS (Learning Management System) platforms
- 📊 Skill evaluation and hiring tests
- 🧪 Knowledge verification tools

---

## 📂 Repository Structure

```
AI-ML-Question-Bank/
│
├── ai_ml_questions_dataset.csv     
├── ai_ml_questions_dataset.xlsx      
├── quality_report.pdf                
└── README.md                         
```

---

## 📊 Dataset Summary

| Difficulty | Count | Percentage |
|------------|-------|------------|
| 🟢 Easy    | 66    | 26%        |
| 🟡 Medium  | 117   | 46%        |
| 🔴 Hard    | 71    | 28%        |
| **Total**  | **254** | **100%** |

---

## 🗂️ Dataset Format

The dataset is available in both **CSV** and **XLSX** formats.

### CSV Format
```csv
question,difficulty
"What is Artificial Intelligence?",Easy
"Explain the bias-variance tradeoff.",Medium
"Derive the backpropagation algorithm mathematically.",Hard
```

### Excel Format
The XLSX file includes:
- ✅ Colour-coded rows (Green = Easy, Yellow = Medium, Orange = Hard)
- ✅ Serial number column
- ✅ Full question text visible (no truncation)
- ✅ Summary sheet with counts

---

## 🧠 Topics Covered

### 🟢 Easy Topics
- AI & ML definitions and terminology
- Types of learning (Supervised, Unsupervised, Reinforcement)
- Basic concepts — features, labels, datasets
- Simple algorithms — Decision Tree, KNN, Clustering
- Overfitting, underfitting, bias-variance basics
- Common datasets — MNIST, ImageNet

### 🟡 Medium Topics
- Gradient Descent variants (SGD, Mini-batch, Adam)
- Evaluation metrics — Precision, Recall, F1, ROC, AUC
- Algorithms — Random Forest, SVM, Naive Bayes, Logistic Regression
- Neural network types — CNN, RNN, LSTM, GRU
- NLP — Tokenisation, Word2Vec, BERT, GPT, TF-IDF
- Regularisation — L1, L2, Dropout, Batch Normalisation
- Computer Vision — Object Detection, Segmentation
- Generative models — GAN, VAE, Autoencoders
- Transfer Learning, Fine-tuning, Model Compression

### 🔴 Hard Topics
- Backpropagation — full mathematical derivation
- SVM with Kernel tricks
- VC Dimension & PAC Learning Theory
- Transformer Attention Mechanism
- GAN training challenges & Wasserstein GANs
- EM Algorithm & Gaussian Mixture Models
- Variational Autoencoders (VAEs) & ELBO
- Reinforcement Learning — Bellman Equations, Q-Learning
- Graph Neural Networks (GNNs, GAT)
- Diffusion Models & Score Matching
- Federated Learning & Privacy Guarantees
- Neural Tangent Kernel (NTK)

---

## ✅ Quality Checks

| Check | Result |
|-------|--------|
| Total question count (200+ required) | ✅ 254 questions |
| Duplicate questions | ✅ 0 duplicates |
| Invalid / off-topic questions | ✅ 0 invalid |
| Difficulty levels correctly assigned | ✅ Passed |
| CSV format validity | ✅ Passed |
| Excel format validity | ✅ Passed |

---

## 🛠️ Technologies Used

| Tool / Library | Purpose |
|----------------|---------|
| Python | Dataset generation and scripting |
| openpyxl | Excel file formatting |
| CSV module | CSV file creation |
| Microsoft Excel | Dataset verification |

---

## 🚀 How to Use

### Load CSV with Python
```python
import pandas as pd

df = pd.read_csv("ai_ml_questions_dataset.csv")
print(df.head())
print(f"Total Questions: {len(df)}")
print(df['difficulty'].value_counts())
```

### Filter by Difficulty
```python
easy_questions = df[df['difficulty'] == 'Easy']
medium_questions = df[df['difficulty'] == 'Medium']
hard_questions = df[df['difficulty'] == 'Hard']
```

### Load Excel with Python
```python
import pandas as pd

df = pd.read_excel("ai_ml_questions_dataset.xlsx", sheet_name="AI_ML_Questions")
print(df.head())
```

---

## 📋 Task Details

| Field | Details |
|-------|---------|
| **Task Title** | Generate Domain-Specific Question Bank |
| **Module** | Assessment Content Creation |
| **Difficulty** | Easy |
| **Duration** | 1 Week |
| **Domain** | Artificial Intelligence & Machine Learning |
| **Intern Name** | Chigili Shiva Sumedha |
| **Supervisor** | Vasudha Ajay Tayade (Goli Nitin) |

---

## 📄 Deliverables

- [x] CSV Dataset — `ai_ml_questions_dataset.csv`
- [x] Excel Dataset — `ai_ml_questions_dataset.xlsx`
- [x] Quality Report — `quality_report.pdf`
- [x] README Documentation — `README.md`

---

## 👤 Author

**Chigili Shiva Sumedha**
Intern — Assessment Content Creation Module
Supervised by: Vasudha Ajay Tayade (Goli Nitin)

---

*Generated as part of Internship Task B2 — Domain-Specific Question Dataset Generation.*
