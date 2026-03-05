# Student Management System

A web-based student management system built with Django 6.0. It provides role-based dashboards for administrators, teachers, and students to manage academic records, course enrollments, attendance, grades, and reports.

## Features

### Admin
- Dashboard with summary statistics (students, teachers, courses, enrollments, departments)
- Manage students, teachers, courses, departments, enrollments, and schedules (CRUD)
- Review and approve/reject report requests
- Quick actions panel

### Teacher
- View assigned courses and enrolled students
- Mark attendance (Present, Absent, Late, Excused)
- Generate attendance reports
- Add and manage grades (midterm, final, total, letter grade, GPA)
- Review absence requests from students

### Student
- View enrolled courses and grades
- View attendance history
- Submit absence requests with reasons
- Request academic reports

## Tech Stack

- **Backend:** Python, Django 6.0
- **Database:** SQLite (default)
- **Frontend:** Django templates
- **Auth:** Django built-in authentication with role-based access control

## Project Structure

```
student_management_system/
├── config/                  # Django project settings, URLs, WSGI/ASGI
├── apps/
│   ├── accounts/            # Authentication, user profiles, role management
│   ├── students/            # Student records
│   ├── teachers/            # Teacher records
│   ├── courses/             # Courses, enrollments, schedules
│   ├── departments/         # Department records
│   ├── grades/              # Grade records (midterm, final, GPA)
│   ├── attendances/         # Attendance tracking, absence requests
│   └── reports/             # Report request workflow
├── templates/               # HTML templates organized by role/app
├── manage.py
└── db.sqlite3
```

## Setup

### Prerequisites

- Python 3.13+

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd student_management_system
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install django
   ```

4. Run migrations:
   ```bash
   python manage.py migrate
   ```

5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```

6. Start the development server:
   ```bash
   python manage.py runserver
   ```

7. Open http://127.0.0.1:8000/ in your browser.

## User Roles

| Role    | Description                                       |
|---------|---------------------------------------------------|
| Admin   | Full system access, manages all entities           |
| Teacher | Manages attendance and grades for assigned courses |
| Student | Views own courses, grades, and attendance          |

Roles are assigned via the `Profile` model linked to Django's built-in `User`. After creating a user, assign a role through the Django admin panel at `/admin/`.
