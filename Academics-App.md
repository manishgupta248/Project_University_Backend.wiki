# Academics App

The `academics` app manages academic-related data, such as departments, for the Django-Next.js boilerplate project.

## Models

### Department
Represents an academic department with a unique ID, name, and faculty affiliation.

- **Fields**:
  - `id`: Unique identifier (e.g., `DEPT1000`).
  - `numeric_id`: Numeric part of the ID for sorting.
  - `name`: Department name (e.g., "Computer Science").
  - `faculty`: Faculty code (e.g., "I&C").
  - Audit fields: `created_by`, `created_at`, `updated_by`, `updated_at`, `is_deleted`.

- **Manager**:
  - `DepartmentManager`: Custom manager for creating departments with auto-incremented IDs.

- **Constraints**:
  - Unique active departments per name and faculty.
  - Soft deletion support.

## Usage

Create a department:
```python
from academics.models import Department
dept = Department.objects.create_department(name="Mathematics", faculty="SC")
print(dept)  # DEPT1000 - Mathematics (SC)

# Development
- Run migrations after changes:
```bash
python manage.py makemigrations academics
python manage.py migrate
```