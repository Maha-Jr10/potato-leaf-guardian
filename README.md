# Potato Leaf Guardian

**AI-Powered Disease Detection for Potato Farmers**  
_By Muhammed John_

---

## Overview

Potato Leaf Guardian is a web application that helps farmers detect potato leaf diseases using AI. Simply upload a photo of your potato plant leaf, and the app will instantly analyze it and tell you if your plant is healthy or affected by Early Blight or Late Blight.

---

## Features

- 🌱 **Easy-to-use web interface** for farmers  
- 📷 **Upload potato leaf photos** from your device  
- 🤖 **AI model** predicts: Early Blight, Late Blight, or Healthy  
- ☁️ **Cloud-based backend** using TensorFlow and Google Cloud Storage  
- 📊 **Confidence score** for each prediction  

---

## Project Structure

```
potato_disease/
│
├── api/
│   ├── main.py                # Google Cloud Function for prediction
│   ├── main-tf-serving.py     # TensorFlow Serving script
│   └── requirements.txt       # Python dependencies
│
├── frontend/
│   ├── public/
│   │   ├── cblogo.PNG
│   │   ├── index.html
│   │   └── ...
│   ├── src/
│   │   ├── App.js
│   │   ├── home.js
│   │   ├── index.js
│   │   ├── index.css
│   │   └── ...
│   ├── package.json
│   └── ...
│
└── README.md
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/potato_disease.git
cd potato_disease
```

---

## Run Instructions

After installing all requirements:

### Backend Activation

1. **Start Docker Desktop**

2. In your terminal, run:

   ```bash
   docker run --rm -p 8602:8501 --mount type=bind,source="C:\Users\pc\Desktop\MY PROJECTS\potato_disease\models\potato_model",target=/models/potato_model -e MODEL_NAME=potato_model tensorflow/serving
   ```

3. In another terminal, run:

   ```bash
   python main-tf-serving.py
   ```

---

### Frontend

```bash
cd frontend
npm install --from-lock-json
npm run start
```
- The app will run at `http://localhost:3000`

---

## Environment Variables

Create a `.env` file in the `frontend` directory:

```
REACT_APP_API_URL=https://YOUR_CLOUD_FUNCTION_URL
```

---

## Model

- The trained Keras model (`potatoes.h5`) should be uploaded to your Google Cloud Storage bucket under `models/potatoes.h5`.

---

## Credits

- **Muhammed John** – Project author and developer
- [TensorFlow](https://www.tensorflow.org/)
- [Google Cloud Functions](https://cloud.google.com/functions)
- [Material-UI](https://mui.com/)

---

## License

This project is licensed under the MIT License.

---

**Happy Farming! 🌾**