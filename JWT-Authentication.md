# JWT Authentication with httpOnly Cookie.

## Implementation
- Start an app 'authentication' to implement JWT Authentication System
```bash
python manage.py startapp authentication
```
- Register app in settings/ base.py
```python
INSTALLED_APPS = [
     ...,
   'authentication.apps.AuthenticationConfig',
]
```
- Create Authentication model in authentication/models.py:
 [authentication/model.py](https://github.com/manishgupta248/Project_University_Backend/blob/main/authentication/models.py)
