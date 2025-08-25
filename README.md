# Machine Learning & Deep Learning Projects  

This repository contains 6 projects implemented using **PyTorch**, **TensorFlow**, and **scikit-learn**.  
Each project focuses on a different dataset and task, ranging from computer vision to NLP and regression.  

---

## Projects Overview  

### 1. MNIST Digit Classification  
- **Dataset:** `torchvision.datasets.MNIST`  
- **Model:** CNN (Conv2d → ReLU → MaxPool → FC)  
- **Task:** Classify handwritten digits (0–9)  
- **Metric:** Accuracy  

---

### 2. CIFAR-10 Image Classification  
- **Dataset:** `torchvision.datasets.CIFAR10`  
- **Model:** CNN (Conv2d → ReLU → MaxPool → FC)  
- **Task:** Classify images into 10 categories  
- **Metric:** Accuracy  

---

### 3. Sentiment Analysis (IMDB Reviews)  
- **Dataset:** `torchtext.datasets.IMDB`  
- **Model:** LSTM / RNN  
- **Task:** Predict sentiment of a movie review (positive/negative)  
- **Metric:** Accuracy  

---

### 4. Fashion-MNIST Classification  
- **Dataset:** `torchvision.datasets.FashionMNIST`  
- **Model:** CNN  
- **Task:** Classify clothing items (shirts, shoes, bags, etc.)  
- **Metric:** Accuracy  

---

### 5. House Price Prediction (Regression)  
- **Dataset:** `sklearn.datasets.fetch_california_housing`  
- **Model:** Feedforward Neural Network  
- **Task:** Predict house prices from features  
- **Metric:** MSE (Mean Squared Error)  

---

### 6. Music Genre Prediction (Decision Trees)  
- **Dataset:** Custom / preprocessed dataset (features: age, gender, preferences, etc.)  
- **Model:** Decision Tree Classifier (`sklearn.tree.DecisionTreeClassifier`)  
- **Task:** Predict music genre preference  
- **Metric:** Accuracy  

---

## Setup & Usage  
1. Clone the repository:  
   ```bash
   git clone https://github.com/YourUsername/ML_DL_Projects.git
   cd ML_DL_Projects
   ```
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
3. Open any notebook in Jupyter or VS Code to explore the project.  

---

## Technologies Used  
- PyTorch (deep learning models)  
- TensorFlow/Keras (neural networks)  
- scikit-learn (classical ML algorithms)  
- torchvision / torchtext (datasets & preprocessing)  

---

Created by Mona Hejazi  
