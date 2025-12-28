# Django Storefront - Learning Project

A Django learning project for building a storefront application.

## Project Overview

This is a work-in-progress Django project created for learning purposes. The project includes multiple Django apps:

- **playground**: Learning and experimentation app
- **store**: Main store application
- **tags**: Tagging functionality

## Requirements

- Python 3.x
- Pipenv (for dependency management)

## Setup

1. Install dependencies using Pipenv:
   ```bash
   pipenv install
   ```

2. Activate the virtual environment:
   ```bash
   pipenv shell
   ```

3. Run migrations:
   ```bash
   python manage.py migrate
   ```

4. Create a superuser (optional):
   ```bash
   python manage.py createsuperuser
   ```

5. Run the development server:
   ```bash
   python manage.py runserver
   ```

## Project Structure

```
storefront/
├── manage.py
├── Pipfile
├── db.sqlite3          # SQLite database (not tracked in git)
├── playground/         # Playground app
├── store/              # Store app
├── tags/               # Tags app
└── storefront/         # Main project settings
```

## Django Version

This project uses Django 6.0.

## Notes

- This is a learning project and may contain experimental code
- The database file (`db.sqlite3`) is excluded from version control
- Make sure to set up your own `SECRET_KEY` in production
