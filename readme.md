# Django Blogging System

A modern blogging platform built with Django that allows users to browse articles, search posts, explore categories, and manage content through an admin dashboard.

## Features

* User Registration and Authentication
* Blog Post Management
* Category-wise Post Filtering
* Search Functionality
* Responsive Design
* Admin Dashboard
* Media File Upload Support
* Custom 404 Error Page
* SQLite Database Integration

## Project Structure

```
Blogging System/
│
├── assignments/
├── blog_main/
├── blogs/
├── dashboards/
├── media/
├── templates/
│   ├── dashboard/
│   ├── home.html
│   ├── blogs.html
│   ├── search.html
│   ├── login.html
│   ├── register.html
│   └── 404.html
│
├── manage.py
├── requirements.txt
└── db.sqlite3
```

## Technologies Used

* Python
* Django
* HTML5
* CSS3
* Bootstrap
* SQLite

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd Blogging-System
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Run Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```

## Admin Panel

Access the Django admin panel at:

```
http://127.0.0.1:8000/admin/
```

Login using your superuser credentials.

## Key Functionalities

### Authentication

* User Registration
* User Login
* User Logout

### Blog Management

* Create Blog Posts
* Edit Blog Posts
* Delete Blog Posts
* Upload Featured Images

### Search & Categories

* Search Articles
* Browse by Category
* View Related Content

## Deployment

This project can be deployed using:

* Render
* PythonAnywhere
* Railway
* AWS EC2
* DigitalOcean

Before deployment:

```bash
python manage.py collectstatic
```

Set:

```python
DEBUG = False
```

and configure:

```python
ALLOWED_HOSTS
```

appropriately.

## Future Enhancements

* Comment System
* User Profiles
* Rich Text Editor
* Blog Tags
* Social Sharing
* Email Notifications
* REST API Integration
* Dark Mode Support

## Author

Developed using Django as a full-stack web development project.

## License

This project is intended for educational and learning purposes.
