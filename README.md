# Assignment 1 — MLP Classification
## Neural Networks 501582-3 · Taif University

Binary classification of breast cancer tumours (Benign / Malignant) using a **Multilayer Perceptron built from scratch with NumPy only**.

---

## Dataset

**Wisconsin Breast Cancer Diagnostic** (`wdbc.data`)  
569 instances · 30 features · 2 classes (M = Malignant, B = Benign)

---

## Project Structure

```
├── mlp_assignment.ipynb   ← Main notebook (all code + figures)
├── mlp_assignment.html    ← Pre-rendered HTML version (view without Jupyter)
├── wdbc.data              ← Dataset file
└── README.md
```

---

## How to Run

### Requirements
```bash
pip install numpy matplotlib scikit-learn jupyter
```

### Steps
1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Make sure `wdbc.data` is in the same folder as the notebook.

3. Launch Jupyter:
```bash
jupyter notebook
```

4. Open `mlp_assignment.ipynb` → **Kernel → Restart & Run All**

---

## Results Summary

| Metric | Train | Test |
|--------|-------|------|
| Accuracy | 95.16% | 91.23% |
| Loss (MSE) | ~0.036 | ~0.058 |

| Metric | Value |
|--------|-------|
| Precision | 97.06% |
| Recall | 78.57% |
| F1-Score | 86.84% |

**Optimal configuration:** hidden size k=25, learning rate=0.5, ~150 epochs

---

## MLP Architecture

```
Input Layer (30) → Hidden Layer (k, Sigmoid) → Output Layer (1, Sigmoid)
Loss: MSE  |  Optimizer: Gradient Descent  |  Init: He initialization
```

---

*Course: Neural Networks 501582-3 · Supervisor: Dr. Huda Hakami*
