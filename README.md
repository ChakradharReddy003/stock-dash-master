# 📈 Stock Price Dashboard & Prediction System

A web-based Stock Price Visualization and Prediction Dashboard built using Python, Dash, Plotly, and Machine Learning.
This application allows users to select stock tickers, choose date ranges, visualize historical prices, and view predictive insights.

## 🚀 Features
- Interactive stock price charts (Open & Close prices)
- Date range selection for historical data
- Stock ticker selection
- Real-time stock data fetching using Yahoo Finance
- Stock price prediction using Machine Learning (SVR)
- Responsive and interactive Dash web interface

## 🛠️ Technologies Used
- Python
- Dash
- Plotly
- Pandas
- NumPy
- yFinance
- Scikit-learn (SVR)

## 📂 Project Structure
stock-dash-master/
├── app.py                  # Main Dash application
├── model.py                # Machine Learning prediction logic
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
└── assets/                 # CSS / static assets (if any)

## ⚙️ Installation & Setup
1. Clone the repository
git clone https://github.com/ChakradharReddy003/stock-dash-master.git
cd stock-dash-master

2. Install dependencies
pip install -r requirements.txt

3. Run the application
python app.py

4. Open in browser
http://127.0.0.1:8050/

## 📊 How It Works
1. User selects a stock ticker
2. Chooses a date range
3. Application fetches historical data using yFinance
4. Interactive graphs are generated using Plotly
5. Machine Learning model predicts stock price trends
6. Results are displayed in real time on the dashboard

## 📈 Machine Learning Model
Algorithm: Support Vector Regression (SVR)
Input: Historical stock price data
Output: Predicted stock price trend
Purpose: Understanding stock market movement patterns

## 🔮 Future Enhancements
- Add technical indicators (RSI, MACD, Moving Averages)
- Integrate stock news sentiment analysis
- Improve mobile responsiveness
- Deploy on cloud platforms (Render / AWS / Heroku)
- User authentication & personalized watchlists

## 👨‍💻 Author
Chakradhar Reddy  
Python Developer | Data Science & Machine Learning Enthusiast  

## ⭐ Acknowledgements
- Yahoo Finance API
- Plotly & Dash Documentation
- Scikit-learn Community

## 📜 License
This project is created for educational purposes.
