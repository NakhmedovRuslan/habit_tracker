# Habit Tracker

Бэкенд-часть SPA-приложения для отслеживания полезных привычек.

## Возможности

- Регистрация и авторизация пользователей.
- Создание, просмотр, редактирование и удаление привычек.
- Просмотр **публичных** привычек других пользователей.
- Напоминания о привычках через Телеграм.
- Автоматическая отправка уведомлений с помощью Celery и Redis.

## Технологии

- Python
- Django
- Django REST Framework
- PostgreSQL
- Celery
- Redis
- Telegram Bot API

## Установка и запуск

1. Клонировать репозиторий:

```bash
git clone https://github.com/NakhmedovRuslan/habit_tracker.git
cd habit_tracker
```

2. Клонировать репозиторий:

```bash
poetry install
```

3. Создать файл .env и заполнить необходимые переменные окружения по примеру .env.template.

4. Выполнить миграции:
```bash
python manage.py migrate
```

5. Запустить сервер:
```bash
python manage.py runserver 
```

## Celery и Redis

Для работы уведомлений необходимо запустить Redis, Celery Worker и Celery Beat.

Worker:

```bash
celery -A config worker -l INFO --pool=solo
```

Beat:

```bash
celery -A config beat -l INFO
```

## Документация API

После запуска сервера документация доступна по адресу:

`http://127.0.0.1:8000/api/docs/`


## CI/CD

Для автоматизации тестирования, сборки и деплоя используется GitHub Actions.

Workflow запускается при `push` и `pull_request`.

Он состоит из трёх этапов:

### 1. Test

- Запуск PostgreSQL и Redis.
- Установка зависимостей проекта.
- Запуск Django-тестов.
- Проверка кода с помощью Flake8.
- Проверка форматирования с помощью Black.
- Проверка сортировки импортов с помощью isort.

### 2. Build

После успешного прохождения тестов при отправке изменений в ветку `dev`:

- Собирается Docker-образ проекта.
- Docker-образ публикуется в Docker Hub.

### 3. Deploy

После успешной сборки Docker-образа:

- Выполняется подключение к удалённому серверу по SSH.
- Загружается актуальный Docker-образ.
- Обновляются контейнеры проекта.
- Перезапускается Nginx.

## Настройка CI/CD

### 1. Docker Hub

Создайте репозиторий `habit_tracker` в Docker Hub и получите Access Token.

### 2. Настройка сервера

На удалённом сервере должны быть установлены Docker и Docker Compose.

Клонируйте репозиторий:

```bash
git clone https://github.com/NakhmedovRuslan/habit_tracker.git
cd habit_tracker
```

Создайте файл `.env` на основе `.env.template` и заполните необходимые переменные окружения.


### 3. Настройка GitHub Secrets

В настройках GitHub-репозитория откройте:
`Settings > Secrets and variables > Actions`

Добавьте следующие секретные данные:
- `DOCKER_HUB_USERNAME` - Имя пользователя Docker Hub;
- `DOCKER_HUB_ACCESS_TOKEN` - Access Token Docker Hub
- `SSH_HOST` - IP-адрес сервера
- `SSH_USER` - Имя пользователя сервера
- `SSH_KEY` - Приватный SSH-ключ для подключения
- `DEPLOY_DIR` - Путь к проекту на сервере


### 4. Автоматический деплой

После настройки GitHub Secrets достаточно отправить изменения в ветку `dev`.

GitHub Actions автоматически выполнит тестирование, сборку Docker-образа и деплой на сервер.

## Деплой проекта

Документация API на удалённом сервере:

[http://153.51.182.98:8080/api/docs/](http://153.51.182.98:8080/api/docs/)