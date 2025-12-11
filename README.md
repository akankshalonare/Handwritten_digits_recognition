# Handwritten Digit Recognition (KNN • SVM • Random Forest • CNN)

A machine learning project that classifies handwritten digits (0–9) from the MNIST dataset using multiple machine learning and deep learning models.  
The project includes data preprocessing, model training, evaluation, and visualization of predictions.

---

## ⭐ Features

### ✔ Add Multiple Models  
Implements four different classifiers:
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest Classifier (RFC)
- Convolutional Neural Network (CNN)

Each model is trained and evaluated separately.

### ✔ Dataset Loading & Processing  
- Loads MNIST dataset  
- Normalizes image pixel values  
- Reshapes data for ML and CNN models  
- Splits dataset into training and testing sets  
- Converts labels into categorical format for CNN

### ✔ Model Evaluation  
Displays:
- Accuracy score  
- Confusion matrix  
- Predicted digit samples  
- Output visualization using Matplotlib  

### ✔ Output Saved Automatically  
All model outputs and sample prediction images can be saved in the `outputs/` folder.  
Trained models can be saved in the `models/` folder as `.joblib` or `.h5` files.

---

## ⭐ Technologies Used

| Component | Technology |
|----------|------------|
| Programming Language | Python 3.8+ |
| Data Handling | NumPy, Pandas |
| Machine Learning | Scikit-Learn (KNN, SVM, Random Forest) |
| Deep Learning | TensorFlow / Keras (CNN) |
| Visualization | Matplotlib |
| Dataset | MNIST (28×28 grayscale images) |
| Storage | Joblib / H5 |

---

## ⭐ How to Run

### ▶ Step 1 — Install Requirements
pip install -r requirements.txt



### ▶ Step 2 — Run KNN
cd knn
python knn.py



### ▶ Step 4 — Run Random Forest
cd rfc
python rfc.py


### ▶ Step 5 — Run CNN
cd cnn
python -m cnn.CNN_MNIST


---

## ⭐ Sample Outputs

Recommended output files inside `outputs/` folder:
- knn_output.png  
- svm_confusion_matrix.png  

These contain confusion matrices and model prediction samples.

---

## ⭐ Project Structure
handwritten_digit_recognition/
│
├── cnn/
├── knn/
├── svm/
├── rfc/
├── data/
├── models/
├── outputs/
├── README.md
└── requirements.txt


---

## ⭐ Conclusion

This project demonstrates handwritten digit classification using classical machine learning and deep learning approaches.  
The CNN achieves the highest accuracy (~99%), but KNN, SVM, and Random Forest also perform effectively on the MNIST dataset.



