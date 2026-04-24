# Titanic Survival Prediction: A Sophisticated Approach to Missing Data 🚢

## 📌 Project Overview
This project tackles the classic Titanic survival prediction challenge on Kaggle. While many approaches rely on simple data cleaning, this repository focuses on the critical concept of **Data Integrity**. Instead of treating missing values as a nuisance to be deleted, I treated them as a feature-engineering opportunity to enhance model performance.

## 🧠 The Problem: GIGO (Garbage In, Garbage Out)
In many datasets, missing values (NaN/Null) are handled by dropping rows or using simple mean/median imputation. However, this often introduces bias or noise, leading to the "GIGO" effect where the model's output quality is compromised by the poor quality of its input.

## 🛠️ Technical Implementation
Instead of traditional methods, I implemented a **Predictive Imputation** strategy:
- **Feature Engineering:** Analyzed correlations between passenger titles, classes, and survival rates to create new features.
- **Advanced Imputation:** Built a secondary Deep learning model (Regression model) to predict missing `Age` values based on other features, ensuring a more realistic distribution.
- **Modeling:** Used TensorFlow to build and tune the final classification model.

## 📊 Key Results
- **Improved Accuracy:** By moving away from mean-imputation to predictive modeling, the final accuracy became **[80%]**.
- **Data Robustness:** The model demonstrated better generalization on the test set due to higher-quality training data.

## 📚 Technical Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, TensorFlow, .
- **Environment:** Kaggle Notebooks / GitHub.

---

## 💡 The "Tawjihi" Connection (The Archive)
This project is part of my **Knowledge Archive**, where I document the intersections between my practical AI research and my academic studies.

Interestingly, the motivation to document this specific Kaggle project came during my **High School (Tawjihi) IT class**. While we were deep-diving into **SQL and NULL values**, I had a "flashback" to my work on the Titanic dataset. It hit me how the "theoretical NULLs" we discuss in class are the exact same "missing data" challenges that can break a Machine Learning model. 

This project serves as a bridge, showing how academic fundamentals and high-level AI experimentation are two sides of the same coin.

