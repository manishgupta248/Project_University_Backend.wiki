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

- Create Authentication model in authentication/models.py:

 [authentication/model.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/models.py)

## API Documentation

Access the Swagger UI at `/swagger/` to explore the API interactively.
Key endpoints:
- **GET /academics/departments/**: List departments (filterable by faculty, name, is_deleted).
- **POST /academics/departments/**: Create a department (requires JWT).
- **GET /academics/faculty-choices/**: Get faculty options for dropdowns.