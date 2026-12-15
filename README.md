# Online_Course-API

An advanced Django REST Framework online-course / e-learning API, built as part of a Python/Django learning course.

## About this project
`Online_Course-API` is a more advanced backend API for managing courses, course themes, comments, likes, and email notifications. It was created as a course exercise ("Online_Course API") and represents one of the more complete backend projects in this account.

Features actually implemented in the code:
- Course and course-theme management
- Comments on courses and course themes
- Like/dislike on courses
- Filter courses by theme
- Send-mail functionality
- JWT authentication (token obtain, refresh, verify)
- Swagger / Redoc API documentation
- Django Jazzmin admin theme
- Media files (course/theme images and videos)

Preserved as part of my learning journey. This project is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- djangorestframework-simplejwt (JWT)
- drf-yasg (Swagger / Redoc)
- django-jazzmin (admin theme)
- django-cleanup
- SQLite (development database)

## Models
- `Course` — course
- `CourseTheme` — course theme/category
- `Comment` — comment
- `CourseComment` — course comment
- `Like` — like/dislike

## API endpoints
API routes are mounted under `api/v1/`:
- `GET/POST /api/v1/...` — courses, themes, comments, likes
- `POST /send-mail/` — send email
- `POST /filter-theme/` — filter by theme
- `POST /like-dislike/` — like or dislike a course
- `POST /api/token/`, `/api/token/refresh/`, `/api/token/verify/` — JWT auth
- `/api/schema/`, `/api/schema/swagger-ui/`, `/api/schema/redoc/` — API docs

## Getting started
The project code lives inside the `Online_Course/online_course/` folder and includes media files (images/videos) under `media/`.

```bash
git clone https://github.com/kamronnnn/Online_Course-API.git
cd Online_Course-API
cd Online_Course/online_course

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt   # if present, otherwise install django, djangorestframework, djangorestframework-simplejwt, drf-yasg, django-jazzmin, django-cleanup
python manage.py migrate
python manage.py runserver
```

> Note: this is a single-commit course snapshot. Some media files are committed in the repository.

---
*Advanced learning project — part of a Python/Django backend progression. Original repository name preserved.*