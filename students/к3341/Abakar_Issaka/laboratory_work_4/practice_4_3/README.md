# Практическая работа 4.3. Настройка CORS

## Проблема

Страница Vue (`http://localhost:5173`) запрашивает данные у Django API (`http://127.0.0.1:8003`). Это разные источники (порт отличается), поэтому браузер блокирует ответ: в консоли появляется ошибка

    blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource

![Ошибка CORS в консоли](img/cors_error.png)

## Решение (серверная часть, Django REST framework)

Установлена библиотека `django-cors-headers`:

    pip install django-cors-headers

В `settings.py` (проект `warriors_project`, ветка `lab3`):

1. Приложение `corsheaders` добавлено в `INSTALLED_APPS`.
2. `corsheaders.middleware.CorsMiddleware` добавлен в `MIDDLEWARE` первым в списке.
3. Разрешены запросы только с адресов клиентской части:

        CORS_ALLOWED_ORIGINS = [
            'http://localhost:5173',
            'http://127.0.0.1:5173',
        ]

Файл: `laboratory_work_3/practice_3_2/warriors_project/warriors_project/settings.py`.

## Результат

После настройки страница `/warriors` Vue-приложения получает список воинов с API, а форма создаёт нового воина. Для запросов с JSON браузер сначала отправляет предварительный запрос `OPTIONS` (preflight), затем основной `POST`.

![Список воинов загружен, воин создан](img/cors_ok.png)
