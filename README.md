readme = """# Iris Flower Classification

A machine learning classification project that predicts Iris flower species using three algorithms.

## Algorithms Used

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

## Dataset

The Iris dataset contains flower measurements:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target classes: Setosa, Versicolor, and Virginica.

## Project Workflow

1. Data loading and exploration
2. Data preprocessing and label encoding
3. Exploratory Data Analysis (EDA)
4. Train-test split
5. Feature scaling
6. Model training and evaluation
7. Model comparison and confusion matrices

## Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open `Iris_flower.ipynb` in Jupyter Notebook.
4. Run the cells in order.
"""

with open("README.md", "w", encoding="utf-8") as file:
    file.write(readme)

print("README.md created successfully!")
