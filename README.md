# NLTK PyTorch Chatbot 🤖

A from-scratch NLP chatbot built using **Python**, **NLTK**, and **PyTorch**.  
This project demonstrates the full pipeline of a simple intent-based chatbot, including text preprocessing, tokenization, lemmatization, and neural network–based intent classification.

---

## 🚀 Features

- Natural Language Processing with **NLTK**
  - Tokenization
  - Lemmatization
  - Vocabulary building
- Neural network classifier built with **PyTorch**
- Custom feedforward neural network for intent classification
- Modular, readable code designed for learning and extension
- Beginner-friendly and built entirely from scratch (no chatbot frameworks)

---

## 🧠 How It Works

1. **Input text** is tokenized and lemmatized using NLTK
2. Words are converted into numerical features
3. A PyTorch neural network predicts the user’s intent
4. The chatbot selects a response based on the predicted intent

---

## 🛠️ Tech Stack

- **Python 3**
- **NLTK** – NLP preprocessing
- **PyTorch** – Neural network and training
- **NumPy** – Numerical operations

---

## 📦 Installation

Clone the repository:
```bash
git clone https://github.com/Zeareau/NLTK-PyTorch-Chatbot.git
cd NLTK-PyTorch-Chatbot

pip install torch nltk numpy

python -c "import nltk; nltk.download('punkt'); nltk.download('wordnet')"

python main.py

.
├── main.py          # Core chatbot logic
├── README.md        # Project documentation
└── intents.json     # (Optional) Intent definitions
