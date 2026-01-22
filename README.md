
---


# Predictive Analysis with Decision Trees

## 📌 Project Overview
Decision Trees are one of the most intuitive and powerful machine learning algorithms used for both **classification** and **regression** tasks.  
This project demonstrates how Decision Trees can be built, optimized, and evaluated using real-world datasets. It also focuses on solving the problem of **overfitting** using **pruning techniques**.

Two datasets are used:
- **Titanic Dataset** – for Classification (Survival Prediction)
- **House Prices Dataset** – for Regression (Price Prediction)

The implementation is done using **Python** and **Scikit-learn** in a Jupyter Notebook.

---

## 🎯 Objectives
- Implement Decision Trees for:
  - Classification  
  - Regression  
- Understand and apply:
  - Entropy  
  - Gini Index  
- Apply pruning techniques to avoid overfitting:
  - Pre-Pruning (Limiting tree depth)  
  - Post-Pruning (Cost Complexity Pruning – `ccp_alpha`)  
- Visualize the Decision Tree structure  
- Analyze Feature Importance  

---

## 📂 Project Structure

```

├── Decision_Tree_Project_With_Your_Datasets.ipynb
├── train_and_test2.csv          # Classification dataset (Titanic)
├── house_prices.csv             # Regression dataset
└── README.md

````

---

## 🛠️ Technologies Used
- Python  
- Jupyter Notebook  
- NumPy  
- Pandas  
- Scikit-learn  
- Matplotlib  

---

## 🧪 Implementation Details

### 1. Classification – Titanic Dataset
- Target Column: `2urvived`
- Algorithm: `DecisionTreeClassifier`
- Criterion: `Entropy`
- Steps:
  - Data loading & cleaning
  - Train-test split
  - Model training
  - Accuracy evaluation
  - Pre-pruning using `max_depth`
  - Post-pruning using `ccp_alpha`
  - Decision Tree visualization
  - Feature importance extraction

### 2. Regression – House Prices Dataset
- Target Column: `Price (in rupees)`
- Algorithm: `DecisionTreeRegressor`
- Steps:
  - Data preprocessing
  - Train-test split
  - Model training
  - Mean Squared Error (MSE) evaluation
  - Pre-pruning using `max_depth`
  - Performance comparison

---

## ✂️ Pruning Techniques

### Pre-Pruning
- Limits the growth of the tree during training.
- Implemented using:
  ```python
  DecisionTreeClassifier(max_depth=5)


### Post-Pruning

* Trains a full tree and then removes unnecessary branches.
* Implemented using Cost Complexity Pruning:

  ```python
  path = clf.cost_complexity_pruning_path(X_train, y_train)
  DecisionTreeClassifier(ccp_alpha=alpha)
  ```

These methods help prevent overfitting and improve generalization.

---

## 📊 Results

* Classification accuracy is compared for:

  * No Pruning
  * Pre-Pruning
  * Post-Pruning
* Regression performance is evaluated using:

  * Mean Squared Error (MSE)
* Feature importance highlights which attributes influence predictions most.
* Tree visualization helps understand decision-making flow.

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone <your-github-repo-url>
   ```
2. Place the CSV files in the same folder as the notebook.
3. Open the notebook:

   ```bash
   jupyter notebook
   ```
4. Run all cells in:

   ```
   Decision_Tree_Project_With_Your_Datasets.ipynb
   ```

---

## 📝 Conclusion

This project demonstrates the complete lifecycle of Decision Tree modeling, from data preprocessing to optimization using pruning.
It provides a clear understanding of:

* How entropy and splits work
* How overfitting occurs
* How pruning improves model performance

The project serves as a practical guide for applying Decision Trees in real-world predictive analytics tasks.

---

## 🔮 Future Enhancements

* Compare with Random Forest and Gradient Boosting
* Hyperparameter tuning using GridSearchCV
* Add cross-validation
* Deploy the model using a web interface

```

