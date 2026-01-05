# Agriculture Yield Prediction using Linear Regression & SGD

## 📌 Project Overview
This project demonstrates the application of **Linear Regression** on agricultural data to analyze the relationship between **rainfall** and **crop yield**. The model is trained using both the **closed-form solution** and **Stochastic Gradient Descent (SGD)**.

The notebook also explores:
- Different learning rates
- Mini-Batch SGD
- Loss curves
- Evaluation metrics
- Visualization of regression behavior

---

## 📊 Dataset
The dataset contains agricultural records with the following key attributes:
- Rainfall (mm)
- Crop Yield (tons per hectare)

Only numerical features are used to clearly understand linear regression behavior.

---

## ⚙️ Methodology

### 1. Data Preparation
- Selected relevant rows from the dataset
- Chose rainfall as the independent feature
- Crop yield as the target variable

### 2. Linear Regression (Closed-Form)
- Used `LinearRegression` from scikit-learn
- No epochs or learning rate involved
- Solves using the normal equation

### 3. SGD-based Linear Regression
- Implemented using `SGDRegressor`
- Controlled:
  - Learning rate
  - Epochs
- Tested different learning rates (0.1, 0.01, 0.001)

### 4. Manual Gradient Descent
- Implemented gradient descent from scratch
- Plotted loss vs epochs
- Observed convergence behavior

### 5. Mini-Batch SGD
- Used small batches for training
- Compared stability with SGD

---

## 📈 Evaluation Metrics
The models were evaluated using:
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R² Score

---

## 📉 Visualizations
- Scatter plot of rainfall vs yield
- Regression line visualization
- Prediction vs Actual plot
- Effect of learning rate on regression line
- Loss vs epochs curves

---

## 🧠 Key Learnings
- Linear regression assumes linear relationships
- Feature scaling is crucial for gradient descent
- High learning rates cause divergence
- Mini-batch SGD offers stable convergence
- Loss curves help understand optimization behavior

---

## 🚀 Conclusion
This project provides a complete hands-on understanding of linear regression, optimization techniques, and evaluation strategies using a real-world agriculture dataset.

