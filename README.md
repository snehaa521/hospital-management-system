<div align="center">

# 🏥 Hospital Management System
### *Acorix HealthHub*

**A role-based web app that automates clinical workflows, appointment scheduling and medical records.**

![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) ![Celery](https://img.shields.io/badge/celery-%2337814A.svg?style=for-the-badge&logo=celery&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

<div align="center">

▶️ **[Watch the 1-minute demo](YOUR_DEMO_LINK)**

</div>

---

## 📖 Overview

Hospitals handle many things at once: doctors, appointment slots, patient records and daily reminders. This project brings all of it into **one web platform** so that work which is usually done by hand becomes faster and easier to manage.

The app has **separate dashboards for each role**, uses **Redis caching** to keep APIs fast, and runs **Celery background jobs** for reminders, monthly reports and CSV exports, so users never have to wait for heavy tasks.

---

## ✨ Features

### 👩‍💼 Admin
- Dashboard with live totals of **doctors, patients, appointments and departments**
- **Add, edit, blacklist or remove doctors**
- Manage **patients, all appointments and departments** in separate tabs
- **Search** by name, ID or specialization

### 👨‍⚕️ Doctor
- Personal dashboard showing **total patients, completed and upcoming appointments, and available slots**
- View appointments with status (Booked, Completed, Cancelled) and **search by patient, ID or status**
- Open each patient's **medical history** and **manage treatment records**
- Set and update **availability** slots

### 🧑‍🤝‍🧑 Patient
- **Sign up and log in** securely with a personal account
- **Book appointments** with doctors by department
- **My Appointments:** view, edit or cancel bookings and check treatment data
- **Edit profile** details at any time

### ⚙️ Automation & Performance
- ⏰ **Automated reminders** sent by Celery background jobs
- 📊 **Monthly reports** generated automatically
- 📁 **Async CSV exports** that run in the background, so the app stays responsive
- ⚡ **Redis-backed API caching** to speed up repeated requests
- 🔐 **Role-based access**, so each user only sees what they need

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| 🎨 Frontend | Vue.js, Bootstrap, HTML/CSS |
| 🧠 Backend | Python (Flask) |
| 🗄️ Database | SQLite |
| ⚡ Caching | Redis |
| 📬 Background Jobs | Celery (with Redis) |

---

## 🧩 How It Works

```mermaid
flowchart LR
    A[Vue.js Frontend] -->|API requests| B[Flask Backend]
    B --> C[(SQLite Database)]
    B <-->|Cached responses| D[(Redis Cache)]
    B -->|Queues tasks| E[Celery Workers]
    E --> F[Reminders]
    E --> G[Monthly Reports]
    E --> H[CSV Exports]
```

---

## 📸 Screenshots

> All screenshots use dummy data only.

| Home Page | Login |
|:---:|:---:|
| ![Home](screenshots/home.png) | ![Login](screenshots/login.png) |

| Admin Dashboard | Doctor Dashboard |
|:---:|:---:|
| ![Admin Dashboard](screenshots/admin-dashboard.png) | ![Doctor Dashboard](screenshots/doctor-dashboard.png) |

| Patient: My Appointments | Patient Sign Up |
|:---:|:---:|
| ![My Appointments](screenshots/patient-appointments.png) | ![Sign Up](screenshots/signup.png) |

---

## 📚 What I Learned

- Designing **role-based access** for different types of users
- Making APIs faster with **Redis caching**
- Moving heavy work (reports, exports, reminders) to **Celery background jobs**
- Connecting a **Vue.js frontend** with a **Flask REST backend**

---

## 📌 Note

This is a **course project** built for learning. To respect course guidelines and avoid plagiarism, the full source code is **not shared publicly**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](YOUR_LINKEDIN_URL) [![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR_GITHUB_USERNAME)
