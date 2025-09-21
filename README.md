# Stock News SMS Alert

Python script that monitors stock prices and sends related news via SMS when the price moves significantly.  
Uses **Alpha Vantage** for stock data, **NewsAPI** for recent news, and **Twilio** for SMS delivery.

---

## Features
- Fetches **daily stock prices** from Alpha Vantage
- Calculates **percentage change** between yesterday and the day before
- If change > 5% → fetches the top 3 news articles from NewsAPI
- Formats headlines + brief descriptions
- Sends each article via **SMS** using Twilio


