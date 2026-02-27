## Основные сущности

### `UsersDao` (пользователи)
| Поле        | Тип        | Описание                        |
|-------------|------------|---------------------------------|
| id          | Integer    | Первичный ключ                 |
| email       | String     | Логин (уникальный)              |
| password    | String     | Хеш пароля                      |
| firstName   | String     | Имя                             |
| lastName    | String     | Фамилия                         |
| phone       | String     | Телефон                         |
| role        | Role (ENUM)| Роль (`USER` или `ADMIN`)       |
| image       | String     | Путь к аватару (может быть null)|
| adsDaos     | List<AdsDao> | Объявления пользователя        |
| commentsDaos| List<CommentsDao> | Комментарии пользователя   |

### `AdsDao` (объявления)
| Поле        | Тип        | Описание                        |
|-------------|------------|---------------------------------|
| pk          | Integer    | Первичный ключ                 |
| title       | String     | Заголовок                       |
| description | String     | Описание                        |
| price       | Integer    | Цена                            |
| image       | String     | Путь к картинке объявления      |
| author      | UsersDao   | Автор (связь Many-to-One)       |
| commentsDaos| List<CommentsDao> | Комментарии к объявлению    |

### `CommentsDao` (комментарии)
| Поле        | Тип        | Описание                        |
|-------------|------------|---------------------------------|
| pk          | Integer    | Первичный ключ                 |
| text        | String     | Текст комментария               |
| createdAt   | LocalDateTime | Дата и время создания         |
| author      | UsersDao   | Автор комментария               |
| ad          | AdsDao     | Объявление, к которому относится комментарий |

## Связи

- `UsersDao` (1) ↔ (M) `AdsDao` (один пользователь может иметь много объявлений)
- `UsersDao` (1) ↔ (M) `CommentsDao` (один пользователь может оставить много комментариев)
- `AdsDao` (1) ↔ (M) `CommentsDao` (одно объявление может иметь много комментариев)

Все связи двунаправленные, но в коде чаще используется только направление от дочерней сущности к родительской (для загрузки комментариев к объявлению используется запрос к `CommentRepository`).

## Индексы

Для оптимизации запросов созданы индексы:
- `idx_ads_user_id` на `ads.user_id`
- `idx_comments_user_id` на `comments.user_id`
- `idx_comments_ad_id` на `comments.ad_id`

## Миграции

Скрипты миграций Flyway находятся в `src/main/resources/db/migration`:
- `V1__create_tables.sql` — создание таблиц.
- `V2__add_constraints.sql` — добавление внешних ключей и индексов.
- `V3__insert_test_data.sql` — тестовые данные (пользователи `user@example.com` / `password` и `admin@example.com` / `admin`).