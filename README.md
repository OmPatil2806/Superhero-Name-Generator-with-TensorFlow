# 🦸 Superhero Name Generator with TensorFlow

##  Project Overview

**Superhero Name Generator with TensorFlow** is a deep learning project focused on generating creative and realistic superhero and supervillain names using a **character-level language model**.

The project leverages **Natural Language Processing (NLP)** and **Deep Learning** techniques to learn character patterns from existing superhero names and generate new names using an autoregressive text generation approach.

---

##  Project Objective

Naming characters for comics, games, or movies can be creative but time-consuming. This project automates that process by training a neural network to generate unique and human-like superhero names.

Key objectives include:
-  Learning character-level patterns from real data  
-  Generating creative and realistic names  
-  Demonstrating NLP and deep learning concepts  
-  Building an end-to-end text generation pipeline  

---

##  Data Source

The dataset contains a curated list of superhero and supervillain names.

**Dataset Repository:**  
https://github.com/am1tyadav/superhero

---

##  Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

##  Model Architecture

The project uses a hybrid **CNN–LSTM** architecture:

1. **Embedding Layer** – Converts characters into dense vectors  
2. **Conv1D Layer** – Captures local character patterns  
3. **MaxPooling Layer** – Reduces feature dimensionality  
4. **LSTM Layer** – Learns long-term dependencies  
5. **Dense Softmax Layer** – Predicts the next character  

---

##  Project Workflow

1. Load and preprocess the dataset  
2. Apply character-level tokenization  
3. Generate progressive input sequences  
4. Pad sequences to a fixed length  
5. Split data into training and validation sets  
6. Train the CNN–LSTM model  
7. Generate names using autoregressive prediction  

---

## 📈 Model Training Details

- **Loss Function:** Sparse Categorical Crossentropy  
- **Optimizer:** Adam  
- **Early Stopping:** Enabled  
- **Metrics:** Accuracy  

---

# Clone the repository
git clone https://github.com/your-username/Superhero-Name-Generator-with-TensorFlow.git

# Install dependencies
pip install tensorflow numpy matplotlib seaborn scikit-learn

##  Key Learnings

- Character-level NLP modeling  
- Text preprocessing and tokenization  
- CNN and LSTM integration  
- Autoregressive text generation  
- Model evaluation and visualization  

---

##  Future Improvements

- Temperature-based sampling for creativity control  
- Streamlit web app deployment  
- Larger or themed datasets  
- Bidirectional LSTM experimentation  

---

## 👤 Author
**Om Patil**  
Machine Learning & Data Science Enthusiast  

