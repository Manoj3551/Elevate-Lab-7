# 🧠 Task 7 – Support Vector Machines (SVM)

### 🎯 Objective
To implement and understand Support Vector Machines (SVM) for **binary classification**, compare **linear** vs **non-linear (RBF)** kernels, and perform **hyperparameter tuning**.

---

### 🧰 Tools & Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

---

### 📊 Dataset
Used the **Breast Cancer Dataset** available in Scikit-learn.  
It contains medical data used to classify tumors as **benign** or **malignant**.

---

### ⚙️ Steps Performed

1. **Loaded Dataset** using `load_breast_cancer()` from sklearn.
2. **Preprocessed Data** – handled scaling and train-test splitting.
3. **Trained Linear SVM** and evaluated model accuracy.
4. **Trained RBF SVM** to handle non-linear data.
5. **Tuned Hyperparameters (C, gamma)** using `GridSearchCV`.
6. **Visualized Decision Boundaries** (for 2D dataset).
7. **Evaluated Model** using accuracy, confusion matrix, and classification report.

---

### 🧪 Results
| Model | Accuracy |
|--------|-----------|
| Linear SVM | ~96% |
| RBF SVM | ~98% |
| Tuned RBF SVM | ~99% |

---

### 📉 Visualization
- **Confusion Matrix**
- **Decision Boundary (2D)**
- **Kernel Comparison**

---

### 🧠 Interview Questions

1. **What is a support vector?**  
   Points closest to the decision boundary that help define the separating hyperplane.

2. **What does the C parameter do?**  
   Controls the trade-off between maximizing margin and minimizing classification error.

3. **What are kernels in SVM?**  
   Functions that transform data into higher dimensions to make it separable.

4. **Difference between Linear and RBF Kernel?**  
   - Linear: Works for linearly separable data.  
   - RBF: Maps data into higher dimension using Gaussian function for non-linear separation.

5. **Advantages of SVM**  
   - Effective in high-dimensional spaces  
   - Works well when number of dimensions > samples  
   - Memory efficient (uses subset of training points)

6. **Can SVM be used for regression?**  
   Yes, through **Support Vector Regression (SVR)**.

7. **What happens when data is not linearly separable?**  
   The **kernel trick** is used to project data into higher-dimensional space.

8. **How is overfitting handled in SVM?**  
   By tuning **C** (regularization) and **gamma** parameters.

---

### 📂 Folder Structure
Task7_SVM/
│
├── task7.ipynb
├── README.md
├── dataset.csv 

