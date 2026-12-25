# Lab 04 – Beyond the Perceptron: Exploring the Power of Multi-Layer Perceptrons

## Student Information

| Field | Details |
|---|---|
| Name | Monish Kumar T K |
| University Roll Number | CB.SC.P2CSE26036 |
| Programme | M.Tech. Computer Science and Engineering |
| Course | 26CS738 – Deep Learning |
| Laboratory | Lab 04 |

---

## 1. Objective

The objective of this laboratory is to understand how Multi-Layer Perceptrons (MLPs) overcome the limitations of single-layer Perceptrons by introducing hidden layers and nonlinear activation functions.

This laboratory investigates nonlinear classification problems, decision boundaries, handwritten digit recognition, model capacity, overfitting and generalisation.

## 2. Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## 3. Laboratory Exercises

### Exercise 1 – Can an MLP Solve What a Perceptron Cannot? (XOR)

**Objective:** Understand why a single-layer Perceptron cannot solve the XOR problem and how an MLP overcomes this limitation.

**Implementation:**
- Created the XOR dataset with two input features and one output.
- Implemented a single-layer Perceptron.
- Implemented MLP models with 2, 4 and 8 hidden neurons.
- Compared predictions and classification accuracy.
- Visualised the nonlinear decision boundary.

**Observation:**

A single-layer Perceptron cannot correctly classify the XOR dataset because it is not linearly separable. An MLP uses hidden layers and nonlinear activation functions to learn the required decision boundary.

### Exercise 2 – Discovering Nonlinear Decision Boundaries

**Objective:** Investigate how MLPs learn nonlinear decision boundaries using synthetic datasets.

**Datasets:**
- Make Moons
- Make Circles

**Model Architectures:**

| Model | Architecture |
|---|---|
| MLP A | 2 → 4 → 1 |
| MLP B | 2 → 8 → 1 |
| MLP C | 2 → 8 → 8 → 1 |
| MLP D | 2 → 32 → 32 → 1 |

**Implementation:**
- Generated and visualised both datasets.
- Split data into training and testing sets.
- Applied StandardScaler for feature scaling.
- Trained Logistic Regression as a baseline.
- Trained four MLP architectures.
- Compared training and testing accuracy.
- Visualised learned decision boundaries.

**Observation:**

Logistic Regression is limited by its linear decision boundary, whereas MLPs can learn nonlinear patterns. Network depth and width influence learning capacity and generalisation.

### Exercise 3 – MLP for Handwritten Digit Recognition

**Objective:** Apply an MLP to a practical multiclass classification problem using handwritten digit images.

**Dataset:** Scikit-learn Handwritten Digits Dataset (`load_digits()`).

The dataset contains:
- 1,797 handwritten digit images.
- 10 classes (digits 0–9).
- Image dimensions of 8 × 8 pixels.
- 64 input features per image.

**MLP Architecture:**

| Layer | Configuration |
|---|---|
| Input | 64 features |
| Hidden Layer 1 | 128 neurons, ReLU |
| Hidden Layer 2 | 64 neurons, ReLU |
| Output | 10 neurons, Softmax |

**Implementation:**
- Loaded and inspected the handwritten digits dataset.
- Visualised representative digit images.
- Flattened images into 64-dimensional feature vectors.
- Normalised pixel values.
- Created stratified training, validation and testing datasets.
- Trained Logistic Regression as a baseline.
- Implemented and trained an MLP.
- Evaluated accuracy, macro precision, recall and F1-score.
- Generated a confusion matrix.
- Visualised correctly and incorrectly classified digits.

**Observation:**

The MLP learns nonlinear relationships between pixel features and can classify handwritten digits into multiple classes. Misclassified examples reveal challenges caused by handwriting variations and similar digit shapes.

### Exercise 4 – Understanding Model Capacity, Overfitting and Generalisation

**Objective:** Investigate how network size and depth influence model performance and generalisation.

**Architectures:**

| Experiment | Hidden Layer Configuration |
|---|---|
| A | 1 layer: 8 neurons |
| B | 1 layer: 64 neurons |
| C | 2 layers: 128, 64 neurons |
| D | 3 layers: 256, 128, 64 neurons |

**Implementation:**
- Used the handwritten digits dataset from Exercise 3.
- Trained four different MLP architectures.
- Calculated trainable parameters.
- Recorded training, validation and testing accuracy.
- Recorded training and validation loss.
- Measured training time.
- Compared performance using graphs and a results table.

**Observation:**

Increasing model capacity does not always improve test performance. Larger networks can learn complex patterns but may also overfit. Training and validation curves help identify overfitting and understand generalisation.

---

## 4. Results and Visualisations

Important experimental plots and output files are stored in the `results/` directory.

| File | Description |
|---|---|
| `xor_boundary.png` | XOR nonlinear decision boundary |
| `moons_boundary.png` | Two Moons decision boundary |
| `circles_boundary.png` | Circles decision boundary |
| `confusion_matrix.png` | Digit classification confusion matrix |
| `experiment_results.csv` | Model capacity experiment results |

Additional plots include:
- Digit model comparison.
- Correctly and incorrectly classified digits.
- Training and validation loss curves.
- Model capacity accuracy and loss comparisons.

## 5. Learning Outcomes

After completing this laboratory, I learned to:

1. Understand the limitations of single-layer Perceptrons.
2. Explain the importance of hidden layers and nonlinear activation functions.
3. Implement and train MLP models using TensorFlow/Keras.
4. Visualise and interpret nonlinear decision boundaries.
5. Apply MLPs to multiclass handwritten digit classification.
6. Investigate the effects of network width, depth and model capacity.
7. Analyse training performance, overfitting and generalisation.

## 6. Conclusion

This laboratory demonstrated how Multi-Layer Perceptrons overcome the limitations of single-layer Perceptrons by using hidden layers and nonlinear activation functions.

Through XOR, Moons, Circles and handwritten digit recognition experiments, I explored the ability of MLPs to learn complex patterns and nonlinear decision boundaries.

The architecture comparison highlighted the importance of model capacity, training performance, overfitting and generalisation. Overall, this laboratory provided practical understanding of neural network architecture and deep learning classification techniques.

## 7. References

- TensorFlow Documentation: https://www.tensorflow.org/
- Keras Documentation: https://keras.io/
- Scikit-learn Documentation: https://scikit-learn.org/
- NumPy Documentation: https://numpy.org/
- Matplotlib Documentation: https://matplotlib.org/

## 8. AI Assistance Disclosure

AI coding assistance was used to support code development, debugging and conceptual explanations. The implementation was executed and the experimental results were reviewed and interpreted by the student.

---

**Course:** 26CS738 – Deep Learning  
**Laboratory:** Lab 04  
**Student:** Monish Kumar T K  
**University Roll Number:** CB.SC.P2CSE26036