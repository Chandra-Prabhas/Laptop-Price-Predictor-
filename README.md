# 💻 Laptop Price Prediction

This project predicts the **price of a laptop** based on its specifications using **Machine Learning**.  
It implements data preprocessing, feature encoding, and regression modeling to accurately estimate laptop prices.

---

## 📊 Project Overview

The main objective is to:
- Clean and preprocess laptop data  
- Encode categorical columns (brand, processor, GPU, OS, etc.)  
- Train a **Ridge Regression** model  
- Evaluate performance using **R² Score** and **Mean Absolute Error (MAE)**  

---

## ⚙️ Tech Stack

**Language:** Python  
**Libraries Used:** pandas, numpy, scikit-learn, matplotlib, seaborn  

---

## 🧠 Methodology

1. **Data Preprocessing**
   - Handle missing values  
   - Encode categorical variables using `OneHotEncoder`  
   - Combine preprocessing steps using `ColumnTransformer`

2. **Model Building**
   - Model used: **Ridge Regression**  
   - Implemented through a **Pipeline** for seamless transformation and prediction  

3. **Model Evaluation**
   - Metrics: **R² Score**, **MAE**  

---

## 📈 Results

| Metric | Score |
|---------|-------|
| R² Score | ~0.85 |
| MAE | ~0.12 |

*(Results may vary depending on dataset and parameters)*

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Laptop-Price-Prediction.git
   cd Laptop-Price-Prediction
