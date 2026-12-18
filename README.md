# Network Intrusion Detection System Using Machine Learning

## 1. Project Overview

The Network Intrusion Detection System (NIDS) is a machine learning-based cybersecurity project developed to detect malicious activities in network traffic. The system uses the Random Forest Classification algorithm to analyze network traffic data and identify whether the network activity is normal or represents a potential cyberattack.

The project uses the CIC-IDS2017 dataset, which contains both benign and malicious network traffic records. By training the machine learning model with this dataset, the system learns network traffic patterns and classifies activities into two categories: **BENIGN (Normal Traffic)** and **ATTACK (Malicious Traffic)**.

## 2. Objectives

- To develop a machine learning-based network intrusion detection system.
- To identify normal and malicious network traffic.
- To detect potential network attacks using the Random Forest algorithm.
- To preprocess and analyze network traffic datasets.
- To evaluate the performance of the trained machine learning model.
- To improve network security through automated intrusion detection.

## 3. Dataset Description

This project uses the CIC-IDS2017 dataset, which provides network traffic information for detecting different types of cyberattacks.

The following four dataset files are used:

1. Monday-WorkingHours.pcap_ISCX.csv
2. Tuesday-WorkingHours.pcap_ISCX.csv
3. Wednesday-workingHours.pcap_ISCX.csv
4. Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv

[Click here to Download the Datasets](https://drive.google.com/drive/folders/1nRklFqsVS16UOnIgQ1zLjhsjat0MZnzy?usp=sharing)

The dataset contains network traffic features such as flow duration, packet information, flow rates, and other network-related attributes.

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Random Forest Classifier
- Joblib
- Visual Studio Code

## 5. Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is a supervised machine learning algorithm that combines multiple decision trees to improve classification performance.

In this project, the Random Forest algorithm is used to classify network traffic into:

- BENIGN (0) – Normal network traffic.
- ATTACK (1) – Malicious network traffic.

The model uses 150 decision trees to learn patterns from the training dataset and predict whether incoming network traffic is normal or suspicious.

## 6. Data Preprocessing

The following preprocessing techniques are performed:

- Combining the four CIC-IDS2017 dataset files.
- Removing duplicate records.
- Handling missing values.
- Replacing infinite values with missing values.
- Converting network features into numerical format.
- Sampling benign traffic to manage class imbalance.
- Removing unnecessary identification columns.
- Splitting the dataset into training and testing data.

The dataset is divided into:
- 80% Training Data
- 20% Testing Data

Stratified splitting is used to maintain the class distribution.

## 7. Model Training

The Random Forest model is trained using the processed network traffic data.

Model configuration:
- Algorithm: Random Forest Classifier
- Number of Estimators: 150
- Maximum Depth: 20
- Minimum Samples Leaf: 2
- Class Weight: Balanced Subsample
- Random State: 42

After training, the model is saved using Joblib for future predictions.

## 8. Model Evaluation

The performance of the trained model is evaluated using the following metrics:

- Accuracy Score
- Precision Score
- Recall Score
- F1-Score
- Classification Report
- Confusion Matrix
- Feature Importance

These evaluation techniques help measure the model's ability to distinguish between normal and malicious network traffic.

## 9. Project Workflow

1. Collect network traffic datasets.
2. Load the CIC-IDS2017 CSV files.
3. Combine the datasets.
4. Perform data preprocessing and cleaning.
5. Separate input features and target labels.
6. Split the dataset into training and testing sets.
7. Train the Random Forest Classifier.
8. Evaluate the trained model.
9. Save the trained model using Joblib.
10. Predict normal and malicious network activities.

## 10. Expected Output

The system predicts the category of network traffic based on the trained machine learning model.

Example:

| Network Traffic | Prediction |
|---|---|
| Normal Traffic | BENIGN |
| Suspicious Traffic | ATTACK |
| Malicious Traffic | ATTACK |

## 11. Future Enhancements

- Develop a real-time network traffic monitoring system.
- Create a web-based interface for intrusion detection.
- Generate automatic alerts for suspicious network activities.
- Improve detection performance using advanced machine learning algorithms.
- Extend the system to identify different categories of cyberattacks.

## 12. Conclusion

The Network Intrusion Detection System demonstrates the application of machine learning in cybersecurity. By using the Random Forest Classification algorithm and CIC-IDS2017 dataset, the system analyzes network traffic and identifies potentially malicious activities.

This project provides a foundation for automated network intrusion detection and can be further developed into a real-time network security monitoring application.