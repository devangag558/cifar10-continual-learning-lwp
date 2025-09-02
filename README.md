# Continual Learning on CIFAR-10 using LwP Classifiers

This project implements a **continual / lifelong learning framework** on the **CIFAR-10 dataset** using the **Learning with Prototypes (LwP) classifier**.  
It was developed as part of **CS771: Introduction to Machine Learning (IIT Kanpur, Autumn 2024)**.

---

## 🚀 Project Overview
- **Task 1 (Homogeneous Distributions)**:  
  Train sequential models f1, f2, ... f10 on datasets D1 ... D10 that share the same input distribution.  
  Each model is updated iteratively using pseudo-labels from the next dataset.  

- **Task 2 (Heterogeneous Distributions)**:  
  Starting with f10, extend to models f11, f12, ... f20 using datasets D11 ... D20, each with different input distributions.  
  Focus on **domain adaptation** while preventing **catastrophic forgetting** of earlier tasks.  

- **Evaluation**:  
  Each model fi is tested on its own held-out dataset D^i and on all previous held-out datasets D^j, j < i.  
  Results are reported as accuracy matrices, highlighting performance consistency across domains.  

---

## 📊 Key Features
- Implemented **Learning with Prototypes (LwP)** classifier for sequential learning.  
- Developed a **pseudo-labeling strategy** to leverage unlabeled datasets effectively.  
- Prevented **catastrophic forgetting** by monitoring performance on earlier tasks during updates.  
- Visualized results as **accuracy heatmaps** across 20 tasks.  
- Linked to recent research in **lifelong unsupervised domain adaptation** for theoretical grounding.  

---

## 🛠️ Tech Stack
- **Language**: Python  
- **Libraries**: NumPy, scikit-learn, Matplotlib  
- **Environment**: Jupyter Notebook  

---

## 📂 Project Structure
project_2 - problem statement.pdf   # Official problem statement
task1.ipynb                         # Task 1 (datasets D1–D10, same distribution)
task2.ipynb                         # Task 2 (datasets D11–D20, shifted distributions)
README.md                           # Project documentation

---

## ▶️ Getting Started

1. Install dependencies:
   ```bash
   pip install numpy scikit-learn matplotlib
   ```

2. Open and run the notebooks:
   ```bash
   jupyter notebook task1.ipynb
   jupyter notebook task2.ipynb
   ```
