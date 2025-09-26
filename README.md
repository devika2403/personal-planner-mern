Personal Planner - Fullstack scaffold

Folders:
- backend: Express + MongoDB API
- frontend: Vite + React app

How to run:

1) Backend
cd backend
cp .env.example .env
# edit .env to set MONGO_URI and JWT_SECRET
npm install
npm run dev

2) Frontend
cd frontend
npm install
# optional: set VITE_API_URL in .env
npm run dev

The frontend expects the backend API at http://localhost:5000/api by default.
