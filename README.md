# SnapLink 🔗

A full-stack URL shortener built to create and manage short links with a lightweight, responsive interface and a FastAPI backend.

## ✨ Features

- Generate shortened URLs.
- Redirect users through short links.
- Manage URL data using PostgreSQL.
- Redis integration for caching.
- RESTful API architecture.
- Responsive frontend interface.

## 🛠️ Tech Stack

**Frontend**
- React
- JavaScript
- HTML & CSS

**Backend**
- Python
- FastAPI
- REST APIs

**Database & Caching**
- PostgreSQL
- Redis

**Deployment & Tools**
- Vercel
- Render
- Git & GitHub

## 📁 Project Structure

```text
SnapLink/
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── hashing.py
│   └── requirements.txt
│
└── README.md
```

## 🚀 Running Locally

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## 🌐 Deployment

- Frontend: Vercel
- Backend: Render

## 🌐 Live Demo
https://snaplink-frontend-eight.vercel.app/

## 👩‍💻 Author

**Srishti Sinha**

[GitHub](https://github.com/sriicodes) · [LinkedIn](https://www.linkedin.com/in/srishtisinha3006/)
