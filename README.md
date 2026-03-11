# Spam Email Classification using RNN-LSTM

## Overview

This project implements a deep learning model for spam email classification using Recurrent Neural Networks (RNN) with LSTM.

The goal of this project is to classify email messages into spam or ham (not spam) by learning patterns from the text content of emails.

The model uses an Embedding layer to convert words into dense vectors and an LSTM network to capture sequential patterns in the text data.


## Dataset

The dataset used in this project contains email messages labeled as spam or ham.

Dataset structure:

| Column | Description                               |
| ------ | ----------------------------------------- |
| label  | Email label (ham = not spam, spam = spam) |
| text   | Email message content                     |

Total samples used in the project: 238111 emails.

Label encoding used:

ham → 0
spam → 1


## Data Preprocessing

Several preprocessing steps were applied to clean and prepare the text data.

1. Converted all text to lowercase
2. Removed special characters using regular expressions
3. Encoded labels into numerical format
4. Tokenized the text using Keras Tokenizer
5. Converted text into integer sequences
6. Applied sequence padding so all sequences have equal length
7. Removed extremely long sequences to improve training stability

Final sequence length used for training: 350 tokens.


## Model Architecture

The deep learning model was built using TensorFlow and Keras.

Architecture:

Embedding Layer
LSTM Layer (64 units)
Dropout Layer (0.5)
Dense Output Layer (Sigmoid activation)

Loss function: Binary Crossentropy
Optimizer: Adam
Metric: Accuracy


## Training Configuration

Epochs: 5
Batch size: 128
Validation split: 20 percent

The model learns sequential relationships in the text to distinguish spam emails from legitimate messages.


## Model Performance

Training Accuracy: around 98 percent
Test Accuracy: 97.98 percent

The LSTM model effectively captures patterns in the email text and performs accurate spam detection.


## Technologies Used

Python
TensorFlow / Keras
NumPy
Pandas
Scikit-learn
Natural Language Processing


## Project Workflow

1. Load dataset
2. Data cleaning and preprocessing
3. Label encoding
4. Text tokenization
5. Sequence padding
6. Train-test split
7. Build RNN-LSTM model
8. Train the model
9. Evaluate model performance
10. Predict sample emails


## Conclusion

This project demonstrates how Recurrent Neural Networks (RNN) and LSTM can be used for Natural Language Processing tasks such as spam email detection.

By using an embedding layer and LSTM network, the model learns sequential patterns in email text and achieves strong classification performance.

