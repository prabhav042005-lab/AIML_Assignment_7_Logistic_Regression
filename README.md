
# AIML Assignment 7 - Breast Cancer Classification using Logistic Regression

## Aim

To use the Breast Cancer dataset from Scikit-learn to build a binary classification model using Logistic Regression and evaluate it using accuracy, confusion matrix, ROC curve and AUC score.

## Problem Statement

Use the breast cancer dataset from UCI repository or sklearn datasets to build a binary classifier with Logistic Regression. Evaluate using accuracy, confusion matrix and ROC curve.

## Theory

### 1. Logistic Regression

Logistic Regression is a statistical method used for binary classification problems.

It predicts the probability that an input belongs to a particular class, such as malignant or benign.

The output probability lies between 0 and 1.

### 2. When to Use Logistic Regression?

- When the dependent variable is binary.
- When we want to predict the probability of a class.
- When dealing with linearly separable classes.

### 3. Mathematics Behind Logistic Regression

**Linear Function:**

z = w0 + w1x1 + w2x2 + ... + wnxn

**Sigmoid Activation Function:**

sigma(z) = 1 / (1 + e^(-z))

The sigmoid function converts the linear output into a probability between 0 and 1.

### 4. Evaluation Metrics

**Accuracy:**

Proportion of correctly classified instances.

Accuracy = (TP + TN) / (TP + TN + FP + FN)

**Confusion Matrix:**

A table showing:
- True Positive (TP)
- True Negative (TN)
- False Positive (FP)
- False Negative (FN)

**ROC Curve:**

The ROC curve shows the relationship between True Positive Rate and False Positive Rate at different classification thresholds.

**AUC:**

Area Under the Curve measures the model's ability to distinguish between the two classes. A value closer to 1 indicates better discrimination.

## Dataset Information

**Dataset Name:** Breast Cancer Wisconsin Dataset

**Source:** Scikit-learn

**Dataset Loading:** load_breast_cancer()

The dataset contains 569 records and 30 numerical features.

It has two classes:
- Benign
- Malignant

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Workflow

1. Import necessary libraries.
2. Load the Breast Cancer dataset.
3. Separate input features and target labels.
4. Split data into training and testing sets.
5. Standardize numerical features.
6. Train the Logistic Regression model.
7. Make predictions.
8. Calculate accuracy.
9. Display confusion matrix.
10. Plot ROC curve and calculate AUC.

## Project Structure

```text
AIML_Assignment_7_Logistic_Regression/
|
|-- main.py
|-- README.md
```

## Installation

Install the required libraries:

```bash
python -m pip install pandas numpy matplotlib scikit-learn
```

## Execution

Run the program in the VS Code terminal:

```bash
python main.py
```

## Expected Output

- First five records of the dataset.
- Training and testing dataset shapes.
- Logistic Regression training confirmation.
- Predicted class values.
- Accuracy score.
- Confusion matrix.
- Confusion matrix visualization.
- ROC curve.
- AUC score.

## Viva Questions and Answers

### Q1. What is Logistic Regression? Why is it used for binary classification? Give two real-world applications.

Logistic Regression is a supervised machine learning algorithm used for classification.

It predicts the probability of an input belonging to one of two classes.

It is used for binary classification because its sigmoid function produces probabilities between 0 and 1.

Applications:
1. Breast cancer detection.
2. Email spam detection.

### Q2. Differentiate between Linear Regression and Logistic Regression.

| Linear Regression | Logistic Regression |
|---|---|
| Used for predicting continuous values. | Used for classification. |
| Output can be any real number. | Output probability is between 0 and 1. |
| Uses a linear equation. | Uses a sigmoid function. |
| Example: House price prediction. | Example: Disease prediction. |

### Q3. Explain the mathematical working of Logistic Regression and the sigmoid function.

Logistic Regression first calculates a linear combination:

z = w0 + w1x1 + w2x2 + ... + wnxn

Then it applies the sigmoid function:

sigma(z) = 1 / (1 + e^(-z))

The sigmoid function converts the result into a probability between 0 and 1.

A threshold of 0.5 is commonly used to assign the predicted class.

### Q4. What is the decision threshold in Logistic Regression? How does changing 0.5 affect classification?

A decision threshold is the probability value used to assign a class.

The default threshold is 0.5.

- Probability greater than or equal to 0.5: Positive class.
- Probability less than 0.5: Negative class.

Lowering the threshold may increase positive predictions and sensitivity, but can also increase false positives.

Increasing the threshold may reduce positive predictions and false positives, but can increase false negatives.

### Q5. Explain TP, TN, FP and FN with examples.

**True Positive (TP):** The model correctly predicts a malignant tumor as malignant.

**True Negative (TN):** The model correctly predicts a benign tumor as benign.

**False Positive (FP):** The model predicts a benign tumor as malignant.

**False Negative (FN):** The model predicts a malignant tumor as benign.

## Conclusion

In this experiment, we successfully built a binary classification model using Logistic Regression on the Breast Cancer dataset.

The model was evaluated using accuracy, confusion matrix, ROC curve and AUC score.

This experiment demonstrates how Logistic Regression can be used for binary classification problems such as disease detection.
 
## Author

**Name:** Prabhav

**Branch:** B.Tech Computer Science and Engineering

**University:** MIT ADT University, Pune

**Assignment:** 7
