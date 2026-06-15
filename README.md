# Student Management System

A simple Python-based student management system using SQLite.

## Setup

1. Open a terminal in the project root:
   ```powershell
   cd 'C:\Users\91850\Desktop\git demo\StudentManagementSystem'
   ```
2. Create and activate a virtual environment (optional but recommended):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Initialize the database:
   ```powershell
   python -m src.main
   ```
   Choose option `1` to initialize the database and `2` to load sample data.

## Files

- `database/schema.sql` - SQLite schema for students, courses, and enrollments
- `database/sample_data.sql` - Example seed data
- `src/db_connection.py` - Database connection and initialization
- `src/student.py` - Student CRUD operations
- `src/course.py` - Course CRUD operations
- `src/enrollment.py` - Enrollment functions
- `src/reports.py` - Reporting utilities
- `src/main.py` - Command-line interface

## Run Command Line App

Execute from the project directory:
```powershell
python -m src.main
```

## Run Web App

Execute from the main `git demo` folder:
```powershell
cd "C:\Users\91850\Desktop\git demo"
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Or execute from this project directory:
```powershell
python -m pip install -r requirements.txt
python -m src.web_app
```

Then open this URL in your browser:
```text
http://127.0.0.1:5000
```
