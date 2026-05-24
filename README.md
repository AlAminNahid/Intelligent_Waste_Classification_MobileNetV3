# Intelligent Waste Classification using MobileNetV3

A deep learning–based intelligent waste classification framework for sustainable urban waste management using the **BDWaste dataset** and **MobileNetV3-Large** architecture.

This project presents a lightweight yet highly accurate AI-powered waste classification system designed for smart city and IoT-based waste management applications in Bangladesh and similar urban environments.

---

## 📌 Overview

Rapid urbanization has significantly increased municipal solid waste generation, creating major environmental and public health challenges. This project proposes an intelligent waste classification framework capable of automatically distinguishing between:

- **Digestive (Biodegradable) Waste**
- **Indigestive (Non-biodegradable) Waste**

The system uses a transfer learning–based **MobileNetV3-Large** convolutional neural network trained on the **BDWaste dataset**, which contains real-world waste images collected from Dhaka, Bangladesh.

The framework is designed to integrate with:

- Smart waste bins
- IoT monitoring systems
- Cloud dashboards
- Citizen-facing mobile applications

---

# 🚀 Key Features

- ✅ Lightweight MobileNetV3-Large architecture
- ✅ Two-stage transfer learning strategy
- ✅ Real-world BDWaste dataset
- ✅ Data leakage prevention through strict train-test split
- ✅ IoT-enabled smart waste management framework
- ✅ Edge-device deployment suitability
- ✅ High classification accuracy with low computational cost

---

# 📊 Model Performance

| Metric                 | Score      |
| ---------------------- | ---------- |
| Validation Accuracy    | **91.62%** |
| Balanced Accuracy      | **88.50%** |
| AUC-ROC                | **0.965**  |
| Average Precision (AP) | **0.94**   |
| F1-Score               | **0.88**   |

---

# 🧠 Model Architecture

The proposed framework uses:

- **MobileNetV3-Large Backbone**
- Squeeze-and-Excitation (SE) Blocks
- Transfer Learning
- Custom Classification Head
- Global Average Pooling
- Batch Normalization
- Dropout Regularization

The model is optimized for:

- Efficient inference
- Edge-device deployment
- Real-time smart bin applications

---

# 🗂 Dataset

## BDWaste Dataset

The project uses the publicly available **BDWaste Dataset**, containing:

- **2,626 waste images**
- Real-world urban waste samples
- Images collected from Dhaka, Bangladesh
- Various lighting and environmental conditions

### Waste Categories

### Digestive (Biodegradable)

Examples:

- Banana peel
- Eggshell
- Cooked rice
- Potato peel

### Indigestive (Non-biodegradable)

Examples:

- Plastic bottles
- Glass
- Polythene bags
- Rubber gloves

---

# ⚙️ Training Strategy

The training pipeline follows a strict two-stage transfer learning approach.

## Stage 1 — Head Warm-Up

- Frozen backbone
- Train only classifier head
- Learning rate: `1e-3`

## Stage 2 — Selective Fine-Tuning

- Unfreeze top 20 layers
- Frozen BatchNorm layers
- Learning rate: `1e-5`

Additional techniques:

- EarlyStopping
- ModelCheckpoint
- Class-weighted loss
- Data augmentation

---

# 🖼 Data Augmentation

The following augmentations are applied:

- Random horizontal flip
- Rotation (±20°)
- Brightness adjustment
- Contrast variation
- Gaussian blur simulation

---

# 🏗 Smart Waste Management Pipeline

The proposed end-to-end framework includes:

1. Waste image acquisition
2. Image preprocessing
3. AI-based waste classification
4. Automated servo-based waste sorting
5. IoT cloud integration
6. Smart dashboard monitoring
7. Citizen reporting mobile application

---

# 💻 Hardware & Deployment

The model is lightweight and suitable for deployment on:

- Raspberry Pi 4
- NVIDIA Jetson Nano
- Edge AI devices
- IoT-enabled smart bins

---

# 📁 Project Structure

```bash
├── dataset/
├── models/
├── notebooks/
├── training/
├── evaluation/
├── saved_models/
├── app/
├── results/
├── README.md
```

---

# 🛠 Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

# 📈 Evaluation Metrics

The model evaluation includes:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- AUC-ROC
- Average Precision

---

# 📜 Research Paper

**Title:**
_Intelligent Waste Classification for Sustainable Urban Development: A MobileNetV3-Based Deep Learning Approach Using the BDWaste Dataset_

---

# 🔮 Future Improvements

- Multi-class waste classification
- Quantized edge deployment
- Knowledge distillation
- Grad-CAM explainability
- Real-time smart city integration

---

