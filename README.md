# Cats vs Dogs Classification using SVM

This project focuses on classifying images of **Cats and Dogs** using a **Support Vector Machine (SVM)** machine learning model. The model learns image patterns and predicts whether the given image belongs to a cat or a dog.

## Project Objective

The objective of this project is to build an image classification system that can accurately distinguish between cat and dog images using machine learning techniques.

## Technologies Used

- Python  
- Jupyter Notebook / Google Colab  
- NumPy  
- Pandas  
- Matplotlib  
- OpenCV  
- Scikit-learn  

## Dataset

Dataset contains labeled images of:

- Cats  
- Dogs  

Images are preprocessed and converted into numerical feature vectors for model training.

## Workflow

### 1. Data Collection
- Load cat and dog image dataset  
- Organize training data  

### 2. Data Preprocessing
- Resize images to fixed dimensions  
- Convert images into arrays  
- Normalize pixel values  

### 3. Feature Extraction
- Flatten image arrays into feature vectors  

### 4. Model Training
- Train **Support Vector Machine (SVM)** classifier  
- Learn patterns from training images  

### 5. Model Evaluation
- Test model accuracy on unseen images  
- Measure classification performance  

### 6. Prediction
- Predict whether input image is **Cat** or **Dog**  

## Applications

- Image Classification  
- Pet Recognition Systems  
- Computer Vision Applications  
- Automated Image Sorting  

## Project Structure

```text
Cats_vs_Dogs_SVM/
│── cats_vs_dogs_svm.ipynb
│── dataset/
│── README.md
```

## How to Run

Install dependencies:

```bash
pip install numpy pandas matplotlib opencv-python scikit-learn
```

Run notebook:

```bash
jupyter notebook
```

## Future Improvements

- Improve model accuracy using CNN/Deep Learning  
- Use larger image dataset  
- Build real-time image classifier  
- Deploy as web application  

## Author

AADARSH NANNA  
B.Tech Artificial Intelligence & Data Science
