# Indian-Sign-Language
# Indian Sign Language (ISL) Recognition using CNN & MobileNetV2

An end-to-end deep learning project classifying 24 static Indian Sign Language (ISL) alphabets (A–Y, excluding dynamic letters J and Z) using TensorFlow and Keras.

## Model Comparison

| Model | Total Parameters | Trainable Parameters | Validation Accuracy | Macro F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Baseline Custom CNN** | ~6.5M | ~6.5M | 72.49% | ~0.72 |
| **MobileNetV2 (Transfer Learning)** | ~2.6M | ~334K | **98.07%** | **0.98** |

## Tech Stack
- Python, Jupyter Notebook
- TensorFlow / Keras (MobileNetV2, ImageDataGenerator)
- Scikit-Learn (Classification Report, Confusion Matrix)
- Matplotlib

## Dataset
- Download link:(https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1000-IndiSignLang.zip)
- Contains static Indian Sign Language (ISL) images across 24 alphabet classes (`A–Y`, excluding dynamic letters `J` and `Z`).

## Key Observations
- **Transfer Learning** significantly outperformed the custom CNN while using far fewer trainable parameters.
- Data augmentation excluded `horizontal_flip` to preserve the semantic meaning of asymmetric ISL hand signs.
- Minor misclassifications occurred in underrepresented classes (`V`, `T`, `N`, `W`), which can be improved with targeted class balancing.
