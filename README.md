# Блогикум — спринт 6

Финальный проект третьей части Блогикума на Django. Реализованы регистрация, профили, публикации с изображениями, комментарии, пагинация и страницы ошибок.

## Запуск

Python 3.12. Из корня репозитория в PowerShell:

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Откройте http://127.0.0.1:8000/ . Для проверки выполните `python -m pytest` из корня репозитория.

Для развёртывания задайте переменную окружения `DJANGO_SECRET_KEY` и настройте production-параметры Django. Проект по умолчанию настроен для локальной разработки.
