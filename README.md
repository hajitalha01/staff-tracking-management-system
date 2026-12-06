# Staff Tracking & Management System

A web-based Staff Tracking & Management System developed using Python and Django as a Final Year Project (FYP).

## About the Project

The Staff Tracking & Management System is designed to help administrators manage staff attendance, monitor staff locations, handle emergency alerts, and generate reports through a centralized web application.

The system also integrates AI-powered assistance and interactive maps to improve staff management and monitoring.

## Main Features

- User Authentication
- Staff Management
- Attendance Management
- Real-Time Location Tracking
- Geofencing
- OpenStreetMap Integration
- Emergency Alerts
- AI-Powered Assistant
- Attendance and Management Reports
- Admin Dashboard

## Technologies Used

- Python
- Django
- HTML5
- CSS3
- JavaScript
- Bootstrap
- SQLite / Configured Database
- OpenStreetMap
- Leaflet.js
- Google Gemini API
- OpenCV
- NumPy

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/hajitalha01/staff-tracking-management-system.git
cd staff-tracking-management-system
```

### 2. Create Virtual Environment

```bash
py -3.12 -m venv venv
```

### 3. Activate Virtual Environment

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Run Development Server

```bash
python manage.py runserver
```

Open your browser:

http://127.0.0.1:8000/

## Security Notes

- Never upload `.env` files.
- Never publish API keys or passwords.
- Keep your virtual environment out of GitHub.
- Use environment variables for sensitive information.

## Project Purpose

This project aims to simplify staff attendance management, location monitoring, emergency notification handling, and administrative operations through a centralized web-based system.

## Developer

Developed as a Final Year Project (FYP).

**Project Name:** Staff Tracking & Management System  
**Framework:** Django  
**Language:** Python