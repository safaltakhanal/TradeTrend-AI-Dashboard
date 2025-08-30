# 🖥️ TradeTrend AI – Backend API (Server)

This folder contains the **backend server** for the [TradeTrend AI Stock Dashboard](../README.md).  
It is built using **Node.js (Express)** and **MongoDB**, and serves as the middle layer between the **frontend dashboard**, **database**, and external services (e.g., [Finnhub API](https://finnhub.io/) & ML models).  

---

## 🚀 Features
- 🌐 REST API endpoints for:
  - Stock search & quotes (via Finnhub API)
  - User portfolio & preferences (stored in MongoDB)
  - Historical data queries
  - Future ML predictions (from TradeTrend AI ML service)
- 🗄️ MongoDB integration for persistent storage
- 🔑 Secure environment variable handling
- ⚡ Lightweight & production-ready (Docker support)

---

## 🛠 Tech Stack
- **Runtime** → Node.js (Express)  
- **Database** → MongoDB (local or Atlas)  
- **External API** → Finnhub API (real-time stock data)  
- **Future Integration** → TradeTrend AI ML API (for predictions)  

---

## 📂 Project Structure
server/
│── src/
│ ├── routes/ # API route definitions
│ ├── controllers/ # Request handlers
│ ├── models/ # MongoDB models (Mongoose schemas)
│ ├── services/ # External API services (e.g., Finnhub)
│ ├── config/ # DB & environment config
│ └── app.js # Express app entry point
│
│── .env # Environment variables
│── Dockerfile # Docker build file
│── docker-compose.yml # Compose for API + MongoDB
│── package.json # Dependencies & scripts


---
📡 Example API Endpoints

GET /api/stocks/:symbol → Fetch stock quote from Finnhub

GET /api/stocks/:symbol/history?range=1m → Get historical chart data

POST /api/portfolio → Save user portfolio in MongoDB

GET /api/portfolio/:userId → Retrieve user portfolio
