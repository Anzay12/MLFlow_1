# 🏡 California House Price Prediction with MLflow

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-orange?logo=mlflow)
![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-green?logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

An end-to-end machine learning project that predicts **California house prices** using a **Random Forest Regressor** with **GridSearchCV hyperparameter tuning**, fully tracked using **MLflow**.

---

## 📌 Project Highlights

- 📦 Dataset: California Housing (from `sklearn.datasets`) — 20,640 samples, 8 features
- 🌲 Model: `RandomForestRegressor` with `GridSearchCV` (24 candidate configurations, 3-fold CV)
- 📊 Best MSE achieved: **0.2349**
- 🧪 Experiment tracking with **MLflow** (params, metrics, tags, model signature)
- 🗂️ Model registered in **MLflow Model Registry** as `BestRandomForestModel`

---

## 📁 Project Structure

```
├── bestmlflowlogreg.ipynb   # Main notebook — data prep, training, MLflow logging
└── README.md                # Project documentation
```

---

## 🔄 Workflow

```
Load Dataset  →  Build DataFrame  →  Feature/Target Split
     ↓
Train/Test Split  →  GridSearchCV Tuning  →  Evaluate (MSE)
     ↓
Log Params + Metrics + Tags → Register Model in MLflow Registry
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data manipulation |
| `scikit-learn` | Model training & evaluation |
| `MLflow` | Experiment tracking & model registry |
| `GridSearchCV` | Hyperparameter tuning |

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash
pip install mlflow scikit-learn pandas
```

### 3. Start the MLflow tracking server

```bash
mlflow server --host 127.0.0.1 --port 5000
```

### 4. Run the notebook

Open `bestmlflowlogreg.ipynb` in Jupyter and run all cells.

```bash
jupyter notebook bestmlflowlogreg.ipynb
```

---

## 📊 Results

| Metric | Value |
|--------|-------|
| Best `n_estimators` | 200 |
| Best `max_depth` | None |
| Best `min_samples_split` | 2 |
| Best `min_samples_leaf` | 1 |
| **Mean Squared Error** | **0.2349** |

---

## 🧪 MLflow Tracking

After running the notebook, open the MLflow UI at:

```
http://127.0.0.1:5000
```

You will see:
- ✅ All logged hyperparameters
- ✅ MSE metric
- ✅ Model artifact stored and registered as `BestRandomForestModel v1`
- ✅ Input/output signature for deployment

---

## 📬 Author

Made with ❤️ — feel free to fork, star ⭐, or raise an issue!
