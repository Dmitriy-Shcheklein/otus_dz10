### Вариант A — Доменное разбиение

#### 1) Пользовательские сценарии
- Регистрация: POST `/user/register` → получить `user_id`.
- Логин: POST `/login` → получить bearer `token`.
- Просмотр анкеты: GET `/user/get/{id}`.
- Поиск анкет: GET `/user/search?first_name&last_name`.
- Добавить в друзья: PUT `/friend/set/{user_id}` (auth).
- Удалить из друзей: PUT `/friend/delete/{user_id}` (auth).
- Создать пост: POST `/post/create` (auth) → `post_id`.
- Обновить пост: PUT `/post/update` (auth).
- Удалить пост: PUT `/post/delete/{id}` (auth).
- Получить пост: GET `/post/get/{id}`.
- Лента друзей: GET `/post/feed?offset&limit` (auth).
- Отправить сообщение: POST `/dialog/{user_id}/send` (auth).
- Диалог (история): GET `/dialog/{user_id}/list` (auth).

#### 2) Общая схема взаимодействия сервисов
- Клиент → API Gateway/BFF → маршрутизация по доменам.
- Синхронно (HTTP/gRPC через Gateway):
  - → Auth: `/login`, проверка токенов (через JWKS/introspection).
  - → Users: `/user/*`.
  - → SocialGraph: `/friend/*`.
  - → Posts: `/post/create|update|delete|get`.
  - → Feed: `/post/feed`.
  - → Dialogs: `/dialog/*`.
- Асинхронно (шина событий, напр. Kafka/NATS):
  - Users публикует `UserRegistered`.
  - SocialGraph публикует `FriendshipSet|Deleted`.
  - Posts публикует `PostCreated|Updated|Deleted`.
  - Dialogs публикует `MessageSent`.
  - Feed потребляет `Friendship*`, `Post*` и материализует ленту.

```mermaid
flowchart TB
    subgraph Client["Client (Web/Mobile)"]
    end

    Client -->|HTTPS| GW[API Gateway / BFF]
    GW -->|/login| AUTH[Auth Service]
    GW -->|/user/*| USERS[Users Service]
    GW -->|/friend/*| SG[SocialGraph Service]
    GW -->|/post/*| POSTS[Posts Service]
    GW -->|/post/feed| FEED[Feed Service]
    GW -->|/dialog/*| DIALOGS[Dialogs Service]

    subgraph BUS["Event Bus (Kafka/NATS)"]
    end

    %% Use intermediate event nodes to avoid overlaps
    USERS --> EV_USER([UserRegistered queue]) --> BUS
    SG --> EV_FRIEND([FriendshipSet/Deleted queue]) --> BUS
    POSTS --> EV_POST([PostCreated/Updated/Deleted queue]) --> BUS
    DIALOGS --> EV_MSG([MessageSent queue]) --> BUS

    BUS --> FEED

    subgraph Storage
      UDB[(Users DB)]
      SDB[(Social Graph DB)]
      PDB[(Posts DB)]
      FDB[(Feed KV/Cache)]
      DDB[(Dialogs DB)]
      KMS[(JWKS/Keys)]
    end

    USERS --- UDB
    SG --- SDB
    POSTS --- PDB
    FEED --- FDB
    DIALOGS --- DDB
    AUTH --- KMS
```

#### 3) Сервисы: назначение и зона ответственности
- API Gateway/BFF: единая точка входа, аутентификация на периметре, rate limiting, трассировка, маршрутизация. Бизнес-логика отсутствует.
- Auth Service: аутентификация пользователей, хранение хэшей паролей, выпуск/валидация JWT/opaque токенов, JWKS.
- Users Service: регистрация и профили пользователей; чтение анкет; поиск по имени/фамилии; публикация `UserRegistered`.
- SocialGraph Service: управление дружбой/подписками (set/delete), хранение связей, публикация `FriendshipSet/Deleted`.
- Posts Service: CRUD постов, чтение поста по id, публикация `PostCreated/Updated/Deleted`.
- Feed Service: быстрая выдача ленты друзей текущего пользователя; потребление событий дружбы и постов; поддержание материализованной ленты/индексов; ранжирование (в будущем).
- Dialogs Service: отправка и чтение личных сообщений 1:1; публикация `MessageSent`; опционально WebSocket/Push.
- (Опционально в будущем) Notifications, Search, Moderation — как отдельные подписчики событий.

#### 4) Контракты взаимодействия
- Синхронные (через Gateway)
  - Auth:
    - POST `/login`
      - Вход (JSON): { id: string(UserId), password: string }
      - Выход (200): { token: string } — JWT с `sub=user_id`, `exp`, `iss`, `kid`
      - Ошибки: 400 (invalid), 404 (user not found), 5xx
  - Users:
    - POST `/user/register`
      - Вход (JSON): { first_name: string, second_name: string, birthdate: date(YYYY-MM-DD), biography?: string, city?: string, password: string }
      - Выход (200): { user_id: string }
      - Ошибки: 400, 5xx
    - GET `/user/get/{id}`
      - Путь: id: string(UserId)
      - Выход (200): User { id: string, first_name: string, second_name: string, birthdate: date, biography?: string, city?: string }
      - Ошибки: 400, 404, 5xx
    - GET `/user/search`
      - Query: first_name: string (req), last_name: string (req)
      - Выход (200): User[] (см. схему User)
      - Ошибки: 400, 5xx
  - SocialGraph:
    - PUT `/friend/set/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - PUT `/friend/delete/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
  - Posts:
    - POST `/post/create` (auth)
      - Вход (JSON): { text: string(PostText) }
      - Выход (200): PostId (string)
      - Ошибки: 400, 401, 5xx
    - PUT `/post/update` (auth)
      - Вход (JSON): { id: string(PostId), text: string(PostText) }
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - PUT `/post/delete/{id}` (auth)
      - Путь: id: string(PostId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - GET `/post/get/{id}`
      - Путь: id: string(PostId)
      - Выход (200): Post { id: string, text: string, author_user_id: string(UserId) }
      - Ошибки: 400, 401, 5xx
  - Feed:
    - GET `/post/feed` (auth)
      - Query: offset?: number(min 0, default 0), limit?: number(min 1, default 10)
      - Выход (200): Post[] (см. схему Post)
      - Ошибки: 400, 401, 5xx
  - Dialogs:
    - POST `/dialog/{user_id}/send` (auth)
      - Путь: user_id: string(UserId)
      - Вход (JSON): { text: string(DialogMessageText) }
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - GET `/dialog/{user_id}/list` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): DialogMessage[] { from: string(UserId), to: string(UserId), text: string }
      - Ошибки: 400, 401, 5xx
- Асинхронные (шина событий; формат JSON/CloudEvents)
  - Topic `users.events`
    - UserRegistered
      - data: { user_id: string, first_name: string, second_name: string, birthdate: date, city?: string, created_at: string(ISO-8601) }
  - Topic `socialgraph.events`
    - FriendshipSet
      - data: { user_id: string, friend_user_id: string, created_at: string(ISO-8601) }
    - FriendshipDeleted
      - data: { user_id: string, friend_user_id: string, deleted_at: string(ISO-8601) }
  - Topic `posts.events`
    - PostCreated
      - data: { post_id: string, author_user_id: string, text: string, created_at: string(ISO-8601) }
    - PostUpdated
      - data: { post_id: string, author_user_id: string, text: string, updated_at: string(ISO-8601) }
    - PostDeleted
      - data: { post_id: string, author_user_id: string, deleted_at: string(ISO-8601) }
  - Topic `dialogs.events`
    - MessageSent
      - data: { message_id?: string, from_user_id: string, to_user_id: string, text: string, created_at: string(ISO-8601) }
  - Feed — консюмер `Friendship*`, `Post*`; поддерживает материализованные представления для `GET /post/feed`.


