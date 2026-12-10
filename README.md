📈 Stock Price & Trend Prediction Dashboard

A Machine Learning-based web application built using Python and Streamlit to analyze stock market data and predict stock prices and market trends.

🚀 Features

- Fetch historical and intraday stock market data using Yahoo Finance.
- Predict future stock prices using Machine Learning.
- Predict upward and downward market trends.
- Support for Intraday and Swing/Positional Trading analysis.
- Multiple ML models with ensemble prediction.
- Technical indicators such as Moving Average (MA) and RSI.
- Interactive stock charts and visualizations.
- Model performance evaluation using RMSE, MAPE and Accuracy.
- Download prediction results in CSV format.

🛠️ Technologies Used

Technology| Purpose
Python| Programming Language
Streamlit| Web Application
Pandas & NumPy| Data Processing
Scikit-learn| Machine Learning
XGBoost| Advanced ML Models (Optional)
yfinance| Stock Market Data
Plotly| Interactive Charts

🤖 Machine Learning Algorithms

Regression:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor (Optional)

Classification:

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier (Optional)

The application also supports ensemble predictions using multiple models.

📂 Project Structure

stock_prediction_dashboard/
│
├── app.py
├── requirements.txt
├── README.md
│
└── utils/
    ├── __init__.py
    ├── forecasting.py
    ├── indicators.py
    ├── models.py
    └── preprocessing.py

⚙️ Installation & Setup

1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the project folder

cd stock_prediction_dashboard

3. Install dependencies

pip install -r requirements.txt

4. Run the application

streamlit run app.py

The dashboard will open in your web browser.

🔮 Future Improvements

- Integrate Deep Learning models.
- Improve prediction performance.
- Add more technical indicators.
- Deploy the application online.

⚠️ Disclaimer

This project is developed for educational purposes. Stock price predictions are estimates based on historical market data and Machine Learning models. They are not guaranteed to be accurate and should not be considered financial advice.

👨‍💻 Developer

Vikram Chavan

B.Tech Computer Engineering Student

- GitHub: "ChavanVicky" (https://github.com/ChavanVicky)
- LinkedIn: "Vikram Chavan" (https://www.linkedin.com/in/vikram-chavan-656768302/)

---

⭐ If you find this project useful, consider giving it a star!