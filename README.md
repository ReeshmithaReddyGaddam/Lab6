# Lab 6 — Flask & Django Web Applications (Windows)

## Overview  
This lab demonstrates building two simple web apps using Flask and Django.  .

---

## Flask Application (`flask_app`)

### Steps
1. Open **PowerShell** or **Command Prompt**  
2. Navigate to your Flask folder:
   ```bash
   cd flask_app
   ```
3. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
4. Install Flask:
   ```bash
   pip install flask
   ```
5. Run the Flask app:
   ```bash
   python app.py
   ```
6. Open your browser at:  
   - Home → [http://127.0.0.1:5000/](http://127.0.0.1:5000/)  
   - Dynamic greeting → [http://127.0.0.1:5000/hello/YourName](http://127.0.0.1:5000/hello/YourName)

---

## Django Application (`helloproject` with app `helloapp`)

### Steps
2. Navigate to your Django project folder:
   ```bash
   cd helloproject
   ```
3. Install Django:
   ```bash
   pip install django
   ```
4. Run migrations:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```
6. Run the server:
   ```bash
   python manage.py runserver
   ```
7. Visit the following URLs:
   - Home: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
   - Greet: [http://127.0.0.1:8000/greet/YourName/](http://127.0.0.1:8000/greet/YourName/)
   - Messages: [http://127.0.0.1:8000/messages/](http://127.0.0.1:8000/messages/)
   - Admin: [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---
