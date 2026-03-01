# Demo

HTTP-сервер на Python, возвращающий список пользователей из PostgreSQL в формате JSON. Готов к деплою в Kubernetes.

## Требования

- Python 3.12+
- PostgreSQL с таблицей `users`

## Локальный запуск

```bash
pip install -r requirements.txt
python app.py
```

Сервер слушает порт 8080. Эндпоинты:

- `GET /` или `GET /users` — список пользователей (JSON)
- `GET /health` — проверка работоспособности

## Подключение к БД

Доступы заданы в `app.py`:


## Сборка Docker-образа

```bash
docker build -t demo .
docker run -p 8080:8080 demo
```

## Деплой в Kubernetes (Helm)

```bash
helm upgrade --install demo ./helm/demo \
  --set image.repository=ghcr.io \
  --set image.name=owner/repo/demo \
  --set image.tag=latest
```

## CI/CD (GitHub Actions)

Workflow `.github/workflows/deploy.yml` при пуше в `main`/`master`:

1. Собирает Docker-образ
2. Публикует в GitHub Container Registry (ghcr.io)
3. Разворачивает приложение в кластер через Helm

**Настройка:**

1. Добавьте доступ для получения токена kubernetes для вашего проекта github.
2. Добавьте доступ для получения логина и пароля к БД для сервисного аккаунта вашего приложения в Kubernetes.

## Создание таблицы users

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com'), ('Bob', 'bob@example.com');
```
