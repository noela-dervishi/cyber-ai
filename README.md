# Cybersecurity Threat Detection System

## Overview

The Cybersecurity Threat Detection System* uses machine learning techniques such as Random Forest to classify network traffic. The system is built using the NSL-KDD dataset and deployed as a Streamlit application. The machine learning model predicts whether a given network connection is "normal" or "an attack".

Key features include:
- **Real-time prediction**: Users can input traffic features and instantly get predictions (Normal/Attack).
- **Prediction History**: Displays a history of previous predictions and a count plot.
- **Model Evaluation**: Shows performance metrics like precision, recall, and confusion matrix.

## Installation

### Prerequisites
1. **Python 3.7** or higher
2. Install the dependencies listed in `requirements.txt`.
### Install Dependencies
Create a virtual environment and install the required libraries using `pip`:
```bash
py -m pip install -r requirements.txt
```
### Dataset
The model is trained on the **NSL-KDD dataset**. To train the model, you need to download the dataset (`KDDTrain+.csv`) from the UCI Machine Learning Repository or other sources. Place the dataset in the `data/` directory.

## Usage

### 1. Train the Model
```bash
py main.py
```
### 2. Run the Streamlit Dashboard
```bash
py -m streamlit run dashboard.py
```

## Streamlit Dashboard Interface
The dashboard allows users to interact with the machine learning model via an intuitive interface.

### Input Features
The dashboard provides a form to input various network traffic features, such as:
- **Duration**: The duration of the connection (in seconds).
- **Protocol Type**: The protocol used for communication (e.g., TCP, UDP, ICMP).
- **Service**: The service being used for the communication (e.g., HTTP, FTP, SMTP).
- **Flag**: The flag associated with the connection (e.g., REJ, RSTO).
- **Source/Destination Bytes**: The amount of data transferred.
- **Login Information**: Various login-related features, such as the number of failed logins or whether the user is logged in.

### Prediction & History
- **Prediction**: Upon clicking the "Predict" button, the system outputs whether the network connection is "Normal" or an "Attack".
- **Prediction History**: Displays a history of past predictions, including a count plot of Normal vs. Attack predictions, and a table of the last 10 predictions.

### Model Evaluation
As users submit multiple predictions, the system computes and displays:
- **Confusion Matrix**: A heatmap that visualizes the performance of the model.
- **Classification Report**: A detailed report showing precision, recall, F1-score, and other evaluation metrics.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
