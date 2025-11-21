

```markdown
# 🥗 Smart Food Freshness Checker (AI-Based Image Classification)

The Smart Food Freshness Checker is a Deep Learning–based web application that detects whether fruits and vegetables are **Fresh** or **Spoiled** from uploaded images.  
It uses a trained CNN model (MobileNetV2) and provides real-time predictions through a user-friendly Streamlit interface.

---

## 📌 Project Overview

This project allows users to:
- Upload an image of food
- Detect freshness using AI
- Get confidence score
- Generate download able report
- View color distribution visualization

The system is designed for **food quality monitoring**, **waste reduction**, and **smart food safety applications**.

---

## 🧠 Model & Technologies Used

- **PyTorch** with **MobileNetV2**
- **Streamlit** (Web Application Framework)
- **OpenCV** for image processing
- **Computer Vision** techniques
- RGB Channel Visualization

---

## ⚙️ How the System Works

1. User uploads a food image
2. The image is preprocessed (resize, normalization)
3. The CNN model extracts visual features
4. The system classifies:
   - ✅ Fresh  
   - ⚠️ Spoiled
5. The result is displayed with confidence score
6. RGB color distribution chart is shown

---

## ✅ Sample Outputs (Real Results)

### Fresh Food Detection Output
- Prediction shown as **✅ Fresh**
- RGB color distribution chart displayed  
(Source: Project Output PDF – Page 1) :contentReference[oaicite:1]{index=1}

### Spoiled Food Detection Output
- Prediction shown as **⚠️ Spoiled**
- Confidence: **Heavy Spoilage (~91.7%)**
- Tip displayed: *"Compost heavily spoiled food"*  
(Source: Project Output PDF – Page 1) :contentReference[oaicite:2]{index=2}

---

## 📁 Project Structure

```

food_freshness_checker/
│
├── app.py                     # Streamlit App
├── model.py                   # CNN Model (MobileNetV2)
├── utils.py                   # Image preprocessing
├── requirements.txt           # Dependencies
├── README.md                  # Project Documentation
└── outputs/                   # Sample outputs (fresh/spoiled images)

````

---

## ▶️ How to Run the Project

### 1. Install dependencies
```bash
pip install -r requirements.txt
````

### 2. Run Streamlit app

```bash
streamlit run app.py
```


## 🎯 Use Cases

* Supermarkets and retail food quality checks
* Smart kitchen applications
* Food safety inspection
* Reducing food waste

## 🚀 Future Improvements

* Add multi-class detection (fresh / stale / rotten)
* Add mobile app version
* Cloud deployment
* Real-time camera detection


