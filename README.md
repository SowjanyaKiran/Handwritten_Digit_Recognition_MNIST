# 🖼️ MNIST Digit Classification using CNN

This project demonstrates how to build and train a **Convolutional Neural Network (CNN)** using **TensorFlow & Keras** to classify handwritten digits (0–9) from the **MNIST dataset**.  

---

## 📌 Project Overview
- Dataset: **MNIST** (60,000 training + 10,000 testing images).
- Each image: **28×28 grayscale** digit (0–9).
- Goal: Train a CNN model to correctly classify digits.

---

## ⚙️ Tech Stack
- **Python**
- **TensorFlow / Keras**
- **NumPy, Pandas**
- **Matplotlib, Seaborn**
- **Scikit-learn**

---

## 📂 Workflow
1. **Data Preprocessing**
     - Normalize images (0–255 → 0–1).
     - Reshape into `28x28x1`.
     - One-hot encode labels.

2. **EDA**
     - Plot frequency distribution of digits.
     - Visualize random sample images.

3. **Model Architecture**
    - Total Parameters: **892,266**

4. **Data Augmentation**
    - Rotation, shifting, zooming, shearing.

5. **Training**
    - Optimizer: Adam
    - Loss: Categorical Crossentropy
    - Metrics: Accuracy, Precision, Recall

6. **Evaluation**
    - Accuracy & loss curves.
    - Classification report & confusion matrix.

---

## 📊 Results
- Training Accuracy: ~92%  
- Validation Accuracy: ~10% (underfitting issue)  
- Test Accuracy: **~10%**  

⚠️ Model shows **overfitting/poor generalization** → needs tuning.

---

## 🚀 Future Improvements
- Tune learning rate & batch size.  
- Train for more epochs.  
- Try L2 regularization or dropout adjustments.  
- Use different augmentation techniques.  
- Experiment with simpler CNN models.  

---

## 💾 Model Saving
```python
# Legacy format (HDF5)
model.save("mnist_model.h5")

# Recommended (New Keras format)
model.save("mnist_model.keras")
