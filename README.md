# 🚀 Support Vector Machine (SVM) Classifier with GridSearchCV

This project demonstrates the use of **Support Vector Machines (SVM)** for **classification** on the **Bank Marketing dataset**. The implementation includes **data preprocessing, hyperparameter tuning with GridSearchCV, K-Fold Cross Validation, model training, and evaluation** – all inside a Jupyter Notebook / Python script.

---

## 📌 Features

* Apply **Support Vector Machine (SVM)** for classification
* Perform **train-test split** on the dataset
* Use **GridSearchCV** with **K-Fold Cross Validation** for hyperparameter tuning
* Select the **best model parameters** (`C`, `kernel`)
* Evaluate performance using **accuracy score**

---

## 📂 Project Structure

```
MLO-SVM-Bank-Marketing-Classifier-ML/
│── data/
│    └── Bank.CSV                          # Bank dataset (classification)
│── svm_gridsearch_bank.ipynb              # Jupyter Notebook version
│── requirements.txt                       # Dependencies
│── README.md                              # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/MLO-SVM-Bank-Marketing-Classifier-ML.git
cd MLO-SVM-Bank-Marketing-Classifier-ML

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

Open the notebook or run the Python script:

```bash
jupyter notebook MLO-SVM-Bank-Marketing-Classifier-ML.ipynb

```

The project will:

* Load the **Bank Marketing dataset**
* Split data into training and testing sets
* Train SVM with different hyperparameters using GridSearchCV
* Print the **best parameters and CV score**
* Evaluate model accuracy on the test set

---

## 📊 Example Output

```
Best Parameters: {'C': 1, 'kernel': 'linear'}
Best CV Accuracy: 0.90
```

---

## 🛠️ Tech Stack

* Python 3.8+
* pandas, numpy
* scikit-learn

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
