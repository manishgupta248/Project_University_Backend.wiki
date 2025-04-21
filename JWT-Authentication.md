# JWT Authentication with httpOnly Cookie.
The **authentication** app in the Django backend project **university**, as detailed in the provided `authentication_app.txt`, implements a secure, custom JWT-based authentication system using HTTP-only cookies. Below is a brief summary of its features and the API endpoints with their paths.

### Key Features of the Authentication App:

1. **Custom User Model** (`authentication/models.py`):
   - **Model**: `CustomUser` extends `AbstractUser` and `PermissionsMixin`, using `email` as the primary identifier (replacing `username`).
   - **Fields**: Includes `email`, `first_name`, `last_name`, `mobile_number` (Indian format, e.g., `+919876543210`), `profile_picture`, `bio`, `role` (student, teacher, admin), `is_email_verified`, `date_joined`, `last_updated`, and `is_active`.
   - **Validation**: Enforces unique email/mobile, image size limit (5MB), and sanitizes `bio` with `bleach` for allowed HTML tags (`p`, `strong`, `em`).
   - **Manager**: `CustomUserManager` handles user creation (`create_user`, `create_superuser`) with email normalization and validation.
   - **Admin Interface**: Customized admin panel with fields for user management, filtering, and searching.

2. **Serializers** (`authentication/serializers.py`):
   - **UserSerializer**: Manages user profile data, with read-only fields (`email`, `full_name`, `role`, etc.) and validation to prevent modification of read-only fields.
   - **RegisterSerializer**: Handles user registration, validates unique email, enforces password complexity (min 8 chars, number, special character), and creates users.
   - **LoginSerializer**: Validates email and password for login.
   - **ChangePasswordSerializer**: Manages password changes, verifies old password, enforces new password complexity, and ensures new password differs from old.

3. **Custom JWT Authentication** (`authentication/authentication.py`):
   - **CookieJWTAuthentication**: Extends `JWTAuthentication` to extract JWT tokens from HTTP-only cookies (`access_token`).
   - **Features**: Validates tokens, checks user activity, and raises `AuthenticationFailed` for invalid/expired tokens or inactive users.
   - **Logging**: Logs authentication attempts, successes, and failures.

4. **API Views** (`authentication/views.py`):
   - **BaseTokenView**: Base class for setting JWT tokens (`access_token`, `refresh_token`) in HTTP-only cookies with secure settings (e.g., `samesite=Strict`, `httponly=True`).
   - **RegisterView**: Registers new users, creates JWT tokens, and sets cookies. Permissions: `AllowAny`.
   - **LoginView**: Authenticates users, issues JWT tokens, and sets cookies. Permissions: `AllowAny`.
   - **LogoutView**: Clears cookies and blacklists refresh tokens. Permissions: `AllowAny`.
   - **UserProfileView**: Retrieves or updates user profiles (GET/POST). Permissions: `IsAuthenticated`.
   - **ChangePasswordView**: Changes passwords, blacklists existing tokens, and clears cookies. Permissions: `IsAuthenticated`.
   - **TokenRefreshView**: Refreshes access tokens using refresh tokens, with optional rotation. Permissions: `AllowAny`.
   - **Swagger Documentation**: Uses `drf_yasg` for API endpoint documentation.

5. **Security Features**:
   - **HTTP-only Cookies**: Stores JWT tokens securely to prevent XSS attacks.
   - **Token Management**: Supports token rotation, blacklisting (via `rest_framework_simplejwt.token_blacklist`), and short-lived access tokens (15 minutes).
   - **Validation**: Strict input validation for emails, passwords, and mobile numbers.
   - **Logging**: Detailed logging for user actions (registration, login, logout, errors).

6. **URL Configuration** (`authentication/urls.py`):
   - Namespaced as `authentication` for clean routing.
   - Integrates with the main project URLs via `path("auth/", include(("authentication.urls", "authentication"), namespace="auth"))`.

### API Endpoints and Paths:
The following endpoints are defined in `authentication/urls.py` and accessible under the `/auth/` prefix (e.g., `/auth/register/`):

| **Endpoint**            | **Path**                     | **HTTP Method** | **Purpose**                              | **Permissions**       |
|-------------------------|------------------------------|-----------------|------------------------------------------|-----------------------|
| Register                | `/auth/register/`            | POST            | Register a new user and issue JWT tokens | `AllowAny`            |
| Login                   | `/auth/login/`               | POST            | Authenticate user and issue JWT tokens   | `AllowAny`            |
| Logout                  | `/auth/logout/`              | POST            | Clear cookies and blacklist refresh token | `AllowAny`            |
| User Profile            | `/auth/me/`                  | GET, POST       | Retrieve or update user profile          | `IsAuthenticated`     |
| Change Password         | `/auth/password/change/`     | POST            | Change user password and invalidate tokens | `IsAuthenticated`     |
| Token Refresh           | `/auth/token/refresh/`       | POST            | Refresh access token using refresh token | `AllowAny`            |

### Summary:
The **authentication** app provides a secure, JWT-based authentication system with HTTP-only cookies, tailored for the **university** project. It features a custom user model with email-based authentication, robust serializers for user management, and secure API views for registration, login, logout, profile management, password changes, and token refreshing. The app ensures security through token blacklisting, input validation, and secure cookie handling, with detailed logging and Swagger documentation. All endpoints are accessible under `/auth/` and integrate seamlessly with the Django-NextJS boilerplate. 


# Authentication App Summary

## Features
- **Custom User Model**: Email-based `CustomUser` with fields like `mobile_number`, `profile_picture`, `bio`, `role` (student, teacher, admin), and verification status.
- **JWT Authentication**: Uses HTTP-only cookies for secure token storage (`access_token`, `refresh_token`), with 15-min access and 1-day refresh token lifetimes.
- **Serializers**: Handles registration, login, profile updates, and password changes with strict validation (e.g., password complexity, unique email).
- **API Views**: Secure endpoints for user management, token handling, and authentication, with Swagger documentation.
- **Security**: Token rotation, blacklisting, input sanitization, and secure cookie settings (`samesite=Strict`, `httponly=True`).
- **Logging**: Tracks user actions and errors for debugging and monitoring.
- **Admin Interface**: Customized for managing users with filtering and search.

## API Endpoints
- **POST /auth/register/**: Register a new user (AllowAny).
- **POST /auth/login/**: Authenticate and issue tokens (AllowAny).
- **POST /auth/logout/**: Clear cookies and blacklist token (AllowAny).
- **GET, POST /auth/me/**: Retrieve or update user profile (IsAuthenticated).
- **POST /auth/password/change/**: Change password and invalidate tokens (IsAuthenticated).
- **POST /auth/token/refresh/**: Refresh access token (AllowAny).

# Implementation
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