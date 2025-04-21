The **Django-NextJS Boilerplate** project, with the Django backend named **'university'**, is a robust, secure, and scalable web application setup designed for development and production environments. Below is a brief summary of its features based on the provided `university.txt` file:

### Key Features of the Django Backend ('university'):

1. **Project Structure and Configuration**:
   - **Modular Settings**: Uses `base.py`, `dev.py`, and `prod.py` for environment-specific configurations (development and production).
   - **Environment Variables**: Managed via `.env` file with secure handling of sensitive data (e.g., `SECRET_KEY`, `JWT_SIGNING_KEY`, database credentials).
   - **Database**: Configured for PostgreSQL (`university_db2`) with connection settings (host, port, user, password).
   - **Time Zone**: Set to `Asia/Kolkata`.

2. **Security**:
   - **JWT Authentication**: Uses `rest_framework_simplejwt` with HTTP-only cookies for secure token management (`access_token`, `refresh_token`).
   - **CORS**: Configured to allow specific origins (e.g., `http://localhost:3000`, `https://yourdomain.com`).
   - **Security Middleware**: Includes CSRF protection, XSS filtering, HSTS (in production), and secure cookie settings.
   - **Production Enhancements**: SSL redirection, HSTS (1-year duration), and secure cookies enabled in `prod.py`.

3. **API and Frontend Integration**:
   - **REST Framework**: Uses `rest_framework` for building RESTful APIs with pagination, throttling, and filtering (`django_filters`).
   - **OpenAPI Documentation**: Integrated `drf_yasg` for Swagger UI at `/swagger/` to document APIs.
   - **CORS Support**: Allows cross-origin requests from NextJS frontend (`http://localhost:3000`).
   - **Static/Media Files**: Configured for development (served directly) and production (using `WhiteNoise` for static files).

4. **Authentication**:
   - **Custom App**: Includes an `authentication` app for user management.
   - **JWT Configuration**: Tokens with 15-minute access token lifetime and 1-day refresh token lifetime, with rotation and blacklisting.
   - **Custom Exception Handling**: Enhanced error responses via `university.utils.custom_exception_handler`.

5. **Development Tools**:
   - **Debug Mode**: Enabled in `dev.py` with `DEBUG=True` and Django Debug Toolbar for profiling and debugging.
   - **Logging**: Comprehensive logging to console and files (`general.log`, `critical.log`) with rotation (5MB max per file).

6. **File Handling**:
   - **Static Files**: Served from `static/` and collected to `staticfiles/` in production.
   - **Media Files**: Stored in `media/` for user-uploaded content.
   - **Templates**: Configured for Django templates in `templates/` directory.

7. **Middleware and Apps**:
   - **Middleware**: Includes security, session, CORS, CSRF, and authentication middleware.
   - **Installed Apps**: Core Django apps (`admin`, `auth`, etc.), third-party apps (`rest_framework`, `corsheaders`, `drf_yasg`, `django_filters`, `rest_framework_simplejwt`), and custom `authentication` app.

8. **Startup Validation**:
   - Ensures critical directories (`logs`, `media`, `staticfiles`, `templates`) exist during application startup.

9. **URL Configuration**:
   - **Endpoints**: Includes admin panel (`/admin/`), authentication routes (`/auth/`), and Swagger UI (`/swagger/`).
   - **Debug Routes**: Debug Toolbar (`/__debug__/`) and static/media serving in development.

10. **Extensibility**:
    - Designed for scalability with custom apps (e.g., `authentication`) and modular settings.
    - Supports integration with NextJS frontend for a full-stack application.

### Summary:
The **university** Django backend is a secure, API-driven foundation for a full-stack Django-NextJS application. It features robust authentication (JWT), RESTful APIs with OpenAPI documentation, environment-specific configurations, and comprehensive security measures. It’s optimized for both development (with debugging tools) and production (with secure settings and static file handling), making it suitable for building modern web applications.elcome to the Project_University_Backend wiki!
