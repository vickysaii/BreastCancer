# 🎗️ Breast Cancer Prediction with a Neural Network

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vickysaii/BreastCancer/blob/main/BreastCancer.ipynb)

Doctors measure features of cells taken from a breast lump. This project trains a small neural network to read those **30 measurements** and say whether the lump is **malignant** (cancer) or **benign** (not cancer).

---

## 🏆 Result
**94.7% accuracy** on cases the model had never seen.

## 🧠 How it works

```mermaid
flowchart LR
    A[📥 30 measurements] --> B[⚖️ Scale values]
    B --> C[🔵 Hidden layer: 20 neurons]
    C --> D[🟢 Output: malignant or benign]
```

| Step | Detail |
|---|---|
| 📚 Data | scikit-learn's built-in breast cancer dataset |
| ✂️ Split | 80% training, 20% testing |
| 🤖 Model | TensorFlow / Keras, one hidden layer |
| 🔁 Training | 10 rounds |
| 🏷️ Labels | `0` = malignant, `1` = benign |

The notebook ends with a ready-made example: enter 30 values and get a prediction.

## 🚀 Run it
Click the Colab button, or:
```bash
pip install numpy pandas matplotlib scikit-learn tensorflow notebook
jupyter notebook BreastCancer.ipynb
```

## 🔭 Next steps
Report how many cancer cases are missed (recall), which matters more than accuracy here.

> ⚕️ A learning project, not a medical tool.

---

## 👨‍💻 Author

**Annarapu Virupaksh (Vicky)**
Generative AI · Agentic AI · Computer Vision
GitHub: [@vickysaii](https://github.com/vickysaii)

⭐ If this project helped you, give it a [star](https://github.com/vickysaii/BreastCancer).
