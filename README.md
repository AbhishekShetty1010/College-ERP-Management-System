# 🎓 College ERP Management System

A full-stack College ERP (Enterprise Resource Planning) System built using the Django Framework. The application streamlines academic and administrative operations by providing a centralized platform for students, teachers, and administrators.

The system automates essential college workflows such as attendance management, marks management, timetable scheduling, student-teacher interactions, and administrative record management.

---

# 🚀 Features

## 👨‍🎓 Student Module

- Student Login
- View Personal Profile
- Check Attendance Records
- View Subject-wise Marks
- View Class Timetable
- Access Course Information

---

## 👨‍🏫 Teacher Module

- Teacher Login
- Manage Student Attendance
- Upload and Update Marks
- View Assigned Classes
- Access Timetable
- Manage Student Academic Records

---

## 👨‍💼 Admin Module

The Django Admin Panel provides complete control over the ERP system.

Admin can:

- Manage Students
- Manage Teachers
- Manage Departments
- Manage Courses
- Manage Subjects
- Manage Classes
- Manage Attendance
- Manage Marks
- Manage Timetable
- Create New Users
- Reset Attendance Session

---

# 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Backend Language |
| Django | Web Framework |
| SQLite | Database (Default) |
| HTML5 | Frontend |
| CSS3 | Styling |
| Bootstrap | Responsive UI |
| JavaScript | Client-side Functionality |

---


# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/College-ERP.git
```

Navigate to the project directory:

```bash
cd College-ERP
```

---

## 2. Create Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install django
```

Or if a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

---

## 4. Apply Database Migrations

```bash
python manage.py migrate
```

---

## 5. Run the Development Server

```bash
python manage.py runserver
```

The application will be available at:

```
http://127.0.0.1:8000/
```

---

# 🔑 Default Login Credentials

## Student Login

| Username | Password |
|----------|----------|
| abhishekh_121 | project123 |

---

## Teacher Login

| Username | Password |
|----------|----------|
| anil | project123 |

---

## Admin Login

Open

```
http://127.0.0.1:8000/admin
```

| Username | Password |
|----------|----------|
| admin | project123 |

---

# 👤 Create a New Admin User

```bash
python manage.py createsuperuser
```

Follow the prompts to create your own administrator account.

---

# 📊 Attendance Management

One of the unique features of the project is the **Attendance Reset Utility** available through the Django Admin Panel.

Navigate to:

```
Admin → Attendance
```

The admin can define:

- Start Date
- End Date

After submitting:

- Existing attendance records are removed.
- New attendance entries are automatically generated for the selected academic period.
- Attendance sessions are refreshed without manually recreating records.

This feature is useful when beginning a new semester or academic session.

---

# 📚 Modules

### Student Management

- Student Registration
- Student Profile
- Department Assignment
- Class Allocation

---

### Teacher Management

- Teacher Registration
- Subject Allocation
- Department Management
- Class Assignment

---

### Attendance Management

- Daily Attendance
- Subject-wise Attendance
- Attendance Percentage
- Attendance Reset

---

### Examination Management

- Internal Marks
- Subject-wise Marks
- Student Performance

---

### Timetable Management

- Weekly Timetable
- Teacher Schedule
- Class Schedule

---

### Course Management

- Departments
- Courses
- Subjects
- Classes

---

# 🗄️ Database

The project uses **SQLite** by default.

If required, the database can easily be migrated to:

- MySQL
- PostgreSQL
- MariaDB

using Django's ORM with minimal configuration changes.

---


# 🔒 Authentication

The application uses Django's built-in authentication system.

Features include:

- Secure Login
- Role-based Access
- Session Management
- Password Authentication

---

# 🌟 Future Improvements

- Email Notifications
- Online Assignment Submission
- Student Fee Management
- Library Management
- Online Examination Portal
- Result Analytics Dashboard
- PDF Report Generation
- REST API Integration
- Mobile Responsive Dashboard
- Docker Deployment
- PostgreSQL Support

---


# 📄 License

Demo code

---

# 🙌 Acknowledgements

- Django Documentation
- Python Community
- Bootstrap
- Open Source Contributors

