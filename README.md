# CyberShield-v2project
Hybrid Phishing Email Detection System using Gmail API, TF-IDF and Random Forest

# CyberShield v2

CyberShield v2 is a hybrid phishing email detection system developed as part of an MSc Cyber Security project.

The system connects to a user's Gmail account using the Gmail API, analyses emails using both rule-based detection and machine learning, and classifies emails as SAFE, SUSPICIOUS, or HIGH RISK. It also provides security recommendations based on the final decision.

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
└── requirements.txt
```

---

## Dataset

The project uses the SMS Spam Collection Dataset for training the Random Forest machine learning model.

Dataset Details:

- Total Messages: 5,572
- Legitimate Messages (Ham): 4,825
- Spam Messages: 747

---

## Machine Learning Model

- Feature Extraction: TF-IDF
- Classifier: Random Forest
- Accuracy: 97.49%

---

## How to Run

### 1. Install the required packages

```bash
pip install -r requirements.txt
```

### 2. Add your Gmail API credentials

Place your `credentials.json` file in the project folder.

### 3. Run the application

```bash
python main.py
```

The application will:

- Authenticate with Gmail
- Retrieve emails
- Analyse each email
- Generate phishing detection results
- Display security recommendations

---

## Example Output

The CyberShield system performs the following steps:

1. Gmail Authentication
2. Email Fetching
3. Rule-Based Detection
4. Risk Assessment
5. Machine Learning Prediction
6. Hybrid Decision
7. Security Recommendations
8. Final CyberShield Report

---

## Author

**Ayvon Joseph Biji**

MSc Cyber Security

University of Aberdeen

---

## License

This project was developed for educational and research purposes.
