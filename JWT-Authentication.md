# JWT Authentication with httpOnly Cookie.

## Step 1: Create app
- Start an app 'authentication' to implement JWT Authentication System

```bash
       >> python manage.py startapp authentication
```
- Register app in settings/ base.py

```python
INSTALLED_APPS = [
     ...,
   'authentication.apps.AuthenticationConfig',
]
```
## Step 2: Custom User Model

- Create Custom user model in [authentication/models.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/models.py):

- Register Custom user model by adding following in university/settings/base.py

```python
          AUTH_USER_MODEL = 'authentication.CustomUser'
```
- create folder media/profile_pics and place a file default.jpg for user Profile

- Apply Migrations by following commands 

```bash
       >> py manage.py makemigrations
       >> py manage.py migrate
```
- Create Superuser

```bash
       >> py manage.py createsuperuser
```

# Step 2: Create serializers, viewsets and urls

- Create new files authentication/serializers.py, authentication/urls.py and authentication/authentication.py

```bash 
       >> echo > authentication/serializers.py
       >> echo > authentication/urls.py
       >> echo > authentication/authentication.py
```
- Update [authentication/serializers.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/serializers.py)

- Update [authentication/views.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/views.py)

- Update [authentication/authentication.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/authentication.py)

- Update [authentication/urls.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/urls.py)

- Add authentication Urls in university/urls.py by adding :
```python
         path("auth/", include(("authentication.urls", "authentication"), namespace="auth")),
```

## Step 3
- Register custom user model in [authentication/admin.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/admin.py)

## Step 4

- Verify APIs endpoints through Postman

## API Documentation

Access the Swagger UI at `/swagger/` to explore the API interactively.
Key endpoints:
- **GET /academics/departments/**: List departments (filterable by faculty, name, is_deleted).
- **POST /academics/departments/**: Create a department (requires JWT).
- **GET /academics/faculty-choices/**: Get faculty options for dropdowns.