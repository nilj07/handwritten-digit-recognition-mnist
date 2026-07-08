# Handwritten Digit Recognition (MNIST)

📌 **Problem Statement**
Classify a given image of a handwritten digit into one of 10 classes (digits 0–9) using the classic MNIST dataset, and compare multiple classification approaches to identify the best-performing model.

📊 **Dataset**
* **Source:** MNIST Dataset
* **Details:** Tens of thousands of 28x28 grayscale images of handwritten digits (0–9), the standard benchmark dataset for computer vision classification tasks.

🛠️ **Approach**
* **EDA:** Visualized sample digit images, checked class distribution, and inspected pixel intensity patterns.
* **Preprocessing:** Normalized pixel values, reshaped images for model input, and split into train/test sets.
* **Modeling & Comparison:** Built and benchmarked multiple classifiers:
    * K-Nearest Neighbors (KNN)
    * Support Vector Machine (SVM)
    * Convolutional Neural Network (CNN)
* **Evaluation:** Compared models on accuracy, confusion matrix, and inference time to determine the best classifier for production use.

📈 **Results**

| Model | Test Accuracy | Notes |
| :--- | :--- | :--- |
| Baseline CNN | ~98.97% | Mild overfitting |
| Regularized CNN (Dropout) | ~99.29% | Best performing / high stability |

**Best model:** Regularized CNN — Selected as the final model. It reached ~99.29% test accuracy with lower validation loss and better training stability than the baseline. Transfer learning was deliberately not used, as MNIST's 28×28 grayscale images don't require high-level pretrained features; a custom CNN is more efficient.

⚠️ **Challenges Faced**
* **Overfitting:** The baseline CNN learned training patterns too quickly. Addressed by adding dropout regularization to improve generalization.
* **Training Instability:** Mitigated by normalizing pixel values before training.
* **Avoiding Unnecessary Complexity:** Evaluated transfer learning but opted for a lightweight, task-specific CNN to keep the model efficient while maintaining state-of-the-art accuracy.

🧰 **Tech Stack**
Python · Scikit-learn · TensorFlow/Keras · NumPy · Matplotlib · Google Colab

📁 **Files**
* `Handwritten_Digit_Recognition.ipynb` — Full analysis, model building, and evaluation in a single notebook.

🚀 **How to Run**
1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. The MNIST dataset is loaded automatically via `tensorflow.keras.datasets.mnist` — no manual download required.
3. Run all cells sequentially.
