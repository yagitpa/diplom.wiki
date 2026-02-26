# API Reference

Полная спецификация API доступна в формате OpenAPI (файл `openapi.yaml` в корне репозитория). Ниже приведён краткий обзор основных эндпоинтов.

## Аутентификация

| Метод | URL         | Описание               | Доступ        |
|-------|-------------|------------------------|---------------|
| POST  | `/register` | Регистрация нового пользователя | Открыто |
| POST  | `/login`    | Вход в систему (Basic Auth) | Открыто |

## Пользователи

| Метод | URL                | Описание                     | Доступ        |
|-------|--------------------|------------------------------|---------------|
| GET   | `/users/me`        | Получить информацию о себе   | USER, ADMIN   |
| PATCH | `/users/me`        | Обновить имя, фамилию, телефон | USER, ADMIN |
| PATCH | `/users/me/image`  | Загрузить/обновить аватар    | USER, ADMIN   |
| POST  | `/users/set_password` | Сменить пароль             | USER, ADMIN   |

## Объявления

| Метод | URL                     | Описание                     | Доступ        |
|-------|-------------------------|------------------------------|---------------|
| GET   | `/ads`                  | Получить все объявления      | Открыто       |
| POST  | `/ads`                  | Создать объявление           | USER, ADMIN   |
| GET   | `/ads/{id}`             | Получить объявление по ID    | Открыто       |
| DELETE| `/ads/{id}`             | Удалить объявление           | USER (своё), ADMIN |
| PATCH | `/ads/{id}`             | Обновить объявление          | USER (своё), ADMIN |
| GET   | `/ads/me`               | Получить свои объявления     | USER, ADMIN   |
| PATCH | `/ads/{id}/image`       | Обновить картинку объявления | USER (своё), ADMIN |

## Комментарии

| Метод | URL                             | Описание                     | Доступ        |
|-------|---------------------------------|------------------------------|---------------|
| GET   | `/ads/{adId}/comments`          | Получить комментарии к объявлению | Открыто |
| POST  | `/ads/{adId}/comments`          | Добавить комментарий          | USER, ADMIN   |
| DELETE| `/ads/{adId}/comments/{commentId}` | Удалить комментарий        | USER (свой), ADMIN |
| PATCH | `/ads/{adId}/comments/{commentId}` | Обновить комментарий       | USER (свой), ADMIN |

## Изображения (служебные)

| Метод | URL                         | Описание                     | Доступ        |
|-------|-----------------------------|------------------------------|---------------|
| GET   | `/avatars/{filename}`       | Получить аватар пользователя | Открыто       |
| GET   | `/ads-images/{filename}`    | Получить картинку объявления | Открыто       |

### Примеры запросов

#### Регистрация
```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "user@example.com",
    "password": "password",
    "firstName": "Иван",
    "lastName": "Иванов",
    "phone": "+7 (999) 123-45-67",
    "role": "USER"
  }'
```

#### Создание объявления (с картинкой)
```bash
curl -X POST http://localhost:8080/ads \
  -u user@example.com:password \
  -F "properties={\"title\":\"Ноутбук\",\"price\":50000,\"description\":\"Почти новый\"};type=application/json" \
  -F "image=@/path/to/image.jpg"
```

#### Обновление аватара
```bash
curl -X PATCH http://localhost:8080/users/me/image \
  -u user@example.com:password \
  -F "image=@/path/to/avatar.jpg"
```

### Коды ответов
- `200 OK` — успешное выполнение (`GET`, `PATCH`, `POST`, кроме создания)
- `201 Created` — успешное создание (`POST /ads`, `/register`)
- `204 No Content` — успешное удаление (`DELETE`)
- `400 Bad Request` — ошибка валидации или конфликт (например, пользователь уже существует)
- `401 Unauthorized` — отсутствует или неверная аутентификация
- `403 Forbidden` — недостаточно прав (попытка изменить чужой ресурс)
- `404 Not Found` — ресурс не найден