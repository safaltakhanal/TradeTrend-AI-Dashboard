# 📊 TradeTrend AI – Stock Dashboard  

The **TradeTrend AI Stock Dashboard** is an interactive web application that allows users to explore, analyze, and visualize stock market data in real time.  
It’s part of the larger **TradeTrend AI ecosystem**, which integrates **data pipelines, ML-based trend predictions, and portfolio insights** into one platform.  

---

## 🚀 Features
- 🔍 **Search** for stocks by ticker (e.g., AAPL, FB, GOOG)  
- 💸 **Quote** stocks (current price, percent change, open/high/low)  
- 📝 **Detailed Info** (name, currency, market cap, sector, etc.)  
- 📈 **Interactive Charts** (view stock performance over day/week/month/year)  
- 🌙 **Theme Switcher** (light/dark mode)  
- 💾 **MongoDB Integration** (store user preferences, portfolio, and custom datasets)  

---

## 🛠 Tech Stack
- **Frontend** → React + TailwindCSS  
- **Backend API** → Node.js + Express  
- **Database** → MongoDB  
- **Data Provider** → [Finnhub API](https://finnhub.io/)  

---

## 🏗️ System Architecture  

```mermaid
flowchart TD
    subgraph User["👤 User"]
        A1[React + Tailwind Dashboard]
    end

    subgraph Frontend["Frontend (Stock Dashboard)"]
        A1 -->|REST/GraphQL API Calls| B1
    end

    subgraph Backend["Backend (Node.js API)"]
        B1[Express/Node.js API]
        B1 --> C1[(MongoDB)]
        B1 --> D1[Finnhub API]
        B1 --> E1[TradeTrend ML API]
    end

    subgraph Data_Eng["Data Engineering & ML"]
        E1[ML Models API] -->|Predictions| A1
        F1[Data Pipeline Repo] -->|ETL Jobs| C1
        G1[Historical Market Data] --> F1
    end

