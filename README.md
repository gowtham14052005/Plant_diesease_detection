# 🍅 Tomato Leaf Disease Detection Using CNN

## 📌 Project Overview
This project is an AI-based plant disease detection system that identifies diseases in tomato leaves using Convolutional Neural Networks (CNN).

Users can upload a tomato leaf image through the Streamlit web application, and the system predicts the disease along with prevention methods and treatment solutions.

---

## 🚀 Features
- Upload tomato leaf image
- Detect tomato leaf disease
- Display prediction confidence
- Show prevention methods
- Show treatment solutions
- User-friendly Streamlit interface

---

## 🛠 Technologies Used
- Python
- TensorFlow / Keras
- CNN
- Streamlit
- Pandas
- OpenPyXL
- Pillow
- Google Colab
- Ngrok

---

## 🍃 Diseases Detected
1. Bacterial Spot  
2. Early Blight  
3. Healthy  
4. Late Blight  
5. Leaf Mold  
6. Septoria Leaf Spot  
7. Spider Mites  
8. Target Spot  
9. Tomato Mosaic Virus  
10. Tomato Yellow Leaf Curl Virus  

---



## 📥 Model File Download
The trained model file (`tomato_leaf_model.h5`) is large, so it is stored in Google Drive.

Download model here:  
[https://drive.google.com/drive/u/1/search?q=min]

After downloading:
- Place `tomato_leaf_model.h5` inside your project folder
OR
- Update the model path in `app.py`

Example:
```python
model = tf.keras.models.load_model("tomato_leaf_model.h5")
