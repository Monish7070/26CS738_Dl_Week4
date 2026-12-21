# Lab 04 – Beyond the Perceptron: Exploring the Power of Multi-Layer Perceptrons

**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. CSE  
**Laboratory:** Lab 04  
**Submission mode:** Individual submission through GitHub Fork-and-Pull-Request

## 1. Lab motivation

In the previous laboratory, you explored the Perceptron and its ability to learn a linear decision boundary. Many real-world relationships, however, are nonlinear. A single-layer Perceptron cannot solve problems such as XOR using the original input representation.

This laboratory investigates how a **Multi-Layer Perceptron (MLP)** overcomes this limitation through hidden layers and nonlinear activation functions. You will explore synthetic datasets and then apply an MLP to a practical multiclass classification problem.

> **Central question:** How does introducing hidden layers transform the learning capability of a neural network?

You may use **TensorFlow/Keras or PyTorch**. You are not required to implement the exercises in both frameworks.

## 2. Learning outcomes

By completing this laboratory, you should be able to:

1. Explain why a single-layer Perceptron cannot solve certain nonlinear classification problems.
2. Explain the roles of hidden layers and nonlinear activation functions in an MLP.
3. Implement and train an MLP using TensorFlow/Keras or PyTorch.
4. Visualise and interpret nonlinear decision boundaries.
5. Apply an MLP to a multiclass classification problem.
6. Investigate the effects of network width, depth and model capacity.
7. Analyse training performance, generalisation and overfitting.

## 3. Framework and implementation requirements

Choose **one** of the following frameworks:

- TensorFlow/Keras
- PyTorch

You may use Scikit-learn for dataset generation, data splitting, baseline models and evaluation metrics.

Document the following in your notebook:

- Framework and version.
- Model architecture and number of trainable parameters.
- Activation functions.
- Loss function and optimiser.
- Learning rate, batch size and number of epochs.
- Data preprocessing and train/validation/test split.
- Random seed and other relevant reproducibility settings.

You are free to organise your code and define helper functions as appropriate. Your notebook must make the experimental procedure understandable and reproducible.

---

## 4. Laboratory exercises

### Exercise 1 – Can an MLP solve what a Perceptron cannot? (XOR)

**Objective:** Investigate the limitation of a single-layer Perceptron and examine how a hidden layer with nonlinear activation enables an MLP to learn the XOR relationship.

**Dataset:**

| Input 1 | Input 2 | Target |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Tasks:**

1. Implement a single-layer model with two inputs and one output.
2. Train it on XOR and record its predictions.
3. Implement an MLP with one hidden layer and a nonlinear activation function.
4. Experiment with hidden-layer sizes of 2, 4 and 8 neurons.
5. Compare predictions and classification performance.
6. Visualise decision boundaries wherever meaningful.
7. Explain why increasing epochs or changing the learning rate cannot remove the fundamental limitation of a linear decision boundary.

**Questions for analysis:**

- Why is XOR not linearly separable?
- What role does the hidden layer play?
- Why is a nonlinear activation function important?
- Does increasing the number of hidden neurons always improve the result?
- Can different initialisations lead to different learned parameters or outcomes?

### Exercise 2 – Discovering nonlinear decision boundaries

**Objective:** Investigate how an MLP learns nonlinear decision boundaries on synthetic datasets.

**Datasets:** Use Scikit-learn's `make_moons()` and `make_circles()`.

**Tasks:**

1. Generate both datasets and visualise their class distributions.
2. Split each dataset into training and testing sets.
3. Train Logistic Regression as a linear baseline.
4. Train MLPs using at least the following configurations:

| Model | Architecture |
|---|---|
| MLP A | 2 → 4 → 1 |
| MLP B | 2 → 8 → 1 |
| MLP C | 2 → 8 → 8 → 1 |
| MLP D | 2 → 32 → 32 → 1 |

5. Use a nonlinear activation function in the hidden layers.
6. Plot the learned decision boundaries.
7. Compare training and testing performance.
8. Comment on the effect of network width and depth.

You may modify the architectures, but document the changes and explain why you made them.

**Questions for analysis:**

- Why does Logistic Regression struggle with these datasets?
- How does the MLP construct a nonlinear decision boundary?
- Does a deeper network necessarily outperform a shallower network?
- Can a very large network produce an unnecessarily complex decision boundary?
- How do training and testing results differ?

### Exercise 3 – MLP for handwritten digit recognition

**Objective:** Apply an MLP to a practical multiclass classification problem.

**Dataset:** Use Scikit-learn's `load_digits()` dataset. It contains grayscale images of handwritten digits from 0 to 9. Each image is 8 × 8 pixels and can be represented as a 64-dimensional feature vector.

**Suggested architecture:**

| Layer | Configuration |
|---|---|
| Input | 64 features |
| Hidden layer 1 | 128 neurons, ReLU |
| Hidden layer 2 | 64 neurons, ReLU |
| Output | 10 neurons, Softmax or framework-equivalent logits |

This is a suggested starting architecture, not a mandatory architecture.

**Tasks:**

1. Load the dataset and inspect its dimensions, labels and class distribution.
2. Visualise representative images.
3. Flatten the images into 64-dimensional feature vectors.
4. Apply appropriate feature scaling or normalisation.
5. Create a stratified training and testing split. If you use a validation set, document how it was obtained.
6. Train a Logistic Regression baseline.
7. Implement and train an MLP using TensorFlow/Keras or PyTorch.
8. Evaluate both models using accuracy, macro-averaged precision, recall and F1-score, and a confusion matrix.
9. Display examples of correctly and incorrectly classified digits.
10. Compare Logistic Regression and MLP performance.

**Questions for analysis:**

- Which digit classes are most frequently confused?
- Does the MLP outperform Logistic Regression on this dataset?
- What do the misclassified examples reveal about the task?
- What information may be lost when an image is flattened?
- Why might a CNN be more suitable for image data?

### Exercise 4 – Understanding model capacity, overfitting and generalisation

**Objective:** Investigate how network size and depth influence model performance and generalisation. Use the handwritten digit dataset from Exercise 3.

**Suggested experiments:**

| Experiment | Hidden-layer configuration |
|---|---|
| A | 1 layer: 8 neurons |
| B | 1 layer: 64 neurons |
| C | 2 layers: 128, 64 neurons |
| D | 3 layers: 256, 128, 64 neurons |

For each configuration, record:

- Number of trainable parameters.
- Training accuracy.
- Validation accuracy, if a validation set is used.
- Test accuracy.
- Training loss.
- Validation loss, if applicable.
- Training time.

If time permits, investigate dropout, L2 regularisation or weight decay, early stopping, or training with a smaller subset of the data.

**Questions for analysis:**

- Does increasing model capacity always improve test performance?
- How can you identify overfitting from training and validation curves?
- What is the difference between model capacity and generalisation?
- Which regularisation strategy did you investigate, and what did you observe?

---

## 5. Experimental reporting requirements

Your notebook must contain the following sections:

1. Problem statement and objectives.
2. Dataset description and exploratory analysis.
3. Preprocessing and experimental setup.
4. Model architecture and implementation.
5. Training procedure and hyperparameters.
6. Results and visualisations.
7. Comparative analysis.
8. Observations and conclusions.
9. References and AI-assistance disclosure.

Do not report only the final accuracy. Explain what the results reveal about the learning capability and limitations of MLPs.

Where you compare models, use the same data split and consistent preprocessing. State any differences in training configuration that may affect the comparison.

All plots must have meaningful titles, axis labels and legends where appropriate. Execute all relevant notebook cells before submission.

### Suggested result files

Save important plots and result files in a `results/` directory within your individual submission folder. Examples include:

- XOR decision boundary.
- Two Moons decision boundaries.
- Circles decision boundaries.
- Training and validation loss curves.
- Confusion matrix.
- Correctly and incorrectly classified digit examples.
- Experiment comparison table or CSV file.

You may include additional plots that help explain your findings.

## 6. GitHub submission procedure

This laboratory uses an individual **Fork-and-Pull-Request** workflow.

1. Open the instructor's Week 4 repository.
2. Fork the repository to your GitHub account.
3. Clone your fork or use GitHub's web interface.
4. Create a folder under `submissions/` using your university roll number.
5. Add your notebook and student-level README inside that folder.
6. Add result plots and experiment files in a `results/` subfolder, where applicable.
7. Commit and push your changes to your fork.
8. Create a Pull Request from your fork to the instructor's original repository.
9. Complete the Pull Request template and submit it for review.

### Required folder structure

Replace `<YOUR_ROLL_NUMBER>` with your actual university roll number.

```text
submissions/
└── <YOUR_ROLL_NUMBER>/
    ├── README.md
    ├── Lab_04.ipynb
    └── results/
        ├── xor_boundary.png
        ├── moons_boundary.png
        ├── circles_boundary.png
        ├── confusion_matrix.png
        └── experiment_results.csv
```

The result filenames above are illustrative. Include the files relevant to the experiments you completed.

### Submission rules

- This is an **individual laboratory submission**.
- Submit only your own work in your roll-number folder.
- Do not modify or delete another student's submission.
- Do not upload virtual environments, large temporary files, credentials or unnecessary generated files.
- Ensure that the notebook runs successfully and includes the required outputs.
- Your Pull Request must contain only the files related to your submission.

## 7. Responsible use of AI coding assistants

You may use AI coding assistants as learning and programming aids. However:

- You are responsible for understanding every part of your submitted implementation.
- Verify the correctness of generated code and mathematical operations.
- Do not submit code that you cannot explain.
- Disclose whether and how AI coding assistants were used.
- Be prepared to explain your architecture, training procedure, results and observations during the individual evaluation.

## 8. Evaluation rubric

| Criterion | Marks |
|---|---:|
| XOR implementation and interpretation | 5 |
| Nonlinear decision-boundary experiments | 6 |
| Real-world MLP implementation | 7 |
| Performance evaluation and visualisation | 4 |
| Architecture and hyperparameter investigation | 4 |
| README, reproducibility and individual viva | 4 |
| **Total** | **30** |

The evaluation will consider mathematical understanding, implementation correctness, experimental quality, interpretation of results and your ability to explain the work.

## 9. Final reflection

Conclude your notebook with a short reflection addressing the following:

1. What can an MLP learn that a single-layer Perceptron cannot?
2. What did you observe about the role of hidden layers and nonlinear activation functions?
3. Did increasing network depth or width consistently improve performance?
4. What did the real-world classification experiment teach you about the capabilities and limitations of an MLP?
5. What would you investigate next to improve the model?

**Remember:** The objective of this laboratory is not simply to obtain high accuracy. It is to understand how multilayer networks learn nonlinear relationships, how architecture choices influence their behaviour, and how to evaluate their performance critically.
