# 🎓 CampusShots — Placement Management System

CampusShots is a full-stack web application built using Flask that streamlines campus placement processes by managing student eligibility, application tracking, and proof verification in a centralized platform.


---

## 📌 Problem Statement

During placement season, students often share application screenshots in WhatsApp groups, creating clutter and making it difficult for placement coordinators to track:

* Who is eligible
* Who has applied
* Who is pending

CampusShots solves this by providing a **centralized, structured system**.

---

## 💡 Features

### 👨‍🎓 Student Portal

* Register with academic details (CGPA, backlogs, attendance)
* View all placement drives
* Automatic eligibility check per drive
* Clear “Why Not Eligible” reasons
* Upload proof (screenshot/PDF)
* Track application status

---

### 🧑‍💼 Admin Panel

* Add and manage placement drives
* Define eligibility criteria (CGPA, backlogs, attendance)
* View eligible vs applied students
* Verify or reject submissions
* Dashboard analytics

---

### 🧠 Smart Eligibility Engine

* Dynamically checks eligibility for each drive
* Provides specific rejection reasons:

  * Low CGPA
  * Excess backlogs
  * Low attendance

---

### 🌟 Success Stories

* Showcase selected students
* Include LinkedIn profiles for guidance

---

## 🛠️ Tech Stack

* **Backend:** Flask (Python)
* **Frontend:** HTML, CSS, Bootstrap 5
* **Database:** SQLite (SQLAlchemy ORM)
* **Authentication:** Flask-Login
* **File Handling:** Secure uploads with validation

---

## 📁 Project Structure

```
campusshots/
├── app/
│   ├── models.py
│   ├── routes/
│   ├── templates/
│   └── static/
├── uploads/
├── config.py
├── run.py
└── requirements.txt
```

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/your-username/campusshots.git
cd campusshots
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python run.py
```

Open:
👉 http://localhost:5001

---

## 🔐 Default Admin Login

```
Email: admin@campusshots.com
Password: admin123
```

---

## 📸 Screenshots

*(Add UI screenshots here for better impact)*

---

## 🚀 Future Enhancements

* 📊 Advanced analytics dashboard
* 🔔 Email/SMS notifications
* ☁️ Cloud storage for uploads
* 🤖 AI-based resume/job matching

---

## 🎯 Use Cases

* Colleges managing placement drives
* Placement coordinators tracking applications
* Students checking eligibility instantly

---

## 👩‍💻 Author

Gungun singhal
B.Tech CSE Student

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
