# Task 6: K-Nearest Neighbors (KNN) Classification

## 📌 Objective
The objective of this task is to understand and implement the K-Nearest Neighbors (KNN) algorithm for classification problems. The task focuses on distance-based learning, feature normalization, model evaluation, and visualization of decision boundaries.

---

## 📊 Dataset
The Iris dataset was used for this task. It is a multiclass classification dataset containing measurements of iris flowers with three species.

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target:
- Iris species (3 classes)

---

## 🛠️ Steps Performed

### 1. Data Loading
- Loaded Iris dataset using sklearn
- Extracted features and labels

### 2. Train-Test Split
- Split dataset into training and testing sets (80-20)

### 3. Feature Normalization
- Applied StandardScaler to normalize feature values
- Ensured fair distance computation

### 4. Model Training
- Implemented KNN using `KNeighborsClassifier`
- Used K = 3 for base model

### 5. Model Evaluation
- Calculated accuracy score
- Generated confusion matrix

### 6. K Value Experimentation
- Tested K values from 1 to 10
- Plotted K vs Accuracy graph

### 7. Decision Boundary Visualization
- Used first two features for visualization
- Generated mesh grid and plotted classification regions

---

## 📈 Results
- Model Accuracy: **1.0**
- Confusion matrix successfully generated
- K vs Accuracy analysis performed
- Decision boundary visualized

---

## 📂 Project Structure
