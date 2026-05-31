# 🤖 Machine Learning Algorithms — Practice Notebook

A hands-on practice notebook covering core supervised and unsupervised machine learning algorithms using real-world datasets from Kaggle.

---

## 📚 Contents

### Supervised Learning — Classification
> **Dataset:** [Titanic Dataset](https://www.kaggle.com/datasets/azeembootwala/titanic/data)

| Algorithm | Description |
|---|---|
| **k-Nearest Neighbors (kNN)** | Classifies passengers based on proximity to k nearest neighbors |
| **Naive Bayes** | Probabilistic classifier using Gaussian distribution |
| **Logistic Regression** | Linear model for binary classification |
| **Support Vector Machine (SVM)** | Finds optimal hyperplane to separate classes |
| **Neural Network** | Multi-layer dense network with sigmoid output for binary classification |

### Supervised Learning — Regression
> **Dataset:** [Student Performance Dataset](https://www.kaggle.com/code/mohamedredaibrahim/student-performance-dataset/input)

| Algorithm | Description |
|---|---|
| **Linear Regression** | Predicts final student grade (G3) from academic/demographic features |
| **Neural Network (Regression)** | Single-layer dense network trained with MSE loss |

### Unsupervised Learning
> **Dataset:** [Mall Customers Dataset](https://www.kaggle.com/datasets/kandij/mall-customers)

| Algorithm | Description |
|---|---|
| **K-Means Clustering** | Groups customers by annual income and age |
| **PCA (Principal Component Analysis)** | Dimensionality reduction from 2D to 1D |

---

## 🛠️ Tech Stack

- **Python**
- **NumPy & Pandas** — data manipulation
- **Matplotlib & Seaborn** — data visualization
- **scikit-learn** — ML algorithms, preprocessing, and evaluation
- **TensorFlow / Keras** — neural network models

---

## 🚀 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. Install dependencies
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
   ```

3. Download the datasets from Kaggle and place them in the project directory:
   - `train_data.csv` — Titanic dataset
   - `student_data.csv` — Student Performance dataset
   - `Mall_Customers.csv` — Mall Customers dataset

4. Open and run the notebook
   ```bash
   jupyter notebook ML.ipynb
   ```

---

## 📊 Evaluation Metrics

- **Classification:** Precision, Recall, F1-Score (via `classification_report`)
- **Regression:** R² Score, MSE, MAE
- **Clustering:** Visual inspection via scatter plots

---

## 📁 Project Structure

```
📦 project-root
 ┣ 📓 ML.ipynb
 ┣ 📄 train_data.csv
 ┣ 📄 student_data.csv
 ┣ 📄 Mall_Customers.csv
 ┗ 📄 README.md
```
