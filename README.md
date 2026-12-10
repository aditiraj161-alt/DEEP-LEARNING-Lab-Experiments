# DEEP LEARNING LAB EXPERIMENTS

## 1. Introduction

This repository contains the implementation of five Deep Learning laboratory experiments using Python, TensorFlow, Keras, and Scikit-learn.

The experiments demonstrate the application of deep learning techniques for image recognition, text classification, regression, multiclass classification, and the analysis of neural network architecture and hyperparameters.

The primary objective is to understand how neural networks learn from data, perform predictions, and solve different real-world problems through training, validation, and performance evaluation.

## 2. Objectives

- To understand the fundamental concepts and practical applications of Deep Learning.
- To implement neural network models for classification and regression tasks.
- To explore data preprocessing, normalization, model training, and prediction.
- To study activation functions, hidden layers, optimizers, and loss functions.
- To evaluate deep learning models using appropriate performance metrics.
- To visualize model performance using graphs, sample predictions, and confusion matrices.

## 3. Experiments

### Experiment 1: Handwritten Digit Recognition using MNIST

**Objective:** To develop a Deep Learning model capable of recognizing handwritten digits from images.

**Description:**

This experiment uses the MNIST dataset, which consists of grayscale images of handwritten digits ranging from 0 to 9. An Artificial Neural Network is trained to identify the digit represented in each image.

The images are preprocessed by normalizing pixel values and flattening the image dimensions before feeding them into the neural network. The model learns patterns and features from the training images and predicts the digit class for unseen images.

**Key Concepts:**
- Image preprocessing and normalization
- Neural network training
- Dense layers and ReLU activation
- Softmax output layer
- Multiclass image classification

**Evaluation:**
Accuracy, precision, recall, F1-score, and confusion matrix.

### Experiment 2: Email/SMS Spam Classification

**Objective:** To classify text messages as spam or legitimate messages using Deep Learning.

**Description:**

This experiment uses the SMS Spam Collection dataset to build a text classification model. The messages are converted into numerical representations using TF-IDF vectorization, allowing the neural network to process textual information.

The model learns patterns associated with spam and non-spam messages and predicts the category of new messages.

**Key Concepts:**
- Text preprocessing
- TF-IDF vectorization
- Feature extraction
- Binary classification
- Dense neural network layers
- Sigmoid activation and binary cross-entropy

**Evaluation:**
Accuracy, precision, recall, F1-score, and confusion matrix.

### Experiment 3: House Price Prediction using Deep Learning

**Objective:** To predict house prices using a neural network regression model.

**Description:**

This experiment uses the California Housing dataset to estimate house prices based on different housing and geographical features.

The input features are standardized and used to train a neural network regression model. The network learns relationships between the housing attributes and their corresponding price values to generate predictions for unseen data.

**Key Concepts:**
- Data preprocessing and feature scaling
- Regression analysis
- Dense neural network architecture
- ReLU activation
- Linear output layer
- Mean Squared Error loss
- Model training and prediction

**Evaluation:**
Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² score.

### Experiment 4: Flower Classification using the Iris Dataset

**Objective:** To classify Iris flowers into different species using a Deep Learning model.

**Description:**

This experiment uses the Iris dataset, which contains measurements of sepal length, sepal width, petal length, and petal width.

A neural network is trained to classify flowers into three species: Iris-setosa, Iris-versicolor, and Iris-virginica.

The dataset is split into training and testing sets, and the input features are standardized before model training. The trained model predicts the flower species based on the given measurements.

**Key Concepts:**
- Multiclass classification
- Feature preprocessing and standardization
- Dense neural network layers
- ReLU activation
- Softmax output layer
- Categorical prediction

**Evaluation:**
Accuracy, precision, recall, F1-score, and confusion matrix.

### Experiment 5: Effect of Hidden Layers and Hyperparameters on Deep Learning Model Performance

**Objective:** To analyze the effect of neural network architecture and hyperparameter variations on classification performance.

**Description:**

This experiment uses the Breast Cancer Wisconsin dataset to classify tumors as benign or malignant based on numerical cell measurements.

Different neural network configurations are implemented by varying the number of hidden layers, neurons, and learning rates. The models are trained and evaluated to understand how these parameters influence prediction performance.

The experiment demonstrates the importance of model architecture, optimization, and parameter selection in Deep Learning.

**Key Concepts:**
- Neural network architecture
- Hidden layers and neurons
- Hyperparameter tuning
- Learning rate
- Adam optimizer
- Binary classification
- Model performance comparison

**Evaluation:**
Accuracy, precision, recall, F1-score, confusion matrix, and comparison graphs.

## 4. Technologies and Libraries Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Deep Learning Concepts Covered

- Artificial Neural Networks
- Forward propagation
- Neural network training
- Hidden layers and neurons
- Activation functions: ReLU, Sigmoid, and Softmax
- Loss functions
- Optimizers and learning rate
- Classification and regression
- Data preprocessing and feature scaling
- Hyperparameter analysis
- Model evaluation and performance visualization

## 6. Performance Evaluation

Classification experiments are evaluated using:

- **Accuracy:** Measures the proportion of correctly predicted samples.
- **Precision:** Measures the proportion of positive predictions that are correct.
- **Recall:** Measures the proportion of actual positive samples correctly identified.
- **F1-score:** Represents the harmonic mean of precision and recall.
- **Confusion Matrix:** Displays the relationship between actual and predicted classes.

The House Price Prediction experiment is evaluated using regression metrics:

- **MAE:** Average absolute prediction error.
- **MSE:** Average squared prediction error.
- **RMSE:** Square root of the mean squared error.
- **R² Score:** Measures how well the model explains variation in the target values.

## 7. Repository Contents

- `README.md` – Documentation of the Deep Learning experiments.
- `DEEPLEARNINGLAB.ipynb` – Google Colab notebook containing the implementation, training, predictions, visualizations, and evaluation of all five experiments.

## 8. How to Run

1. Open the Google Colab notebook from this repository.
2. Open the notebook in Google Colab.
3. Execute the cells sequentially.
4. Install any required libraries if prompted.
5. Observe the training results, predictions, visualizations, and performance metrics.

## 9. Conclusion

These five laboratory experiments demonstrate the practical application of Deep Learning techniques to different problem domains, including image recognition, text classification, regression, and multiclass classification.

They provide hands-on understanding of neural network construction, model training, preprocessing, prediction, evaluation, and hyperparameter analysis.

The experiments help develop a foundation for applying Deep Learning models to real-world machine learning problems.

## 10. Author

**Course:** Deep Learning Laboratory  
**Program:** B.Tech Computer Science and Engineering (AI & ML)

