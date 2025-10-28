# 🚀 Backend Developer Intern Project

This project demonstrates a **secure, scalable full-stack web application** built for the Backend Developer Intern assignment.

## 🧩 Tech Stack
- **Backend:** Node.js, Express, MongoDB (Mongoose)
- **Frontend:** React.js
- **Auth:** JWT-based authentication with role-based access control
- **Docs:** Swagger + Postman collection
- **Deployment:** Docker & Docker Compose

## 🔑 Features
✅ User Registration & Login  
✅ JWT Authentication & Role-based Access (User/Admin)  
✅ CRUD APIs for Tasks  
✅ Error Handling, Validation & Versioning  
✅ Dockerized Full-stack Setup  
✅ Swagger Documentation  
✅ Scalability Notes Included  

## 🐳 How to Run (Docker)
```bash
docker-compose up --build
```
Then open:
- Frontend → http://localhost:3000  
- Backend API → http://localhost:5000/api/v1  
- Swagger Docs → http://localhost:5000/api-docs

## 📦 Without Docker
```bash
# Backend
cd backend
npm install
npm run dev

# Frontend
cd ../frontend
npm install
npm start
```

## 🧠 Scalability Notes
- Use Redis caching and message queues (RabbitMQ/Kafka)
- Migrate to microservices for modular scalability
- Use load balancers and container orchestration (Kubernetes/ECS)
- Implement centralized logging (ELK stack) and monitoring (Prometheus)

## 🧰 GitHub Upload Instructions
```bash
git init
git add .
git commit -m "Backend Intern Project"
git branch -M main
git remote add origin https://github.com/<your-username>/backend-intern-project.git
git push -u origin main
```

## 📩 Submission Info
Email your GitHub repo link along with log files to:
- saami@bajarangs.com
- nagasai@bajarangs.com
- chetan@bajarangs.com  
CC: sonika@primetrade.ai

---
**Created by:** Harsh Urkude  
**Role Applied:** Backend Developer Intern  
**Date:** 2025
