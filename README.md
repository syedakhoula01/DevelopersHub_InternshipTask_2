# 🤖 DevelopersHub AI Internship – Task Submissions

**Intern:** Syeda Khoula Abid  
**Internship:** AI/ML Internship @ [Developers Hub](https://developershub.com)  
**Batch:** Internship Task Series – Set 2

---

## 📋 Overview

This repository contains three advanced AI/ML tasks completed as part of my internship at **Developers Hub**. Each task demonstrates hands-on experience with machine learning pipelines, multimodal learning, and deep learning-based systems.

---

## 📁 Repository Structure

```
DevelopersHub_InternshipTask_2/
│
├── Task_2_End_to_End_ML_Pipeline_with_Scikit_learn_Pipeline_API.ipynb
├── Task_3_Multimodal_ML_–_Housing_Price_Prediction_Using_Images_+_Tabular_Data.ipynb
└── Task_4_Context_Aware_Chatbot_Using_LangChain_or_RAG.ipynb
```

---

## 🧪 Task Details

---

### ✅ Task 2 – End-to-End ML Pipeline with Scikit-learn Pipeline API

**📄 File:** `Task_2_End_to_End_ML_Pipeline_with_Scikit_learn_Pipeline_API.ipynb`

**📌 Description:**  
Built a complete, production-ready machine learning pipeline using Scikit-learn's `Pipeline` and `ColumnTransformer` APIs. The pipeline handles preprocessing, feature engineering, model training, and evaluation in a clean and reproducible workflow.

**🔧 Key Features:**
- Automated preprocessing for numerical and categorical features
- Imputation of missing values using `SimpleImputer`
- Feature scaling with `StandardScaler` and encoding with `OneHotEncoder`
- Model training with `LogisticRegression` and `RandomForestClassifier`
- Hyperparameter tuning using `GridSearchCV`
- Model persistence using `joblib`
- Evaluation with accuracy score, classification report, and confusion matrix

**📦 Libraries Used:**
`pandas`, `numpy`, `scikit-learn`, `joblib`, `warnings`

---

### ✅ Task 3 – Multimodal ML: Housing Price Prediction Using Images + Tabular Data

**📄 File:** `Task_3_Multimodal_ML_–_Housing_Price_Prediction_Using_Images_+_Tabular_Data.ipynb`

**📌 Description:**  
Developed a multimodal machine learning model that combines **image data** (house photos) and **tabular data** (structured features like area, location, etc.) to predict housing prices. This task explores the fusion of computer vision and traditional ML.

**🔧 Key Features:**
- Image feature extraction using pretrained CNN models via `torchvision`
- Tabular data preprocessing with `StandardScaler` and `LabelEncoder`
- Custom PyTorch `Dataset` and `DataLoader` for multimodal data
- Model architecture combining image and tabular feature branches
- Training loop with `Adam` optimizer and loss monitoring
- Evaluation using MAE and RMSE metrics
- Visualizations with `matplotlib`

**📦 Libraries Used:**
`pandas`, `numpy`, `torch`, `torchvision`, `PIL`, `scikit-learn`, `matplotlib`

---

### ✅ Task 4 – Context-Aware Chatbot Using LangChain / RAG

**📄 File:** `Task_4_Context_Aware_Chatbot_Using_LangChain_or_RAG.ipynb`

**📌 Description:**  
Built a context-aware chatbot leveraging deep learning and retrieval-based techniques. The system is capable of understanding and responding to user queries by maintaining conversational context using neural network architectures and TensorFlow/Keras.

**🔧 Key Features:**
- Deep learning-based sequence modeling using TensorFlow/Keras
- Image understanding integrated using `VGG16` (TensorFlow's Keras Applications)
- Context tracking across conversation turns
- Integration with `RandomForestRegressor` for response ranking/scoring
- Data preprocessing pipeline for conversation data
- Model evaluation and persistence with `joblib`
- Image preprocessing using `OpenCV` and `PIL`

**📦 Libraries Used:**
`tensorflow`, `keras`, `numpy`, `pandas`, `scikit-learn`, `opencv-python`, `PIL`, `matplotlib`, `joblib`

---

## 🛠️ Setup & Installation

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Install Dependencies

```bash
# For Task 2
pip install pandas numpy scikit-learn joblib

# For Task 3
pip install pandas numpy torch torchvision pillow scikit-learn matplotlib

# For Task 4
pip install pandas numpy tensorflow scikit-learn opencv-python pillow matplotlib joblib
```

### Run Notebooks

```bash
jupyter notebook
```

Then open any `.ipynb` file from the file browser.

---

## 📊 Skills Demonstrated

| Skill | Tasks |
|---|---|
| ML Pipelines & Preprocessing | Task 2 |
| Hyperparameter Tuning | Task 2 |
| Computer Vision (CNN, VGG16) | Task 3, Task 4 |
| Multimodal Learning | Task 3 |
| Deep Learning (PyTorch, TensorFlow) | Task 3, Task 4 |
| Conversational AI / Chatbots | Task 4 |
| Model Evaluation & Metrics | All Tasks |

