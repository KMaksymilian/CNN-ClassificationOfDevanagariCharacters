# CNN-ClassificationOfDevanagariCharacters

## Project Overview

This project was developed as part of the **Nonlinear Systems and Machine Learning** course at the **Warsaw University of Technology**, Faculty of Mathematics and Information Science (MiNI).

The system is designed to recognize **46 classes** of handwritten **Devanagari script** characters, including:
* **36 Consonants**
* **10 Digits**

The classification is performed using **Convolutional Neural Networks (CNN)** to ensure high accuracy in pattern recognition of handwritten strokes.

## Getting Started

Follow these steps to set up and run the  project.

1. Clone the repository.
```bash
git clone <repository-url>
cd <repository-directory>
```
2. Install dependencies.
```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow opencv-python tqdm ipykernel
```
3. Launch your environment (Jupyter Notebook or VS Code) and open the main .ipynb file.
4. Running the project - the workflow is divided into specific stages:
- Data Preparation: Execute the scripts in Chapters 1–6 to handle data loading, preprocessing, and exploratory analysis.
- Chapter 7: Run this for single model training.
- Chapter 8: Run this for full evaluation.
