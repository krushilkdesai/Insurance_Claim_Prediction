# Insurance_Claim_Prediction


## 📘 Project Overview
The **Insurance Claim Prediction** project focuses on predicting whether a customer will file an insurance claim based on their demographic, policy, and vehicle-related information.  
By applying various **machine learning algorithms**, this project helps insurance companies identify potential claimants, optimize risk assessment, and design better premium strategies.

---

## 🎯 Objective
- Predict the **likelihood** of a customer making an insurance claim.  
- Compare and evaluate multiple **classification models**.  
- Perform **hyperparameter tuning** to identify the most accurate model.  
- Generate insights to support **data-driven decision-making** in the insurance sector.

---

## 📂 Dataset Description
The dataset contains customer-related attributes that influence insurance claims.

| Feature | Description |
|----------|--------------|
| **Age** | Age of the customer |
| **Gender** | Gender of the customer (Male/Female) |
| **Region_Code** | Encoded region of the customer |
| **Vehicle_Age** | Age of the customer’s vehicle |
| **Vehicle_Damage** | Indicates if the vehicle was damaged previously |
| **Previously_Insured** | Whether the customer already has insurance |
| **Annual_Premium** | Yearly premium paid by the customer |
| **Vintage** | Number of days the customer has been associated with the company |
| **Response** | Target variable (1 = Claimed, 0 = Not Claimed) |

---

## 🧹 Data Preprocessing
1. Checked for missing values and handled them appropriately.  
2. Encoded categorical variables using label encoding and mapping.  
3. Scaled numerical features with **StandardScaler** for model consistency.  
4. Split the dataset into **training (80%)** and **testing (20%)** sets.

---

## 📊 Exploratory Data Analysis (EDA)
Performed in-depth EDA to understand relationships between features:
- Visualized distributions of numerical attributes (`Age`, `Annual_Premium`, etc.)  
- Analyzed the correlation between `Vehicle_Damage`, `Previously_Insured`, and `Response`  
- Created bar plots, boxplots, and heatmaps using **Matplotlib** and **Seaborn**

---

## ⚙️ Model Building
Implemented and compared multiple machine learning classification algorithms:

1. **Decision Tree Classifier**  
2. **Random Forest Classifier**  
3. **XGBoost Classifier**  
4. **Gradient Boosting Classifier**

Each model was fine-tuned using **hyperparameter tuning** techniques such as grid search and manual optimization.

---


🏆 **Best Performing Model:**  
✅ **Gradient Boosting Classifier** achieved the highest accuracy of **98.37%** after hyperparameter tuning.

---

## 📈 Model Evaluation
Models were evaluated using:
- **Accuracy Score**  
- **Precision, Recall, and F1-score**  
- **Confusion Matrix**  
- **ROC-AUC Curve**  

These metrics helped measure how well the models performed on unseen test data.

---

## 💡 Key Insights
- Customers with **previous vehicle damage** are more likely to make a claim.  
- Those who are **not previously insured** show a higher probability of claiming.  
- The **Gradient Boosting** model provides the best balance between bias and variance, making it the most reliable model for production use.

---

## 🧠 Technologies Used
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, XGBoost  
- **Environment:** Jupyter Notebook / VS Code  
- **Deployment (Optional):** Flask API  

---
