# MNIST Digit Recognition – Model Complexity vs Computational Efficiency

## Project Overview

This project explores the classic MNIST Digit Recognizer problem from Kaggle(https://www.kaggle.com/competitions/digit-recognizer/data).

The goal is to build machine learning models that accurately classify handwritten digits (0–9) while examining the trade-off between:

- Model complexity  
- Computational efficiency  
- Predictive performance  

We compare Random Forest, PCA + Random Forest, and K-Means clustering approaches.

---

## Management / Research Question

How can we build an automated system that accurately identifies handwritten digits while minimizing computational time and complexity?

This question is important in real-world applications such as:
- Bank check processing
- Postal mail sorting
- Form digitization
- ATM handwriting recognition

Organizations need high accuracy, but models must also run efficiently at scale.

---

## Dataset

- Source: Kaggle – Digit Recognizer Competition  
- Data: MNIST handwritten digits  
- Training samples: 42,000  
- Features: 784 pixel intensity values  
- Labels: Digits 0–9  

---

## Models Implemented

### 1. Random Forest (Full Feature Set)

- Uses all 784 pixel features
- 100+ trees
- Baseline benchmark model

**Kaggle Score:** 0.96575  

---

### 2. PCA + Random Forest (95% Variance)

- Dimensionality reduction using PCA
- Reduced features to ~150–200 principal components
- Random Forest trained on PCA features

**Flawed Version (Data Leakage):** 0.94310  
**Corrected Version:** 0.94385  

---

### 3. K-Means Clustering (Unsupervised)

- 10 clusters
- Cluster labels mapped to digit labels
- No supervision during training

**Kaggle Score:** 0.58067  

---

## Major Design Flaw Identified

The assignment instructions required performing PCA on the combined training and test dataset.

This introduces **data leakage**, because the model indirectly gains information about the test set during training.

### Why This Is a Problem:
- Inflates performance estimates
- Violates proper training/test separation
- Produces biased evaluation

### Fix:
- Fit PCA only on training data
- Transform training and test sets separately using the fitted PCA object
- Retrain and resubmit model

After correction, results remained similar but methodologically sound.

---

## Results Summary

| Model | Features Used | Kaggle Score |
|--------|---------------|--------------|
| Random Forest (Full) | 784 | 0.96575 |
| PCA + RF (Flawed) | ~150–200 | 0.94310 |
| PCA + RF (Fixed) | ~150–200 | 0.94385 |
| K-Means | N/A | 0.58067 |

---

## Key Insights

1. Random Forest with full features achieved the highest accuracy.
2. PCA significantly reduced dimensionality with only a small drop in performance.
3. K-Means performed poorly due to being an unsupervised method.
4. Proper experimental design (avoiding data leakage) is critical.
5. There is a clear trade-off between complexity and computational efficiency.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Kaggle

---

## Conclusion

This experiment demonstrates how dimensionality reduction can improve computational efficiency while maintaining strong predictive performance.

It also highlights the importance of proper machine learning methodology and careful separation between training and test data.





