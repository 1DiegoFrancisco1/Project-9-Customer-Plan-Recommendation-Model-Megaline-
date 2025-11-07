# 📶 Project 9 — Customer Plan Recommendation Model (Megaline)

### 🏢 Project Context
You work as a **data analyst and machine-learning specialist** for the mobile operator **Megaline**.  
The company wants to **reduce usage of legacy mobile plans** by recommending one of its two new plans — **Smart** or **Ultra** — based on each customer’s monthly behavior.  

You have behavioral data from users who already switched to the new plans, and you’ll build a **classification model** to predict the optimal plan for future customers.

🎯 **Goal:**  
Develop a model with an **accuracy ≥ 0.75** that can reliably recommend the correct plan.

---

## 📂 Dataset Overview

| Feature | Description |
|----------|-------------|
| `calls` | Number of calls made |
| `minutes` | Total duration of calls (minutes) |
| `messages` | Number of SMS messages sent |
| `mb_used` | Internet data used (in MB) |
| `is_ultra` | Target label — 1 = Ultra plan, 0 = Smart plan |

File: `/datasets/users_behavior.csv`

---

## 🧹 Step 1 — Data Preparation
- Loaded and inspected the dataset.  
- Verified no critical missing values.  
- Split into:
  - **Train set:** 60 %  
  - **Validation set:** 20 %  
  - **Test set:** 20 %
- Standardized features when required and checked class balance (≈ 70 % Smart, 30 % Ultra).

---

## 🤖 Step 2 — Model Training and Hyperparameter Tuning

| Model | Best Hyperparameters | Accuracy (valid) | Comments |
|--------|---------------------|------------------|-----------|
| **Decision Tree** | `max_depth = 8` | **0.802** | Interpretable and simple; deeper trees begin to overfit. |
| **Random Forest** | `n_estimators = 100`, `max_depth = 10` | **0.815** | Best performance overall — ensemble reduces variance and overfitting. |
| **Logistic Regression** | `C = 0.01` | **0.719** | Slightly lower accuracy but very fast and robust. |

✅ **Winner:** Random Forest (accuracy > 0.80 > threshold 0.75)

---

## 🧪 Step 3 — Test Set Evaluation

| Metric | Value | Interpretation |
|---------|--------|----------------|
| **Accuracy** | **0.827** | Meets ≥ 0.75 target |
| **Precision (Smart)** | High | Few false Ultra predictions |
| **Recall (Smart)** | **0.94** | Detects almost all Smart users |
| **Recall (Ultra)** | **0.57** | Misses ~43 % of Ultra users |

### 🔍 Error Analysis
- **False Negatives (Ultra → Smart)**  
  → Potential **revenue loss**, since high-usage customers might be recommended the cheaper plan.  
- **False Positives (Smart → Ultra)**  
  → Minor impact; may cause **customer dissatisfaction** if they feel overcharged.

---

## 🧠 Step 4 — Sanity Check (“Control” Experiment)

| Model | Description | Accuracy (TEST) |
|--------|-------------|-----------------|
| **Dummy Classifier** | Always predicts “Smart” (majority class) | **0.694** |
| **Random Forest (shuffled labels)** | X → y relationship destroyed | **0.722** |
| **Final Random Forest** | Trained with correct labels | **0.827** |

### Interpretation
- **Baseline (0.694):** Expected accuracy from guessing the majority class (~69 % Smart).  
- **Shuffled RF (0.722):** Learns no true pattern — performs like Dummy.  
- **Final RF (+13 pp over baseline):** Captures **real behavioral signal** between variables and target.

✅ **Sanity test confirms the model is learning genuine relationships** rather than memorizing noise or data leaks.

---

## 📈 Key Insights
1. **Usage patterns** (minutes, messages, data) provide strong signal for plan classification.  
2. **Random Forest** offers the best trade-off between accuracy and overfitting control.  
3. **Business interpretation:**  
   - Targeting customers similar to “Ultra” profiles can **maximize revenue**.  
   - Periodic retraining recommended as user habits evolve.

---

## 💡 Business Impact
- **Decision support:** automate personalized plan recommendations.  
- **Cost savings:** reduce manual reviews and mismatched plans.  
- **Revenue growth:** identify users likely to benefit from Ultra upgrades.

---

## 🧰 Tools and Libraries
- **Python**, **Pandas**, **NumPy**, **scikit-learn**, **Matplotlib**
- Models: `DecisionTreeClassifier`, `RandomForestClassifier`, `LogisticRegression`
- Validation: train/valid/test split + sanity check

---

## 🧾 Deliverables
- Cleaned and split dataset  
- Model comparison and hyperparameter tuning  
- Final model with test accuracy ≈ 0.83  
- Sanity test proving model reliability  
- Business interpretation of classification results

---

## 👨‍💻 Author
**Diego Francisco Domínguez Aguilar**  
_Data Science Bootcamp – TripleTen (2025)_  
