# Email Spam Detection

A machine learning web application for detecting spam SMS/email messages using Multinomial Naive Bayes classifier. Built with Flask and scikit-learn.

## Features

- 🔍 Real-time spam detection
- 🌐 Web-based interface
- 📊 High accuracy classification
- 🚀 Easy to use and deploy

## Project Structure

```
Email_Spam_Detection/
├── app (2).py          # Flask web application
├── train.py            # Model training script
├── templates/
│   └── index.html      # Web interface template
├── spam_model.pkl      # Trained model (generated after training)
├── vectorizer.pkl      # Text vectorizer (generated after training)
└── spam.csv            # Dataset (not included in repo)
```

## Requirements

- Python 3.7+
- Flask
- scikit-learn
- pandas
- joblib
- numpy

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yashwanthMm01/Email_Spam_Detection.git
cd Email_Spam_Detection
```

2. Install required packages:
```bash
pip install flask scikit-learn pandas joblib numpy
```

3. Prepare the dataset:
   - Place your `spam.csv` file in the project directory
   - The CSV should have columns: `v1` (labels) and `v2` (messages)

4. Train the model:
```bash
python train.py
```

This will generate:
- `spam_model.pkl` - The trained model
- `vectorizer.pkl` - The text vectorizer

## Usage

1. Run the Flask application:
```bash
python "app (2).py"
```

2. Open your browser and navigate to:
```
http://localhost:5000
```

3. Enter an SMS/email message in the text area and click "Predict"

## How It Works

1. **Training Phase** (`train.py`):
   - Loads the spam dataset
   - Converts text messages to numerical features using CountVectorizer
   - Trains a Multinomial Naive Bayes classifier
   - Saves the trained model and vectorizer

2. **Prediction Phase** (`app (2).py`):
   - Loads the pre-trained model and vectorizer
   - Transforms input message using the same vectorizer
   - Predicts whether the message is spam or ham (not spam)
   - Displays the result on the web interface

## Model Performance

The model uses Multinomial Naive Bayes classifier which typically achieves high accuracy on text classification tasks. Run `train.py` to see the accuracy score on the test set.

## Technologies Used

- **Flask**: Web framework
- **scikit-learn**: Machine learning library
- **Multinomial Naive Bayes**: Classification algorithm
- **CountVectorizer**: Text feature extraction
- **Bootstrap**: Frontend styling

## License

This project is open source and available for educational purposes.

## Author

yashwanthMm01

