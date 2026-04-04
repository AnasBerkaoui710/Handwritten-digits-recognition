# Handwritten Digit Recognition with MLP and CNN

## Overview

This project implements two deep learning models for handwritten digit recognition using the MNIST dataset:

- **Multi‑Layer Perceptron (MLP)**: A simple fully‑connected neural network.
- **Convolutional Neural Network (CNN)**: A more advanced model that leverages convolutional layers to capture spatial patterns.

The models are trained to classify 28×28 grayscale images of handwritten digits (0–9). After training, an interactive **Gradio‑based drawing interface** allows you to draw digits and get real‑time predictions.

---

## Features

- **Data preprocessing**: Normalization, reshaping, one‑hot encoding.
- **Two model architectures**:
  - MLP: `Flatten` → `Dense(128, ReLU)` → `Dense(10, softmax)`
  - CNN: `Conv2D(32, 3×3)` → `MaxPool2D(2×2)` → `Conv2D(64, 3×3)` → `MaxPool2D(2×2)` → `Flatten` → `Dense(128, ReLU)` → `Dense(10, softmax)`
- **Training & validation** with early‑stopping style (10 epochs, 10% validation split).
- **Model evaluation**:
  - Accuracy, loss curves
  - Classification reports
  - Confusion matrices
  - F1‑score (macro & micro)
- **Interactive demo** using Gradio's `Sketchpad` – draw a digit and see the prediction in real time.

---

## Installation

1. **Clone the repository** (or download the notebook):
   ```bash
   git clone https://github.com/AnasBerkaoui710/Handwritten-digits-recognition.git
   cd Handwritten-digits-recognition.git
   ```

2. **Install required packages**:
   ```bash
   pip install tensorflow numpy matplotlib scikit-learn gradio pillow
   ```

3. **Run the notebook** in Jupyter or any compatible environment. The notebook will automatically download the MNIST dataset.

---

## Usage

### Training & Evaluation

Execute all cells in the notebook. The training process will:

- Load and preprocess the MNIST data.
- Build and train the MLP model (10 epochs, batch size 128).
- Build and train the CNN model (10 epochs, batch size 128).
- Plot training/validation accuracy and loss curves.
- Print classification reports and confusion matrices.
- Compare final accuracy and F1‑scores.

The trained models are saved as:

- `model_mlp.keras`
- `mnist_cnn.keras`

### Interactive Drawing

The last cell launches a Gradio interface. You can draw a digit in the sketchpad, and the trained CNN model will predict it in real time.

```python
demo.launch()
```

After launching, you will see a local URL (e.g., `http://127.0.0.1:7860`) where you can draw digits.

---

## Results

| Model | Test Accuracy | Macro F1‑score |
|-------|---------------|----------------|
| MLP   | 0.9779        | 0.9769         |
| CNN   | 0.9899        | 0.9899         |

The CNN consistently outperforms the MLP, achieving near‑99% accuracy on the MNIST test set.

> **Note**: Results may vary slightly due to random weight initialisation.

---

## Project Structure

```
.
├── mnist_mlp_cnn.ipynb        # Main Jupyter notebook
├── model_mlp.keras            # Saved MLP model
├── mnist_cnn.keras            # Saved CNN model
└── README.md                  # This file
```

---

## Dependencies

- Python 3.7+
- TensorFlow 2.x
- NumPy
- Matplotlib
- scikit‑learn
- Gradio
- Pillow

---

## Acknowledgements

- The MNIST dataset is provided by Yann LeCun, Corinna Cortes, and Christopher J.C. Burges.
- This project was developed as a demonstration of basic deep learning for image classification.
