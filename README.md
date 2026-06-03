# Iris Flower Classification using K-Nearest Neighbors (KNN) 🌸

A machine learning project that classifies Iris flower species using the K-Nearest Neighbors (KNN) algorithm. The model is trained on the famous Iris dataset and evaluated using accuracy metrics and a confusion matrix heatmap.

## 📖 Overview

This project demonstrates the basic workflow of a supervised machine learning classification task:

* Loading and exploring a dataset
* Splitting data into training and testing sets
* Training a KNN classifier
* Making predictions
* Evaluating model performance
* Visualizing results with a confusion matrix

The Iris dataset is one of the most well-known datasets in machine learning and contains measurements of Iris flowers from three different species.

## ✨ Features

* Data loading using Scikit-learn
* Dataset exploration using Pandas
* Train-test data splitting
* K-Nearest Neighbors (KNN) classification
* Accuracy evaluation
* Classification report generation
* Confusion matrix visualization
* Reproducible results using `random_state`

## 🛠️ Technologies Used

* Python 3
* Pandas
* Scikit-learn
* Matplotlib

## 📊 Dataset Information

The Iris dataset contains:

* 150 flower samples
* 4 features:

  * Sepal Length
  * Sepal Width
  * Petal Length
  * Petal Width
* 3 classes:

  * Setosa
  * Versicolor
  * Virginica

## 🚀 How to Run

### Install Required Libraries

```bash
pip install pandas scikit-learn matplotlib
```

### Run the Program

```bash
python iris_classifier.py
```

## 📈 Model Performance

The model is evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix Heatmap

### Confusion Matrix

Add your saved confusion matrix image to the repository as:

```text
confusion_matrix.png
```

Then the image will appear below:

![Confusion Matrix](confusion_matrix.png)

## 🧠 Concepts Demonstrated

* Machine Learning
* Supervised Learning
* Classification
* K-Nearest Neighbors (KNN)
* Data Analysis
* Model Evaluation
* Confusion Matrix Visualization

## 📂 Project Structure

```text
iris-flower-classification/
│
├── iris_classifier.py
├── confusion_matrix.png
└── README.md
```

## 🔮 Future Improvements

* Hyperparameter tuning
* Cross-validation
* Comparison with other classification algorithms
* Additional data visualizations
* Model deployment as a web application
