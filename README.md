# ToDo API

Простой проект на Django + Django REST Framework с JWT аутентификацией.

## Функционал

- CRUD для задач (`Task`)
- Регистрация и логин пользователей
- JWT авторизация
- Фильтрация задач по статусу
- Поиск и пагинация (опционально)
- Swagger/OpenAPI документация (опционально)

## Установка

1. Клонировать репозиторий:

```bash
git clone https://github.com/username/todo_project.git
cd todo_project

Создать и активировать виртуальное окружение

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

Установить зависимости:

pip install -r requirements.txt

Настроить базу данных в settings.py (PostgreSQL):

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'todo_db',
        'USER': 'postgres',
        'PASSWORD': 'пароль',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}


Применить миграции:

python manage.py makemigrations
python manage.py migrate

Создать суперпользователя:

python manage.py createsuperuser

Запустить сервер

python manage.py runserver

Использование

Регистрация: POST /api/register/

JWT: POST /api/token/, POST /api/token/refresh/

CRUD задач: GET/POST/PUT/PATCH/DELETE /api/tasks/

Фильтрация по статусу: /api/tasks/?status=новая

Тестирование

Создание пользователя

Логин и получение JWT

Создание/чтение/обновление/удаление задач

Проверка фильтрации по статусу

Проверка доступа только к своим задачам