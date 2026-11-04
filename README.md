# Books Inventory Management System

A robust, full-stack CRUD web application built using **Django** and **Bootstrap**. This application features a secure user authentication layer and a centralized dashboard allowing authenticated users to manage an inventory of books seamlessly.

## 🚀 Key Features
* **User Authentication & Security:** Integrated Django's native authentication framework for secure User Registration, Login, and Logout functionality.
* **Full CRUD Operations:** Authorized users can Create, Read, Update, and Delete book records (Title, Author, Genre, Publication Date, etc.).
* **Relational Database Management:** Utilizes structured database tables with clean data validation layer mapping.
* **Responsive Dashboard UI:** Designed with a clean Bootstrap interface optimizing data tables for both desktop and mobile viewports.

## 🛠️ Architecture & Tech Stack
* **Backend Framework:** Django (Model-View-Template architecture)
* **Database:** SQLite / MySQL configuration support
* **Frontend UI:** HTML5, CSS3, Bootstrap 5

## 📦 Local Installation Guide
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project directory:
   ```bash
   cd bookinventory
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the database migrations:
   ```bash
   python manage.py migrate
   ```
5. Start the local Django development server:
   ```bash
   python manage.py runserver
   ```
6. Open your browser and navigate to `http://127.0.0`
