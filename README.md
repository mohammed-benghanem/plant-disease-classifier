🌿 Plant Disease Classifier
📋 Project Overview
A personal deep learning project that identifies plant diseases from leaf images. The application uses a Convolutional Neural Network (CNN) trained on the PlantVillage dataset to classify 38 different plant health conditions. Built with TensorFlow for the AI model and Streamlit for the web interface.

🗂️ Project Structure
text
plant-disease-classifier/
├── trained_model/
│   └── plant_disease_prediction_model.h5    # Pre-trained TensorFlow model
├── class_indices.json                       # Maps numbers to disease names
├── config.toml                             # App settings
├── credentials.toml                        # Login info (empty)
├── Dockerfile                              # For container deployment
├── main.py                                 # Main application code
└── requirements.txt                        # Python packages needed
🧠 Model Details
Model Type: Convolutional Neural Network (CNN)
Input Size: 224x224 pixels
Output Classes: 38 plant conditions
Framework: TensorFlow/Keras
Training Data: PlantVillage dataset

Supported Plant Diseases:
Fruits: Apple scab, Cedar rust, Black rot

Vegetables: Tomato blight, Potato diseases, Leaf mold

Berries: Healthy & diseased states

38 total conditions including healthy plants

🚀 How to Run
Simple Local Setup:
bash
# 1. Install packages
pip install -r requirements.txt

# 2. Run the app
streamlit run main.py

# 3. Open browser to http://localhost:8501
Using Docker:
bash
docker build -t plant-disease-app .
docker run -p 8501:8501 plant-disease-app
🎯 Usage
Launch the app with streamlit run main.py

Upload a plant leaf image using the file picker

Click the "Classify" button

View the AI prediction instantly

Supported formats: JPG, JPEG, PNG

🔧 Technical Stack
AI/ML: TensorFlow, Keras

Web Framework: Streamlit

Image Processing: PIL, NumPy

Deployment Ready: Docker configuration included

📊 How It Works
Image Preprocessing: Resizes to 224x224, normalizes pixels

AI Prediction: CNN model analyzes image features

Classification: Matches patterns to 38 disease categories

Result Display: Shows predicted disease name

🎓 Learning Goals
This personal project helped me learn:

Building and deploying CNN models

Creating web interfaces for AI applications

Image preprocessing and classification

End-to-end ML project development
