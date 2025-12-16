# 🍽️ MERN Restaurant Reservation System

A full-stack **MERN (MongoDB, Express, React, Node.js)** web application for restaurant table reservations.  
The project provides a modern, responsive UI for users and a backend API to store reservation data securely.

---

## 🚀 Features

- 📄 Single-page restaurant website
- 🧭 Smooth scroll navigation (React Scroll)
- 📅 Table reservation form
- 🔔 Toast notifications for success & errors
- 🗄️ MongoDB database integration
- 🔐 Secure environment variable handling
- 🌐 Fully deployable (Vercel + Render)

---

## 🛠️ Tech Stack

### Frontend
- React (Vite)
- Axios
- React Scroll
- React Router DOM
- CSS / Tailwind
- React Icons
- React Hot Toast

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- CORS
- dotenv

---

## 📁 Project Structure

```
MERN_STACK_RESTAURANT_RESERVATION/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── database/
│   ├── middlewares/
│   ├── app.js
│   ├── server.js
│   └── config.env
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── restApi.json
│   └── vite.config.js
│
└── README.md
```

---

## ⚙️ Environment Variables

### Backend (`config.env`)

```env
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/restaurant
FRONTEND_URL=http://localhost:5173
```

> ⚠️ Do NOT push `config.env` to GitHub.

---

### Frontend (Vercel)

```env
VITE_API_URL=https://your-backend-url.onrender.com/api/v1
```

---

## 🧑‍💻 Local Development Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/mern-restaurant-reservation.git
cd mern-restaurant-reservation
```

---

### 2️⃣ Backend Setup

```bash
cd backend
npm install
npm start
```

Backend runs on:
```
http://localhost:4000
```

---

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:
```
http://localhost:5173
```

---

## 🔄 API Endpoint

### Reservation API

```
POST /api/v1/reservation/send
```

---

## 🌍 Deployment

- **Frontend:** Vercel (Root: `frontend`)
- **Backend:** Render (Node.js Web Service)
- Environment variables configured via dashboards

---

## 👨‍💻 Author

**Rakshit Kumar**  
MERN Stack Developer  

⭐ If you like this project, consider giving it a star!
