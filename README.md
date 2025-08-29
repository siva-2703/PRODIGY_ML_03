# PRODIGY_ML_03 - Cats vs Dogs Classification with SVM

## 📌 Task
Implement a Support Vector Machine (SVM) to classify images of cats and dogs using the Kaggle dataset:  
[Dogs vs Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats/data)

## 📂 Project Structure

PRODIGY_ML_03/
│── data/
│ ├── train/cat/
│ ├── train/dog/
│── notebooks/
│ ├── task03_svm_cats_vs_dogs.ipynb
│── models/
│ ├── svm_cats_dogs.pkl
│── README.md


## ⚙️ Approach
1. Loaded images of cats and dogs from the Kaggle dataset.
2. Preprocessed images (grayscale + resized to 64×64).
3. Flattened images into vectors for SVM input.
4. Trained a Support Vector Machine classifier (`SVC` from scikit-learn).
5. Evaluated performance using accuracy and classification report.
6. Saved the trained model (`svm_cats_dogs.pkl`).

## 📊 Results
- Accuracy: ~70–80% (depends on dataset sample size and preprocessing).
- Model performs better with **linear kernel** for smaller subsets, can try `rbf` or `poly` for experiments.

## 🚀 Future Improvements
- Use CNNs (Convolutional Neural Networks) for better accuracy.
- Data augmentation for more robust training.
- Use full dataset instead of sample subset.