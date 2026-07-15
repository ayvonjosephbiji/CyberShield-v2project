# CyberShield v2

CyberShield v2 is a hybrid phishing email detection system built using Python. The project analyses Gmail emails using both rule-based detection and machine learning to identify potential phishing attacks and provide security recommendations.

---

## Features

- Gmail API Integration
- Google OAuth 2.0 Authentication
- Fetches emails from Gmail
- Rule-Based Phishing Detection
- TF-IDF Feature Extraction
- Random Forest Machine Learning Model
- Hybrid Decision Engine
- Risk Assessment
- Security Recommendations
- Final CyberShield Report

---

## Technologies Used

- Python 3.8
- Gmail API
- Google OAuth 2.0
- Scikit-learn
- Pandas
- NumPy

---

## Project Structure

```
CyberShieldV2/
│
├── dataset/
├── ml/
├── models/
├── email_analyzer.py
├── gmail_auth.py
├── gmail_fetch.py
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Dataset

The project uses the SMS Spam Collection Dataset to train the machine learning model.

- Total Messages: 5,572
- Legitimate Messages (Ham): 4,825
- Spam Messages: 747

---

## Machine Learning Model

- Feature Extraction: TF-IDF
- Classifier: Random Forest
- Accuracy: 97.49%

---

## How It Works

1. Authenticate with Gmail using Google OAuth 2.0.
2. Retrieve emails from the Gmail inbox.
3. Perform rule-based analysis using phishing keywords and URL detection.
4. Convert email text into TF-IDF feature vectors.
5. Classify emails using the Random Forest model.
6. Combine rule-based and machine learning results.
7. Generate a final phishing decision.
8. Display security recommendations.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/CyberShield-v2.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Place your Gmail API `credentials.json` file in the project directory.

Run the application:

```bash
python main.py
```

---

## Example Output

The application performs the following steps:

- Gmail Authentication
- Email Fetching
- Rule-Based Detection
- Risk Assessment
- Machine Learning Prediction
- Hybrid Decision
- Security Recommendations
- Final CyberShield Report

---

## Author

**Ayvon Joseph Biji**

GitHub: https://github.com/ayvonjosephbiji/CyberShield-v2project.git

---

## Disclaimer

This project is intended for educational, research, and personal learning purposes. Users must configure their own Gmail API credentials before running the application.
