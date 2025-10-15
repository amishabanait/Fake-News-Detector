# Fake News Detector

This project is a simple Fake News Detector web application built using Python, Streamlit, and machine learning techniques. It allows users to input news articles and predicts whether the news is real or fake.

## Features
- Text preprocessing with stemming and stopword removal
- TF-IDF vectorization of news content
- Logistic Regression model for classification
- Interactive web interface using Streamlit

## How It Works
1. **Data Loading**: Reads a dataset (`train.csv`) containing news articles with labels (real or fake).
2. **Preprocessing**: Combines author and title, removes stopwords, and applies stemming.
3. **Feature Extraction**: Converts text to numerical features using TF-IDF.
4. **Model Training**: Splits the data and trains a Logistic Regression classifier.
5. **Prediction**: User inputs news text, which is preprocessed and classified as real or fake.

## Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn
- nltk
- streamlit

## Setup Instructions
1. Clone the repository:
   ```sh
   git clone https://github.com/amishabanait/Fake-News-Detector.git
   cd Fake-News-Detector
   ```
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
   Or install manually:
   ```sh
   pip install pandas numpy scikit-learn nltk streamlit
   ```
3. Download NLTK stopwords (first run will do this automatically):
   ```python
   import nltk
   nltk.download('stopwords')
   ```
4. Place your `train.csv` dataset in the project directory.
5. Run the Streamlit app:
   ```sh
   streamlit run app.py
   ```

## Usage
- Enter a news article in the input box on the web page.
- The app will display whether the news is real or fake.

## File Structure
- `app.py` - Main application file
- `train.csv` - Dataset file (not included)
- `FirstNotebook.ipynb` - (Optional) Jupyter notebook for exploration

## License
This project is for educational purposes.
