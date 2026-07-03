# FGSM Adversarial Attack Project

This project implements the **Fast Gradient Sign Method (FGSM)**, a popular and efficient white-box adversarial attack technique used to fool machine learning models. By computing the gradients of the loss function with respect to the input image, FGSM introduces subtle perturbations that cause deep learning classifiers to misclassify images with high confidence.

---

## 🚀 Features

*   **Adversarial Image Generation:** Implements the core FGSM algorithm to create adversarial perturbations.
*   **Targeted & Untargeted Attacks:** (Optional) Supports forcing the model to predict a specific wrong label or simply any wrong label.
*   **Model Vulnerability Evaluation:** Tests and visualizes how a pre-trained model's accuracy drops under different noise thresholds ($\epsilon$).
*   **Visualization:** Displays side-by-side comparisons of original images, adversarial noise, and perturbed images along with predicted labels and confidence scores.

---

## 🛠️ Tech Stack

*   **Language:** Python 3.x
*   **Deep Learning Framework:** PyTorch / TensorFlow (e.g., standard pre-trained models like ResNet, VGG, or MobileNet)
*   **Data Handling & Visualization:** NumPy, Matplotlib, PIL/Pillow

---

## 📦 Installation & Setup

Follow these steps to set up and run the project locally.

### 1. Clone the Repository
```bash
git clone [https://github.com/zaynab14/fgsm-project1.git](https://github.com/zaynab14/fgsm-project1.git)
cd fgsm-project1
