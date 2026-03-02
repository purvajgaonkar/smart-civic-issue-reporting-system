# Smart Civic Issue Reporting System (CIVIC CONNECT)

A scalable, AI-assisted civic issue reporting and resolution platform developed for Smart India Hackathon (SIH).

Smart Civic Issue Reporting System bridges the gap between citizens and government authorities by enabling transparent, efficient, and accountable civic issue management.

---

## 🚀 Problem Statement

Citizens often struggle to report civic issues effectively.  
Multiple reports create clutter and confusion.  
Manual triage delays resolution.  
There is limited transparency in government actions.

This system solves these problems through intelligent routing, geospatial duplicate detection, and real-time tracking.

---

## 💡 Solution Overview

Smart Civic Issue Reporting System is a crowdsourced civic platform that:

- Connects citizens and government departments
- Uses AI-assisted reporting
- Detects duplicate issues using geospatial indexing (within 50m radius)
- Routes issues automatically to relevant departments
- Provides real-time status updates
- Ensures public transparency and accountability

---

# 🏗 System Architecture

The system follows a full-stack architecture:

## 🖥 Frontend (React + TypeScript)

Located in `/frontend`

- React (TypeScript)
- Vite
- Tailwind CSS
- Context API
- Protected Routes
- Map-based visualizations
- Chatbot Interface
- Image Upload
- Role-based dashboards

### Key Capabilities

Citizen Side:
- AI chatbot-based issue reporting
- Voice & native language support
- Map-based nearby issue visualization
- Photo & video uploads
- Real-time status tracking
- Community engagement & voting

Government Side:
- Admin dashboard with analytics
- Heatmaps & department performance metrics
- Assigned issue queues
- Priority assignment
- Resolution logs
- Overdue alerts

---

## ⚙ Backend (Node.js + Express)

Located in `/backend`

- Node.js
- Express.js
- JWT Authentication
- Role-Based Access Control (RBAC)
- MongoDB with geospatial indexing
- RESTful API architecture
- Cloud media storage support

### Backend Features

- Master Issue + Multiple Reports structure
- Geospatial duplicate detection (50m radius)
- Automated department routing
- AI-generated titles
- Secure JWT authentication
- Audit & activity logging (who viewed, assigned, resolved)
- Role-based route protection

---

## 🗄 Database

- MongoDB
- Geospatial indexing for duplicate detection
- Issue tracking & resolution logs
- Department-based routing

---

# 📊 Advanced Features

- Interactive analytics dashboard
- Issues by category visualization
- Resolution trend charts
- Exportable CSV/PDF reports
- Public transparency dashboard
- Before/after resolution gallery
- High-level performance metrics

---

# 🎯 Impact

- Faster issue resolution
- Reduced administrative overhead
- Prevents duplicate reports
- Data-driven governance
- Increased citizen engagement
- Scalable for city-level deployment

---

# 🛠 Tech Stack

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS

### Backend
- Node.js
- Express.js
- JWT Authentication
- MongoDB

### Utilities
- Image upload handling
- Geospatial indexing
- Role-based middleware
- Audit logging

---

# ⚙ How to Run Locally

## Backend
cd backend
npm install
node server.js


## Frontend
cd frontend
npm install
npm run dev

Open:
http://localhost:5173


---

# 🏆 Hackathon Context

Developed for Smart India Hackathon (SIH) under the civic governance domain.

Team: eLeetCoders

The system demonstrates a scalable, secure, and intelligent civic engagement model suitable for municipal and state-level adoption.

---

# 📌 Key Highlights

- Full-stack architecture
- TypeScript frontend
- Role-based access control
- Geospatial duplicate detection
- Automated issue routing
- AI-assisted reporting
- Public transparency dashboard
- Production-style modular backend

---

# 👨‍💻 Author

Purvaj Gaonkar  
B.Tech, Computer Engineering  
Vidyalankar Institute of Technology