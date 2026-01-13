# 🩺 Skin Disease Detection using Deep Learning

This project is a skin disease classification system built using **Convolutional Neural Networks (CNNs)** and **Transfer Learning (MobileNetV2)**.  
The model classifies skin disease images into multiple categories using image-based prediction.

---

## 📂 Project Structure
Skin-Disease-Detection/
├── notebook/
│ └── skin_disease_detection.ipynb
├── model/
│ └── skin_disease_model.h5
├── sample_images/
│ └── test.jpg
├── requirements.txt
└── README.md

---

## 🧠 Classes Used

- Eczema  
- Melanoma  
- Psoriasis  
- Seborrheic Keratosis  
- Tinea Ringworm  

---

## 🛠 Technologies Used

- Python  
- TensorFlow / Keras  
- MobileNetV2  
- OpenCV  
- NumPy  
- Matplotlib  
- Google Colab  

---

## 🚀 How It Works

1. Upload a skin image
2. Image is resized and normalized
3. Pre-trained MobileNetV2 extracts features
4. Custom classifier predicts disease
5. Output image is saved in class-wise folder

---

## ▶️ How to Run (Google Colab)

1. Open the notebook in Google Colab
2. Upload the trained model (`skin_disease_model.h5`)
3. Upload a test image
4. Run prediction cells
5. View results

---

## 📊 Model Details

- Architecture: MobileNetV2 (Transfer Learning)
- Input Size: 224×224 RGB
- Loss Function: Categorical Crossentropy
- Optimizer: Adam
- Accuracy: ~XX% (validation)

---

## 🔮 Future Scope

- Add more skin disease classes
- Deploy using Streamlit
- Integrate Grad-CAM for explainability
- Convert model to TFLite for mobile apps

---

## ⚠️ Disclaimer

This project is for **educational purposes only** and should not be used for medical diagnosis.

---

## 👨‍💻 Author

**Lukman Singla**  
