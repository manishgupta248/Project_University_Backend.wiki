# Initial Project Setup for Backend of Project_University

## Step 1: - Create Virtual Environment (VE) and Install Django Project

- Open the terminal in VS code and run:
```bash
>> python -m venv venv
>> venv\Scripts\activate
>> pip install django
>> django-admin startproject university .
>> mkdir static
```
- Directory Structure
```text
Project_University/
├── Django_Backend/                # Django backend folder
│   ├── university/         # Main Django project folder
│   │   ├── __init__.py
│   │   ├── asgi.py
│   │   ├── settings/       # Split settings for modularity
│   │   │   ├── __init__.py
│   │   │   ├── base.py    # Common settings
│   │   │   ├── dev.py     # Development-specific settings
│   │   │   └── prod.py    # Production-specific settings
│   │   ├── urls.py        # Main URL configuration
│   │   └── wsgi.py
│   ├── apps/               # Folder for Django apps (e.g., core, api)
│   │   └── core/          # Example app for basic functionality
│   │       ├── __init__.py
│   │       ├── admin.py
│   │       ├── apps.py
│   │       ├── migrations/
│   │       ├── models.py
│   │       ├── tests.py
│   │       └── views.py
│   ├── static/             # Static files (CSS, JS, etc.)
│   ├── media/              # User-uploaded files
│   ├── templates/          # HTML templates (if needed)
│   ├── logs/               # Log files
│   │   ├── critical.log
│   │   └── general.log
│   ├── .env                # Environmental variables file
│   ├── manage.py           # Django management script
│   └── requirements.txt    # Project dependencies
├── frontend/               # Next.js frontend (not covered here)
└── README.md               # Basic project documentation             # Basic project documentation
```
## Step 2: - Install Dependencies
```bash
>> pip install psycopg2-binary python-dotenv django-cors-headers djangorestframework drf-yasg whitenoise 
>> pip install djangorestframework_simplejwt django-debug-toolbar Pillow django-filter django-currentuser
>> pip install django-import-export, openpyxl, bleach
```
- **psycopg2-binary**     - provides a PostgreSQL database adapter for Python
- **python-dotenv**       - used to load environment variables from a .env file into your Python application.
- **django-cors-headers** - handles Cross-Origin Resource Sharing (CORS) headers in Django applications.
- **djangorestframework** - Django REST Framework (DRF), a powerful and flexible toolkit for building Web APIs.
- **drf-yasg**            - generates Swagger/OpenAPI specifications for your Django REST Framework APIs.
- **whitenoise**          - simplifies serving static files (like CSS, JavaScript, and images) in Django applications, especially in production environments.
- **django-debug-toolbar** - or the debug toolbar
- **djangorestframework_simplejwt**: 
- **Pillow** -  To handle Image files
- **django-filter**
- **django-import-export** - To add Import-Export Feature in admin.py
- **openpyxl** -  to handle excel file in admin.py
- **django-currentuser**: - For audit fields
- **bleach**: - 


## Step 3: Environment Variables Setup

- In the project root folder, create a .env file to securely store sensitive data
```bash
>> echo > .env
```
- [updated backend/.env](https://github.com/manishgupta248/Project_University_Backend/blob/main/.env)

## Step 4: Split and Configure settings.py

- Create and Replace the default settings.py with a folder university/settings with files __init__.py, base.py, dev.py and prod.py
```bash
>> mkdir university/settings
>> echo > university/settings/__init__.py
>> echo > university/settings/base.py
>> echo > university/settings/dev.py 
>> echo > university/settings/prod.py
```

- update the files
  - **__init__.py**: 
  - [**base.py**](https://github.com/manishgupta248/Project_University_Backend/blob/main/university/settings/base.py): Common settings for all environments.
  - [**dev.py**](https://github.com/manishgupta248/Project_University_Backend/blob/main/university/settings/dev.py): Development-specific settings.
  - [**prod.py**](https://github.com/manishgupta248/Project_University_Backend/blob/main/university/settings/prod.py): Production-specific settings

- Delete university/settings.py

## Step 5: update manage.py
replace line
 os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'university.settings')

with

```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'university.settings.dev')  # Use dev for 
```

## Step 6: add University/utils.py 
- To create custom exception handler to enhance DRF error responses with additional context, create utils.py in project folder
```bash
>> echo > university/utils.py
```
- [Update university/utils.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/university/utils.py)

## Step 7: update university/urls.py

- [update university/urls.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/university/urls.py)

## Step 8: verify the setup 

- To verify the initial setup :

- Make sure the database exist in PostGRE ([Follow steps to create database](https://github.com/manishgupta248/Project_University_Backend/wiki/PostGRE-Database-Integration)) and update its name in .env file

- Temporary Comment out following settings in base.py 
  - #'authentication.apps.AuthenticationConfig',
  - #'AUTH_USER_MODEL = 'authentication.CustomUser''
  - #''DEFAULT_AUTHENTICATION_CLASSES': ('authentication.authentication.CookieJWTAuthentication',),'

- Also comment out in urls.py 
  - #'path("auth/", include(("authentication.urls", "authentication"), namespace="auth")),'

- Run following commands 

```bash
>> py manage.py check
>> py manage.py runserver
```
### Note:
- Comments out additional settings and urls, if not yet implemented to resolve the errors.
- do not run migrations before setting up Authentication App 

## Next Steps

- [Setup Authentication App](https://github.com/manishgupta248/Project_University_Backend/wiki/JWT-Authentication) 

***










