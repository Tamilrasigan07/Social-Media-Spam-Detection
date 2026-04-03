# 🛡️ Social Network Spam Detection (AI Dashboard)

A powerful **AI-based Spam Detection System** built using **Hybrid CNN + BiLSTM Deep Learning model** to identify fake or spam social media accounts.

This project provides a **modern Streamlit dashboard** where users can input account details and get real-time predictions with confidence scores.

---

## 🚀 Features

- 🔍 Real-time spam detection
- 🤖 Hybrid Deep Learning Model (CNN + BiLSTM)
- 📊 Intelligent feature engineering
- 🎨 Attractive UI with modern design (Streamlit + CSS)
- 📈 Confidence score visualization
- ⚡ Fast and interactive dashboard

---

## 🧠 Model Details

- Model Type: Hybrid CNN + BiLSTM
- Framework: TensorFlow / Keras
- Input: Structured social media account features
- Output: Spam / Real classification

---

## 📊 Input Features

The model uses the following features:

- Platform (Twitter, Instagram, Facebook)
- Profile picture availability
- Bio length
- Username randomness
- Followers & Following count
- Account age
- Total posts
- Caption similarity score
- Content similarity score
- Follow/Unfollow rate
- Spam comment rate
- Generic comment rate
- Suspicious links in bio
- Verified status

### 🔧 Derived Features
- Follower-Following Ratio
- Posts Per Day

---

## 🖥️ Tech Stack

- Python 🐍
- Streamlit 🌐
- TensorFlow / Keras 🤖
- Pandas & NumPy 📊
- Scikit-learn ⚙️
- Joblib 📦

---

## 📂 Project Structure
project/
│── app.py
│── hybrid_cnn_bilstm_spam_model.h5
│── scaler.pkl
│── platform_encoder.pkl
│── requirements.txt
│── README.md


