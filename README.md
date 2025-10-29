📧 Spam Message Detection using Machine Learning
🧠 Project Overview
This project is a Machine Learning-based spam detection system that classifies SMS or email messages as Spam (unwanted) or Ham (legitimate).
It uses a Naive Bayes classifier trained on a labeled dataset of real SMS messages to identify suspicious content such as fake offers, phishing links, or promotions.

🚀 Features


Detects whether a message is Spam or Not Spam (Ham)


Uses Natural Language Processing (NLP) to convert text into numeric data


Simple and fast Naive Bayes model


Allows custom user input for real-time prediction


Achieves high accuracy (usually 97–99%)



🧩 Technologies Used
Tool / LibraryPurposePythonProgramming languagePandasData handling and preprocessingScikit-learn (sklearn)ML model buildingCountVectorizerText-to-number conversionMultinomialNBNaive Bayes classificationTrain-Test SplitModel evaluation

📂 Dataset
The project uses the SMSSpamCollection dataset, which contains 5,572 SMS messages labeled as ham or spam.
You can download it from Kaggle:
🔗 SMSSpamCollection Dataset on Kaggle
After downloading, place the file in your project folder and rename it as:
datasets/SMSSpamCollection


🧱 Project Structure
📁 Spam-Detection-Project
│
├── 📄 practice.py          # Main Python script
├── 📄 README.md            # Project documentation
├── 📁 datasets
│    └── SMSSpamCollection  # Dataset file
└── 📁 models               # (optional) Save trained models


⚙️ Installation & Setup
1️⃣ Clone or Download this Repository
git clone https://github.com/yourusername/spam-detection.git
cd spam-detection

2️⃣ Install Dependencies
Make sure you have Python 3.8+ installed, then install required libraries:
pip install pandas scikit-learn

3️⃣ Add Dataset
Place the SMSSpamCollection file in your datasets/ folder.
4️⃣ Run the Script
python practice.py


🧠 How It Works


Load Dataset
Reads SMS messages labeled as spam or ham.


Preprocessing
Converts text data into a bag-of-words model using CountVectorizer.


Training
Trains a Naive Bayes classifier on 80% of the data.


Testing
Evaluates the model using the remaining 20% for accuracy.


Prediction
Takes user input and predicts whether the message is spam or not.



💬 Example Run
Model trained successfully ✅
Accuracy on test data: 98.56%

Enter an email/message to check:
> Congratulations! You have won $1,000,000! Click here to claim now!

Prediction: 🛑 Spam


📊 Results
MetricValueAccuracy97–99%AlgorithmMultinomial Naive BayesVectorizationBag of Words (CountVectorizer)

💡 Future Improvements


Use TF-IDF Vectorizer instead of CountVectorizer


Build a web app using Streamlit or Flask


Add email or WhatsApp message detection


Deploy as an API for real-time spam checking



👨‍💻 Author
Navin Raja J
AI & Data Science Graduate
📧 navinrajajoseph@gmail.com
📍 Devakottai, Sivagangai
