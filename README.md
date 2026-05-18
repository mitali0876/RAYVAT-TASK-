## Generative AI with LSTM - Text Generation

An end-to-end Deep Learning text generation system developed as part of the technical interview assessment for **Rayvat Outsourcing**. This project implements a Character-level Long Short-Term Memory (LSTM) Recurrent Neural Network to model language structure and generate coherent, stylistically accurate text based on a given prompt or seed input.

---

## 🚀 Features & Architecture

- **Data Preprocessing:** Automated text cleaning pipeline including lowercasing, selective punctuation stripping, tokenization, and vectorization.
- **Deep Learning Model:** A sequential stacked LSTM network built using TensorFlow and Keras.
  - `Embedding Layer`: Converts character tokens into 64-dimensional dense vectors.
  - `Stacked LSTM Layers`: 2 Layers with 256 memory units each to capture long-term contexts and stylistic nuances.
  - `Dropout Regularization`: Applied `0.2` dropout to eliminate overfitting.
  - `Dense Softmax Layer`: Maps outputs to vocabulary probability distributions.
- **Dynamic Sampling:** Implemented Temperature-based sampling (`temperature=0.5` to `1.2`) to control the creativity vs. predictability balance of the output.
- **Optimization:** Built using the `Adam` optimizer and monitored via `Categorical Crossentropy` loss with automated callbacks like `ModelCheckpoint` and `EarlyStopping`.

---

## 📊 Dataset Detail

- **Source:** Project Gutenberg's *The Complete Works of William Shakespeare*.
- **Volume:** Over 1,093,000+ characters with a unique vocabulary space of 33 structural characters.
- **Data Stream URL:** [TensorFlow Datasets Storage](https://storage.googleapis.com/download.tensorflow.org/data/shakespeare.txt)

---

## 🛠️ Tech Stack & Prerequisites

- **Language:** Python 3.11+
- **Core Frameworks:** TensorFlow 2.x, Keras 3
- **Libraries:** NumPy, Built-in Python String & OS modules

To install the required dependencies locally, run:
```bash
pip install tensorflow numpy RAYVAT-TASK-
