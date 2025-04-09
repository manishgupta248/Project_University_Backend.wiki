# PostGRE Database Integration with Django
Integrating PostgreSQL with Django involves a few key steps, primarily focused on configuring your Django project to use PostgreSQL as its database backend. Here's a breakdown of the process:

## Step 1- Install PostGRE SQL
- You'll need to install the PostgreSQL database server. You can download it from the official PostgreSQL website or use your operating system's package manager.

## Step 2 - Psycopg2 
- Psycopg2 is a PostgreSQL adapter for Python. It allows Django to communicate with your PostgreSQL database. Install it in your project (if not already installed) using pip :
```bash
>> pip install psycopg2-binary
```

## Step 3 - Create a PostgreSQL Database and User:
Access the PostgreSQL command-line interface (psql) or use a graphical tool like pgAdmin and login as admin user 
```text
           admin user name - Username [postgres]:
            Password    - abc@123
```
- Create a database for your Django project
```sql
postgres=# CREATE DATABASE university_db1;
```
- Create a database user with appropriate permissions for that database.
```sql
	 postgres=# CREATE USER manish WITH PASSWORD 'abc@123';
	 postgres=# GRANT ALL PRIVILEGES ON DATABASE university_db1 TO manish;
```
- Connect with your database
```sql
       postgres=# \c university_db1
```
- Create SCHEMA
```sql
	 jcbust_db=# GRANT CREATE ON SCHEMA public TO manish;
         jcbust_db=# GRANT USAGE ON SCHEMA public TO manish;
```
- Exit form Database
```sql
>         jcbust_db=# \q
```
## Step 4- Configure Django's settings.py:
- Open your Django project's settings.py file, locate the DATABASES setting and Modify it to use the PostgreSQL backend and provide your database credentials:

```python
      DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'jcbust_db',
            'USER': 'manish',
            'PASSWORD': 'abc@123',
            'HOST': 'localhost',  # Or your PostgreSQL server's address
            'PORT': '5432',  # Default PostgreSQL port
            }
        }
```
 ## Step 5 - Ally Migrations
- Make and Apply Migrations and create superuser
```bash
    >   py manage.py makemigrations
    >   py manage.py migrate
    >   py manage.py createsuperuser
    >   py manage.py runserver
```




