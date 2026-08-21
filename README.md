# 🌍 Japan Earthquake Magnitude Predictor

<div align="center">

### 🛰️ Deep Learning for Earthquake Magnitude Estimation

**A TensorFlow/Keras regression model that estimates earthquake magnitude from geographic and seismic parameters.**

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-FF6F00?style=for-the-badge\&logo=tensorflow\&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-Neural%20Network-D00000?style=for-the-badge\&logo=keras\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas\&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Preprocessing-F7931E?style=for-the-badge\&logo=scikit-learn\&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge\&logo=streamlit\&logoColor=white)

<br>

![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Model](https://img.shields.io/badge/Model-Dense%20Neural%20Network-purple?style=flat-square)
![Task](https://img.shields.io/badge/Task-Regression-blue?style=flat-square)

</div>

---

## 🌋 Overview

Earthquakes are complex geological events influenced by numerous physical factors.

This project explores a **Deep Learning regression approach** for estimating earthquake magnitude using three input features:

> 📍 **Depth** + 🌐 **Latitude** + 🧭 **Longitude** → 🌋 **Predicted Magnitude**

The model is trained on a Japan earthquake dataset containing **206,018 observations**.

A **Streamlit web application** is also included, allowing users to interactively provide earthquake parameters and receive a predicted magnitude.

> ⚠️ **Important:** This project is intended for **educational and demonstration purposes**. It is **not an earthquake early-warning or safety-critical prediction system**.

---

# ✨ Key Features

| Feature                 | Description                                |
| ----------------------- | ------------------------------------------ |
| 🧠 Deep Learning        | TensorFlow/Keras neural network            |
| 📊 Regression           | Predicts a continuous earthquake magnitude |
| 🌍 Geographic Inputs    | Uses latitude and longitude                |
| ⬇️ Depth Analysis       | Uses earthquake depth in kilometers        |
| ⚙️ Feature Scaling      | StandardScaler preprocessing               |
| 📈 Model Evaluation     | MSE & MAE evaluation                       |
| 💻 Interactive UI       | Streamlit web application                  |
| 💾 Model Saving         | Keras `.h5` model + scaler                 |
| 🎨 Interactive Controls | Streamlit sidebar sliders                  |
| 🚀 Deployment Ready     | Can be served through Streamlit            |

---

# 🗂️ Dataset

The notebook downloads the **Earth Quake Dataset Japan** through KaggleHub.

The dataset contains:

```text
206,018 rows
5 columns
```

### 📌 Dataset Features

| Feature       | Type    | Description          |
| ------------- | ------- | -------------------- |
| `depth`       | float   | Earthquake depth     |
| `magnitude_a` | float   | Earthquake magnitude |
| `timestamp`   | integer | Event timestamp      |
| `latitude`    | float   | Geographic latitude  |
| `longitude`   | float   | Geographic longitude |

The notebook reports that all five columns contain **206,018 non-null values**.

### 🎯 Prediction Target

```text
magnitude_a
```

### 🔢 Model Features

```text
depth
latitude
longitude
```

The notebook explicitly constructs:

```python
X = df[['depth', 'latitude', 'longitude']]
y = df['magnitude_a']
```

---

# 🧠 Neural Network Architecture

The project uses a **Sequential Dense Neural Network** built with TensorFlow/Keras.

```text
             INPUT
               │
               ▼
      ┌─────────────────┐
      │ Dense Layer     │
      │ 64 Neurons      │
      │ ReLU            │
      └────────┬────────┘
               │
               ▼
      ┌─────────────────┐
      │ Dense Layer     │
      │ 64 Neurons      │
      │ ReLU            │
      └────────┬────────┘
               │
               ▼
      ┌─────────────────┐
      │ Output Layer    │
      │ 1 Neuron        │
      │ Linear          │
      └────────┬────────┘
               │
               ▼
        🌋 MAGNITUDE
```

### ⚙️ Configuration

```text
Architecture : 3 → 64 → 64 → 1
Activation    : ReLU
Optimizer     : Adam
Loss          : Mean Squared Error
Metric        : Mean Absolute Error
Epochs        : 1
Batch Size    : 32
```

The resulting model contains **4,481 trainable parameters**.

---

# 🔄 Machine Learning Pipeline

```text
        📥 Dataset
            │
            ▼
     🔍 Data Inspection
            │
            ▼
   🎯 Feature Selection
            │
            ▼
    ┌─────────────────┐
    │ Train / Test    │
    │ 80% / 20%       │
    └────────┬────────┘
             │
             ▼
      ⚖️ StandardScaler
             │
             ▼
       🧠 Neural Network
             │
             ▼
       📈 Model Training
             │
             ▼
      🧪 Model Evaluation
             │
             ▼
       💾 Save Model
             │
             ▼
      🌐 Streamlit App
```

The dataset is divided using an **80/20 train-test split** with `random_state=42`, followed by StandardScaler normalization.

---

# 📊 Model Performance

The trained model produced the following test results:

| Metric             |     Result |
| ------------------ | ---------: |
| 📉 Test Loss / MSE | **0.3050** |
| 📏 Test MAE        | **0.4025** |

### Training Results

After the training run:

```text
Training Loss       : 0.2969
Training MAE        : 0.4128
Validation Loss     : 0.3119
Validation MAE      : 0.4062
```

> 💡 **Note:** The notebook currently trains for only **1 epoch**, so these results should be viewed as a baseline rather than a fully optimized model.

---

# 🌐 Streamlit Application

The project includes an interactive Streamlit application.

### 🎛️ Input Parameters

Users can control:

```text
🌋 Depth       → 0 – 700 km
📍 Latitude    → 20 – 50°
🧭 Longitude   → 120 – 150°
```

These ranges were configured in the application based on the dataset's observed geographic/depth ranges.

### 🚀 Prediction Flow

```text
User Input
    ↓
StandardScaler
    ↓
TensorFlow Model
    ↓
Prediction
    ↓
🌋 Earthquake Magnitude
```

The application displays the predicted magnitude and provides an interactive UI with sidebar controls and visual feedback.

---

# 📁 Project Structure

```text
📦 Japan-Earthquake-Magnitude-Predictor
│
├── 📓 Earth_Quake_Dataset_Japan.ipynb
│
├── 🐍 app.py
│
├── 🧠 earthquake_magnitude_model.h5
│
├── ⚖️ scaler.pkl
│
├── 📄 requirements.txt
│
└── 📖 README.md
```

### 🔑 Important Files

| File                              | Purpose                 |
| --------------------------------- | ----------------------- |
| `Earth_Quake_Dataset_Japan.ipynb` | Complete ML/DL workflow |
| `app.py`                          | Streamlit application   |
| `earthquake_magnitude_model.h5`   | Trained neural network  |
| `scaler.pkl`                      | Feature scaling object  |
| `requirements.txt`                | Python dependencies     |
| `README.md`                       | Project documentation   |

The notebook saves both the trained model and scaler for later inference.

---

# 🛠️ Tech Stack

<div align="center">

| Technology          | Role                     |
| ------------------- | ------------------------ |
| 🐍 **Python**       | Programming              |
| 🐼 **Pandas**       | Data manipulation        |
| 🔢 **NumPy**        | Numerical computation    |
| 🧠 **TensorFlow**   | Deep learning            |
| 🤖 **Keras**        | Neural network API       |
| ⚙️ **Scikit-learn** | Data splitting & scaling |
| 💻 **Streamlit**    | Web application          |
| 💾 **Joblib**       | Scaler serialization     |
| 📊 **Matplotlib**   | Data visualization       |

</div>

---

# 🚀 Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/japan-earthquake-magnitude-predictor.git
cd japan-earthquake-magnitude-predictor
```

## 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

Make sure these files are available:

```text
earthquake_magnitude_model.h5
scaler.pkl
app.py
```

Then execute:

```bash
streamlit run app.py
```

The application will open in your browser.

---

# 🧪 Example Input

```text
Depth     : 50 km
Latitude  : 35.00°
Longitude : 140.00°
```

Click:

```text
🔥 Predict Magnitude
```

The neural network processes the scaled input and returns the estimated earthquake magnitude.

---

# 🔬 How It Works

### Step 1 — Data Collection 📥

The dataset is downloaded through KaggleHub.

### Step 2 — Data Inspection 🔍

The notebook examines:

* Dataset structure
* Data types
* Statistical summaries
* Missing values

### Step 3 — Feature Selection 🎯

Three variables are selected:

```python
['depth', 'latitude', 'longitude']
```

### Step 4 — Preprocessing ⚙️

Features are standardized using:

```python
StandardScaler()
```

### Step 5 — Training 🧠

The neural network is trained using:

```text
Adam Optimizer
+
Mean Squared Error
+
Mean Absolute Error
```

### Step 6 — Evaluation 📊

The model is evaluated against the held-out test set.

### Step 7 — Deployment 🌐

The trained model and scaler are loaded into a Streamlit application.

---

# ⚠️ Limitations

This project has important limitations.

### 🌋 Earthquake prediction is extremely complex

Real-world earthquake forecasting involves many variables and physical processes that are not represented by this model.

### 📊 Limited feature set

The model uses only:

```text
Depth
Latitude
Longitude
```

It does not incorporate additional geological, tectonic, temporal, or seismic variables.

### 🧠 Baseline neural network

The current architecture is intentionally simple:

```text
64 → 64 → 1
```

### ⏱️ Training duration

The notebook currently trains for only **1 epoch**, meaning there is significant room for experimentation and optimization.

### 🚨 Not for safety-critical decisions

The application itself explicitly states that the model is for demonstration and educational purposes and should not be used for critical applications or real-world safety decisions.

---

# 🚀 Future Improvements

This project can be pushed much further.

### 🧠 Model Improvements

* [ ] Train for more epochs
* [ ] Hyperparameter tuning
* [ ] Add Dropout
* [ ] Add Batch Normalization
* [ ] Experiment with deeper architectures
* [ ] Compare different optimizers
* [ ] Add Early Stopping
* [ ] Implement learning-rate scheduling

### 🌍 Feature Engineering

* [ ] Add temporal features
* [ ] Add historical earthquake frequency
* [ ] Add distance from tectonic boundaries
* [ ] Add seismic intensity variables
* [ ] Engineer geographic clusters
* [ ] Explore time-series approaches

### 📊 Evaluation

* [ ] Add RMSE
* [ ] Add R² Score
* [ ] Residual analysis
* [ ] Actual vs predicted plots
* [ ] Error distribution
* [ ] Cross-validation experiments

### 🌐 Application

* [ ] Interactive earthquake map
* [ ] Historical earthquake visualization
* [ ] Prediction history
* [ ] Downloadable reports
* [ ] Better dashboard analytics
* [ ] Cloud deployment

---

# 🗺️ Roadmap

```text
                CURRENT
                   │
                   ▼
          🧠 Baseline DL Model
                   │
                   ▼
          📈 Model Optimization
                   │
                   ▼
          🌍 Advanced Features
                   │
                   ▼
          🗺️ Interactive Maps
                   │
                   ▼
          📊 Advanced Dashboard
                   │
                   ▼
          ☁️ Production Deployment
```

---

# 🔐 Security Note

Never commit private API keys, authentication tokens, or credentials to GitHub.

The original notebook contains an **ngrok authentication token**. Before publishing the notebook publicly, that credential should be **revoked/rotated** and removed from the repository.

Use environment variables instead:

```python
import os

NGROK_TOKEN = os.getenv("NGROK_AUTH_TOKEN")
```

---

# 📜 Disclaimer

> ⚠️ **Educational Use Only**
>
> This project demonstrates the application of deep learning to earthquake magnitude regression. It is not designed or validated for earthquake early warning, emergency management, scientific forecasting, or other safety-critical applications.
>
> Real earthquake prediction is a highly complex scientific problem requiring significantly more data, domain knowledge, physical modeling, and rigorous validation.

---

# 👨‍💻 Author

<div align="center">

### **Aravind**

💻 AI & Data Science Student
🧠 Machine Learning & Deep Learning Enthusiast
🌍 Exploring AI-powered solutions for real-world problems

**Building → Learning → Experimenting → Improving 🚀**

</div>

---

# ⭐ Support

If you found this project useful:

⭐ **Star the repository**
🍴 **Fork the project**
🐛 **Report issues**
💡 **Suggest improvements**
🤝 **Contribute**

---

<div align="center">

### 🌋 *Exploring Earthquakes Through Artificial Intelligence* 🧠

**Made with ❤️, Python & Deep Learning**

`Python` • `TensorFlow` • `Keras` • `Scikit-Learn` • `Streamlit`

<br>

⭐ **If you like this project, don't forget to star it!** ⭐

</div>
