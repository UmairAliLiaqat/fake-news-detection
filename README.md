# 📰 Fake News Detection — Flask Web App

A small web app that classifies a news text as **real or fake** using a deep-learning model trained with TensorFlow / Keras. Built in 2021 as one of my early projects: it takes a trained text model out of the notebook and serves it behind a simple web interface.

## ✨ Features
- Paste a news article into a web form and get a real / fake prediction
- Text tokenised and padded with Keras preprocessing before prediction
- Flask backend with HTML/CSS templates

## 🛠️ Tech stack
Python · Flask · TensorFlow / Keras · HTML · CSS

## 📁 Structure
```
app.py        # Flask app: loads the model and serves predictions
templates/    # HTML page with the input form
static/       # CSS
```

## 🚀 Run locally
```bash
pip install flask tensorflow
python app.py
```
> The trained model file (`fake_news_detection.h5`) is not included in this repo because of its size; place it next to `app.py` before running.

## 👤 Author
**Umair Ali Liaqat** · [Kaggle](https://www.kaggle.com/umairaliliaqat) · [LinkedIn](https://www.linkedin.com/in/umair-ali-498453156/)
