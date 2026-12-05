# AIC354-ML-Assignment


## Assignment 3: Implementation and Evaluation of ML Algorithms

---

## Part A – Clustering

### What is Clustering?
Clustering is an **unsupervised machine learning** technique that groups similar data points together without predefined labels. It discovers natural patterns hidden within data.

### K-Means Clustering
- Divides data into K clusters using centroids
- Each point is assigned to the nearest centroid
- Uses the **Elbow Method** to find the best K
- Best for: compact, spherical clusters
- **Example use:** Customer segmentation in e-commerce

### DBSCAN Clustering
- Groups points based on **density**
- Automatically detects outliers (noise points)
- No need to specify K in advance
- Uses **Epsilon (ε)** and **MinPts** parameters
- **Example use:** Geographic complaint mapping

### Hierarchical Clustering
- Builds a **tree-like structure** called a Dendrogram
- Two types: Agglomerative (bottom-up) and Divisive (top-down)
- Number of clusters decided by cutting the dendrogram
- **Example use:** Grouping students by academic performance

![Clustering Diagram](Clustering.png)

---

## Part B – Artificial Neural Networks & Backpropagation

### What is an ANN?
An Artificial Neural Network (ANN) is a computational model inspired by the human brain. It consists of:
- **Input Layer** – receives features (e.g., attendance, marks)
- **Hidden Layers** – process and transform the data
- **Output Layer** – produces the final prediction

### Key Components
- **Weights** – control the importance of each input
- **Bias** – shifts the output of the activation function
- **Activation Functions** – ReLU, Sigmoid, Tanh (add non-linearity)

### Forward Propagation
Input data passes through each layer applying weights, biases, and activation functions to produce a prediction.

### Loss Function
Measures the difference between predicted and actual output. Goal: **minimise the loss**.

### Backpropagation
1. Compute prediction (forward pass)
2. Calculate loss
3. Compute gradients using chain rule
4. Update weights: `w = w - (learning rate × gradient)`
5. Repeat for all training data

### Learning Rate
- **Too high** → overshoots minimum → model diverges
- **Too low** → very slow convergence → gets stuck
- **Optimal** → fast and stable training ✓

![ANN and Backpropagation Diagram](ANN-Backpropagation.png)

---

## Part C – Conceptual Summaries

### Clustering Summary
Clustering groups similar data without labels. K-Means is fast but needs K defined in advance. DBSCAN handles noise and arbitrary shapes. Hierarchical clustering builds a dendrogram for flexible grouping. Real-world use: customer segmentation.

### ANN & Backpropagation Summary
ANNs learn from data using weights, biases, and activation functions. Forward propagation computes predictions. Loss function measures error. Backpropagation traces error backward and gradient descent updates weights to improve accuracy over training iterations.

---

## Files in this Repository
| File | Description |
|------|-------------|
| Assignment-03.pdf | Complete assignment with all answers |
| Clustering.png | Visual diagram of clustering algorithms |
| ANN-Backpropagation.png | Visual diagram of ANN and backpropagation |
| README.md | This file |
