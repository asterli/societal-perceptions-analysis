# Societal Perceptions of Celebrity Attractiveness Analysis

This project explores the relationship between facial attributes and societal perceptions of attractiveness using machine learning models and feature selection methods. Leveraging the **CelebA dataset** (~200k celebrity images with 40 binary attributes), we analyzed how different physical features contribute to whether a person is considered "attractive" by societal standards.

⚠️ **Disclaimer:** This project examines *societal biases* encoded in the dataset and does not aim to define or enforce standards of attractiveness. Results should be interpreted in the context of dataset limitations and cultural biases.

---

## 📌 Project Overview

- **Objective:**  
  Predict whether an individual is considered attractive (binary classification) based on facial attributes.
  
- **Dataset:**  
  [CelebA Dataset](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) — over 200,000 celebrity images labeled with 40 binary attributes (e.g., *Big Nose*, *Heavy Makeup*, *Eyeglasses*).

- **Key Question:**  
  Which facial attributes most strongly influence societal perceptions of attractiveness?

---

## 🧰 Methods

### Feature Selection Techniques
- **Model-Agnostic:**  
  - Chi-Squared  
  - Mutual Information  

- **Model-Based:**  
  - L1 Regularization (Lasso)  
  - Random Forests  
  - Extra Trees  

### Classification Models
- Linear Discriminant Analysis (LDA)  
- Quadratic Discriminant Analysis (QDA)  
- Logistic Regression  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  
- Feedforward Neural Network (Binary Cross-Entropy Loss, PyTorch)

### Neural Network Architecture
- **Input Layer:** 10 most important features (selected per method)  
- **Hidden Layers:** 32 → 16 neurons, ReLU activation  
- **Output Layer:** 1 neuron, Sigmoid activation  
- **Training:** Adam optimizer, LR = 0.001, 50 epochs  

---

## 📊 Results

- **Top Predictive Features (most overlap across methods):**  
  `Heavy Makeup`, `Young`, `Chubby`, `Eyeglasses`, `Wavy Hair`,  
  `Male`, `Pointy Nose`, `Double Chin`, `Oval Face`, `Big Nose`.

- **Best Model + Method Combinations (by F1 Score):**
  - **QDA + Random Forest / Extra Trees** → F1 ≈ 0.763  
  - **Logistic Regression + L1 Regularization (Lasso)** → F1 ≈ 0.757  

- **Observations:**  
  - *Heavy Makeup* and *Young* were the strongest positive predictors.  
  - *Male*, *Chubby*, *Eyeglasses*, *Double Chin*, and *Big Nose* correlated negatively.  
  - Non-linear models (QDA, KNN, Neural Network) generally outperformed linear models.

---

## ⚖️ Ethical Considerations

- **Bias in Labels:** The CelebA "Attractive" label is subjective and reflects cultural stereotypes.  
- **Dataset Limitations:** No cultural or demographic annotations, limiting cross-cultural analysis.  
- **Takeaway:** This project demonstrates how ML models can reproduce societal biases, highlighting the importance of fairness and critical reflection in AI research.

---

## 📈 Evaluation Metrics

- **Accuracy, Precision, Recall, F1-score** were used to compare models.  
- F1-score was emphasized due to class imbalance in attractiveness labels.  

Example (QDA results across feature selection methods):  

| Method       | Accuracy | Precision | Recall | F1   |
|--------------|----------|-----------|--------|------|
| Chi-Squared  | 0.686    | 0.625     | 0.963  | 0.758 |
| Extra Trees  | 0.701    | 0.639     | 0.952  | 0.765 |
| Lasso        | 0.685    | 0.631     | 0.923  | 0.750 |
| Mutual Info  | 0.696    | 0.635     | 0.957  | 0.763 |
| Random Forest| 0.701    | 0.640     | 0.945  | 0.763 |

---

## 🚀 How to Run

1. Clone this repo:  
   ```bash
   git clone https://github.com/yourusername/celebrity-attractiveness-analysis.git
   cd celebrity-attractiveness-analysis
   ```

2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Download the CelebA dataset (via Kaggle) and place it in ```data/```.

4. Run experiments through Jupyter Notebooks:
    ```bash
    jupyter notebook
    ```

## 📚 References

- Liu et al., Deep Learning Face Attributes in the Wild (CelebA dataset), 2015.

- Wu et al., Consistency and Accuracy of CelebA Attribute Values, 2023.

- Dani et al., Facial Characteristics: Cross-Cultural Research, 2024.

- Zaidel & Marjan, Asymmetry and Symmetry in the Beauty of Human Faces, 2010.

(Full reference list available in the thesis.)

## 👥 Contributors

- **Aster Li**

- **Kayleigh Vu**

## 📝 License
This project is for **academic and research purposes only.**
Not intended for commercial or societal application.