# Project

This project includes a Vite + React frontend and an Express backend.

How to run locally without Docker:
- Frontend: `cd frontend && npm install && npm run dev` (runs on 5173)
- Backend: `cd backend && npm install && node index.js` (runs on 5000)

How to run with Docker Compose:
- `docker compose up --build`
- Frontend will be available at http://localhost:3000 (proxied to backend at /api)

Notes:
- Variant B contains only the frontend files.
- Variant C contains frontend + backend + docker-compose.yml.
- Variant A contains the full project (same as C).
