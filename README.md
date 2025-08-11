
## 🚀 Features
- **Custom CNNs** for MNIST & CIFAR-10
- **Data augmentation** for better generalization
- **Transfer Learning** with MobileNetV2 for Cats vs Dogs
- **Model evaluation**: Accuracy, Confusion Matrix, ROC Curve
- **Live image prediction** from custom input
- **Performance comparison** chart across datasets

## 📊 Dataset Details
1. **MNIST**  
   - 60,000 training images  
   - 10,000 test images  
   - Grayscale digits (0–9)

2. **CIFAR-10**  
   - 50,000 training images  
   - 10,000 test images  
   - 10 object categories

3. **Cats vs Dogs**  
   - Sourced from TensorFlow Datasets  
   - Binary classification

---

## 📈 Model Performance Summary
| Dataset       | Model Type         | Accuracy  |
|--------------|--------------------|-----------|
| MNIST        | CNN (custom)       | ~98%      |
| CIFAR-10     | CNN + Augmentation | ~75%      |
| Cats vs Dogs | MobileNetV2 (TL)   | ~84%      |

---

## ⚙️ Requirements
- Python 3.10+
- TensorFlow 2.x
- NumPy
- Matplotlib
- scikit-learn
