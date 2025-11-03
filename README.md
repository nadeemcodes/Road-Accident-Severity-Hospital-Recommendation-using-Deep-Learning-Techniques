# 🚗 Road Accident Severity Prediction & Image Augmentation System

This project focuses on **predicting the severity of road accidents** using machine learning and deep learning models. It also includes an **image augmentation script** to improve model performance and a **visual HTML report** (`AccidentRecommendation.html`) for recommendation analysis.

---

## 📂 Project Overview

### 1. `AccidentRecommendation.html`
A detailed **Jupyter Notebook export** (in HTML format) showcasing data analysis, feature exploration, and accident severity prediction results.  
It visualizes accident data and provides insights for severity classification.

### 2. `Augmentation.py`
A **data augmentation script** that generates multiple variations of road accident images to increase dataset diversity.  
It uses Keras’s `ImageDataGenerator` to perform:
- Rotation, zoom, shear, and shift transformations  
- Horizontal flips and channel shifts  
- Automatic saving of augmented images in organized folders  

### 3. `requirements.txt`
A list of dependencies required to run the scripts and Jupyter notebook.

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/Road-Accident-Severity-Prediction.git
cd Road-Accident-Severity-Prediction
2️⃣ Create a Virtual Environment
bash
Copy code
python -m venv venv
source venv/bin/activate  # For Linux/Mac
venv\Scripts\activate     # For Windows
3️⃣ Install Dependencies
bash
Copy code
pip install -r requirements.txt
🧠 How It Works
🔹 Image Augmentation
bash
Copy code
python Augmentation.py
Input Path: Road_Accident_Severity_Fixed/Dataset

Output Path: temp/

Each image is augmented 10 times with random variations.

🔹 Accident Recommendation Report
Open AccidentRecommendation.html in any browser to view:

Data preprocessing steps

Model training process

Accuracy, confusion matrix, and recommendations

📊 Tech Stack
Python

Keras / TensorFlow

NumPy / Pandas / Matplotlib / Seaborn

OpenCV for image processing

Jupyter Notebook for analysis visualization

📁 Folder Structure
bash
Copy code
Road-Accident-Severity-Prediction/
│
├── AccidentRecommendation.html       # HTML report (model results & analysis)
├── Augmentation.py                   # Image augmentation script
├── requirements.txt                  # Python dependencies
└── Road_Accident_Severity_Fixed/     # Dataset directory (to be added)
    └── Dataset/
        ├── images/
        ├── labels/
        └── ...
🧩 Future Enhancements
Integrate a deep CNN model for automatic accident image classification

Add real-time dashboard for severity prediction results

Extend dataset support for multiple accident types

👨‍💻 Author
Nadeem Khan
Data Science & AI Enthusiast
