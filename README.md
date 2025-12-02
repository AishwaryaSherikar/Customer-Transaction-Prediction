# Customer Transaction Prediction (Banking)

This project predicts whether a customer will make a future transaction using an anonymized banking dataset with 200 numerical features, an `ID_code`, and a binary `target` (0 = no transaction, 1 = will transact). :contentReference[oaicite:0]{index=0}

---

## 🔍 Project Objective

- Identify customers who are likely to make a transaction in the future.
- Compare multiple machine learning models and select the best one for production use.

---

## 🧾 Dataset

- **Domain:** Banking
- **Rows:** (train data from project)
- **Columns:** `ID_code`, `target`, and 200 anonymized features (`var_0`, `var_1`, ..., `var_199`)
- **Target:**
  - `0` → Customer will **not** make a transaction  
  - `1` → Customer **will** make a transaction  

> Note: Feature names are anonymized, so EDA is limited.

---

## ⚙️ Tech Stack

- **Language:** Python  
- **Libraries:**  
  - `pandas`, `numpy`  
  - `scikit-learn`  
  - `matplotlib`, `seaborn` (for basic plots, if used)

---

## 🧠 Models Used

I trained and evaluated the following models:

- Logistic Regression  
- Random Forest Classifier  


## 📊 Model Performance


Main focus: how well the model separates customers who transact vs those who don’t.

- **Random Forest**
  - Accuracy: **90.02%**
  - ROC-AUC: **0.809**

- **Logistic Regression**
  - Accuracy: **90.63%**
  - ROC-AUC: **0.806**

Even though Logistic Regression has slightly higher accuracy, **Random Forest** has a **better ROC-AUC**, which is more important for this type of classification problem.  
Because of this, **Random Forest was selected as the final model**.

---

## 🚀 Project Workflow

1. Load and understand the data.
2. Handle missing values (if any) and basic preprocessing.
3. Split data into **train** and **test** sets.
4. Train multiple models (Logistic Regression, Random Forest, etc.).
5. Evaluate using:
   - Accuracy
   - ROC-AUC
   - Classification report
6. Compare models and select the best one (Random Forest).
7. Document challenges and decisions.

---

## 🧩 Challenges Faced

- Dataset is **anonymized**, so no direct business understanding of features.
- Class imbalance: far fewer positive (1) cases compared to negative (0), making ROC-AUC more reliable than accuracy.
- Need to balance performance and interpretability when choosing the final model.

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
