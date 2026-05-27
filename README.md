# Deep-Neural-Network
Implementation of logistic regression, shallow  and deep neural network from scratch using NumPy, without deep learning frameworks. Models are trained and evaluated on multiple datasets including synthetic and real-world image data.


## Tasks

**Task 1 — Logistic Regression as a Neural Network**  
Built from scratch with forward propagation, binary cross-entropy loss, backpropagation,
and stochastic gradient descent.

**Task 2 — Testing on Blobs and Circles Datasets**  
Evaluated the logistic regression model on linearly separable (Blobs: 98.89% test accuracy)
and non-linearly separable (Circles: ~50%) data, demonstrating the limits of linear classifiers.

**Task 3 — Shallow Neural Network**  
One hidden layer with sigmoid activations. Tested with hidden layer sizes of 2, 4, 6, and 8 nodes
on the same datasets. Also applied to a real-world image classification task (letter recognition).

## Tech Stack

- Python 3.8
- NumPy, Matplotlib, Pandas
- scikit-learn (data splitting and evaluation only)

## Key Results

| Model | Dataset | Test Accuracy |
|---|---|---|
| Logistic Regression | Blobs | 98.89% |
| Logistic Regression | Circles | 40.00% |
| Shallow NN (4 nodes) | Circles | 60.00% |
