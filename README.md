Spam emails often contain repetitive patterns, suspicious keywords, and misleading content. This project trains a machine learning model on labeled email data to automatically identify such messages and help filter them efficiently.

The system processes raw email text, extracts meaningful features, and predicts whether the email is spam or not.

🧠 How It Works:-
Data Collection – Uses a labeled dataset containing spam and ham emails
Text Preprocessing
Lowercasing
Removing punctuation and stopwords
Tokenization and stemming

Feature Extraction

Bag of Words / TF-IDF Vectorization

Model Training

Trained using a machine learning classifier

Prediction

Classifies new emails as Spam or Ham

🛠️ Technologies Used

Python
Scikit-learn
Natural Language Processing (NLP)
Pandas
NumPy

📂 Project Structure
email-spam-detector/
│
├── dataset/              # Email dataset
├── model/                # Trained model files
├── spam_detector.py      # Main program
├── requirements.txt      # Required libraries
└── README.md             # Project documentation
