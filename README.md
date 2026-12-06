# 🩺 Breast Cancer Prediction App

End-to-end machine learning web app that predicts whether a breast tumor is **Malignant** or **Benign**, built with **Logistic Regression** and deployed with **Streamlit**.

🔗 **Live Demo:** https://ml-breast-cancer-nyzrr9vvdchrddluatjjr2.streamlit.app/

> ⚠️ **Disclaimer:** This is an educational project and is **not** a medical diagnostic tool.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Dataset](#-dataset)
- [Model & Results](#-model--results)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Deployment](#-deployment)

---

## 📖 Overview
The app takes 30 numerical features computed from a digitized image of a breast mass and returns the predicted diagnosis together with the model's confidence. It supports single-patient prediction and batch prediction from a CSV file.

## ✨ Features
- **Single patient prediction:** enter the 30 values manually or load a sample from the dataset.
- **Batch prediction:** upload a CSV file and download the results.
- **Model insights:** accuracy, confusion matrix, and the most influential features.
- **Safe preprocessing:** the scaler and the model are saved together in one `Pipeline`, so scaling can never be forgotten at prediction time.

## 📊 Dataset
**Breast Cancer Wisconsin (Diagnostic) Dataset**

| Property | Value |
|---|---|
| Samples | 569 |
| Features | 30 (mean, standard error, and worst values of 10 measurements) |
| Target | `diagnosis`: **M** (Malignant, 212) / **B** (Benign, 357) |

The 10 measurements are: radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension.

## 🤖 Model & Results
| Step | Details |
|---|---|
| Preprocessing | `StandardScaler` |
| Model | `LogisticRegression` |
| Train / Test split | 80% / 20% (`random_state=42`) |
| **Test accuracy** | **97.37%** |

**Confusion matrix (test set):**

|  | Predicted Benign | Predicted Malignant |
|---|:---:|:---:|
| **Actual Benign** | 70 | 1 |
| **Actual Malignant** | 2 | 41 |

## 🛠 Tech Stack
- Python
- pandas
- scikit-learn
- joblib
- Streamlit

## 📁 Project Structure
```
├── app.py               # Streamlit user interface
├── model_utils.py       # Training and model loading logic
├── train.py             # Script to retrain and save the model
├── model.joblib         # Saved pipeline (scaler + model)
├── breast_cancer.csv    # Dataset
├── notebook.ipynb       # Original exploration notebook
├── requirements.txt     # Dependencies
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. (Optional) Retrain the model
```bash
python train.py
```

### 4. Run the app
```bash
python -m streamlit run app.py
```
The app opens at `http://localhost:8501`.

## 🖥 Usage
1. **Single patient:** open the first tab, fill in the values (or load a sample), then click **Predict**.
2. **Batch (CSV):** open the second tab, upload a CSV that contains the 30 feature columns, then download the predictions.
3. **Model info:** open the third tab to see accuracy, confusion matrix, and top features.
