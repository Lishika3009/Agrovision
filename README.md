# 🌱 AgroVision – Plant Disease Detection using CNN

AgroVision is a plant disease detection system that uses **Convolutional Neural Networks (CNN)** to classify plant leaf diseases with high accuracy.  
This project is aimed at helping farmers and agricultural professionals **detect diseases early** for timely intervention and effective crop health management.

---

## 📌 Features
- **Deep Learning Model**: Built using **TensorFlow** and **CNN** architecture.
- **88.28% Validation Accuracy**: Achieved through optimized model training and hyperparameter tuning.
- **End-to-End Pipeline**:
  - Data Preprocessing
  - Model Training
  - Model Evaluation
  - Prediction on New Leaf Images
- **Dockerized Deployment**: Easily run anywhere using Docker.

---

## 🛠️ Tech Stack
- **Programming Language**: Python
- **Deep Learning Framework**: TensorFlow / Keras
- **Model Architecture**: Convolutional Neural Network (CNN)
- **Containerization**: Docker
- **Data Processing**: NumPy, Pandas, OpenCV, Matplotlib

---

## 📂 Project Structure
```

AgroVision/
│── data/                  # Dataset (training & testing)
│── notebooks/             # Jupyter notebooks for experimentation
│── src/                   # Source code
│   ├── preprocessing.py   # Data preprocessing scripts
│   ├── train.py           # Model training
│   ├── evaluate.py        # Model evaluation
│   ├── predict.py         # Predictions on new images
│── models/                # Saved trained models
│── requirements.txt       # Python dependencies
│── Dockerfile             # Docker build file
│── README.md              # Project documentation

````

---

## 🚀 Installation & Usage

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Lishika3009/Agrovision.git
cd Agrovision
````

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run Training

```bash
python src/train.py
```

### 4️⃣ Run Predictions

```bash
python src/predict.py --image path_to_leaf_image.jpg
```

---

## 🐳 Docker Deployment

Build the Docker image:

```bash
docker build -t agrovision .
```

Run the container:

```bash
docker run -it agrovision
```

---

## 📊 Model Performance

* **Validation Accuracy**: 88.28%
* **Loss Curve**:
  *(Insert accuracy/loss graphs here)*

---

## 📌 Future Improvements

* Increase dataset size for better generalization.
* Implement mobile/web interface for real-time detection.
* Deploy model to cloud for scalable usage.


