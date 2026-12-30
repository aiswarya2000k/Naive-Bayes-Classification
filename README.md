# Naive Bayes Classification

This repository contains two machine learning projects implemented using the **Naive Bayes Classification Algorithm** in Python.

The projects demonstrate how Naive Bayes can be applied to different classification problems, including text classification and diabetes prediction.

## Projects Included

### 1. Text Classification Using Multinomial Naive Bayes

This project classifies text messages into positive and negative categories using the Multinomial Naive Bayes algorithm.

**Technologies Used:**
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

**Key Features:**
- Loads text data from an Excel file.
- Converts positive and negative labels into numerical values.
- Splits the dataset into training and testing data.
- Uses CountVectorizer to convert text into numerical features.
- Applies the Multinomial Naive Bayes classifier.
- Evaluates the model using accuracy, precision, recall, and confusion matrix.

### 2. Pima Diabetes Prediction Using Gaussian Naive Bayes

This project uses the Gaussian Naive Bayes algorithm to classify whether a person has diabetes based on medical and health-related attributes.

**Technologies Used:**
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

**Key Features:**
- Loads the Pima diabetes dataset from an Excel file.
- Selects relevant input features and the target variable.
- Splits the dataset into training and testing data.
- Trains a Gaussian Naive Bayes classifier.
- Predicts diabetes outcomes.
- Evaluates the model using accuracy, precision, recall, confusion matrix, and classification report.
- Performs an individual sample prediction.

## Repository Structure

```text
Naive-Bayes-Classification/
│
├── README.md
│
├── Text-Classification/
│   ├── Naive_Bayes.ipynb
│   └── naivetext.xlsx
│
└── Pima-Diabetes-Classification/
    ├── Naive_Bayes_Pima.ipynb
    └── pima_indiann.xlsx
```

## Installation

Install the required Python libraries:

```bash
pip install pandas numpy scikit-learn openpyxl jupyter
```

## How to Run

1. Clone or download this repository.
2. Open the required project folder.
3. Open the notebook using Jupyter Notebook.
4. Make sure the corresponding Excel dataset is in the same folder as its notebook.
5. Run the notebook cells to execute the classification process.

## Algorithm

Naive Bayes is a supervised machine learning algorithm based on Bayes' Theorem. It is commonly used for classification tasks.

The two projects use:
- **Multinomial Naive Bayes** – Text Classification.
- **Gaussian Naive Bayes** – Pima Diabetes Prediction.

## Author

**K. Aiswarya**

GitHub: https://github.com/aiswarya2000k
