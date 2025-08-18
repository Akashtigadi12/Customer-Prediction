# 🎬 IMDB Sentiment Analysis with RNN

This project implements a **Simple RNN model** using TensorFlow/Keras to classify movie reviews from the IMDB dataset as **Positive** or **Negative**.  

---

## 🚀 Model Architecture
- **Embedding Layer**: Converts words into dense vector representations  
- **SimpleRNN Layer**: 128 units with ReLU activation  
- **Dense Layer**: Output layer with sigmoid activation for binary classification  

---

## 📊 Training Details
- **Dataset**: IMDB (50,000 movie reviews)  
- **Optimizer**: Adam  
- **Loss**: Binary Crossentropy  
- **Metrics**: Accuracy  
- **EarlyStopping**: Monitors validation loss with patience of 5  

---

## Input:
This movie was amazing, I loved the acting!

## Output:
Sentiment: Positive
Prediction Score: 92%

