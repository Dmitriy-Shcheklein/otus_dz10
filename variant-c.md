### Вариант C — Разбиение по “горячим точкам”

#### 1) Пользовательские сценарии
- Регистрация: POST `/user/register` → `user_id` (Core).
- Логин: POST `/login` → bearer `token` (Core/Auth).
- Профиль/поиск: GET `/user/get/{id}`, GET `/user/search?first_name&last_name` (Core).
- Дружба/посты/лента: PUT `/friend/set|delete/{user_id}`, POST `/post/create`, PUT `/post/update`, PUT `/post/delete/{id}`, GET `/post/get/{id}`, GET `/post/feed` (Social).
- Диалоги: POST `/dialog/{user_id}/send`, GET `/dialog/{user_id}/list` (Messaging).

#### 2) Общая схема взаимодействия сервисов
- Клиент → API Gateway/BFF → маршрутизация:
  - → Core-service (Auth+Users).
  - → Social-service (Friends+Posts+Feed).
  - → Messaging-service (Dialogs).
- Асинхронно (общая шина событий):
  - Core публикует `UserRegistered`.
  - Social публикует `FriendshipSet/Deleted`, `PostCreated/Updated/Deleted`.
  - Messaging публикует `MessageSent`.
  - Social (лента) потребляет `Friendship*`, `Post*` внутри себя для материализации.

```mermaid
flowchart TB
    subgraph Client["Client (Web/Mobile)"]
    end

    Client -->|HTTPS| GW[API Gateway / BFF]

    GW -->|/login + /user/*| CORE[Core-service Auth+Users]
    GW -->|/friend/* + /post/*| SOCIAL[Social-service Friends+Posts+Feed]
    GW -->|/dialog/*| MSG[Messaging-service Dialogs]

    subgraph BUS["Event Bus"]
    end

    CORE -- UserRegistered --> BUS
    SOCIAL -- Friendship*/Post* --> BUS
    MSG -- MessageSent --> BUS

    %% Feed материализуется внутри Social
    BUS -. optional consumers .-> SOCIAL

    subgraph Storage
      CDB[(Core DB: Users/Auth)]
      SDB[(Social DB: Graph/Posts/Feed KV)]
      MDB[(Messaging DB)]
      KMS[(JWKS/Keys)]
    end

    CORE --- CDB
    SOCIAL --- SDB
    MSG --- MDB
    CORE --- KMS
```

#### 3) Сервисы: назначение и зона ответственности
- API Gateway/BFF: периметр/маршрутизация, проверка токена, метрики.
- Core-service:
  - Auth: логин, выпуск/валидация токенов.
  - Users: регистрация, профили, поиск; событие `UserRegistered`.
- Social-service:
  - SocialGraph: дружба (set/delete), хранение связей; события `Friendship*`.
  - Posts: CRUD постов; события `Post*`.
  - Feed: материализация и отдача `/post/feed`, потребление `Friendship*`, `Post*` (внутри сервиса).
- Messaging-service:
  - Dialogs: отправка и чтение 1:1 сообщений; событие `MessageSent`. В перспективе WebSocket/Push.

#### 4) Контракты взаимодействия
- Синхронные (через Gateway)
  - Core:
    - POST `/login`
      - Вход (JSON): { id: string(UserId), password: string }
      - Выход (200): { token: string }
      - Ошибки: 400, 404, 5xx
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
      - Выход (200): User[]
      - Ошибки: 400, 5xx
  - Social:
    - PUT `/friend/set/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - PUT `/friend/delete/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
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
    - GET `/post/feed` (auth)
      - Query: offset?: number(min 0, default 0), limit?: number(min 1, default 10)
      - Выход (200): Post[]
      - Ошибки: 400, 401, 5xx
  - Messaging:
    - POST `/dialog/{user_id}/send` (auth)
      - Путь: user_id: string(UserId)
      - Вход (JSON): { text: string(DialogMessageText) }
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - GET `/dialog/{user_id}/list` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): DialogMessage[] { from: string(UserId), to: string(UserId), text: string }
      - Ошибки: 400, 401, 5xx
- Асинхронные события (JSON/CloudEvents)
  - Core → Topic `users.events`:
    - UserRegistered
      - data: { user_id: string, first_name: string, second_name: string, birthdate: date, city?: string, created_at: string(ISO-8601) }
  - Social → Topic `socialgraph.events`:
    - FriendshipSet
      - data: { user_id: string, friend_user_id: string, created_at: string(ISO-8601) }
    - FriendshipDeleted
      - data: { user_id: string, friend_user_id: string, deleted_at: string(ISO-8601) }
  - Social → Topic `posts.events`:
    - PostCreated
      - data: { post_id: string, author_user_id: string, text: string, created_at: string(ISO-8601) }
    - PostUpdated
      - data: { post_id: string, author_user_id: string, text: string, updated_at: string(ISO-8601) }
    - PostDeleted
      - data: { post_id: string, author_user_id: string, deleted_at: string(ISO-8601) }
  - Messaging → Topic `dialogs.events`:
    - MessageSent
      - data: { message_id?: string, from_user_id: string, to_user_id: string, text: string, created_at: string(ISO-8601) }
  - Потребление:
    - Social.Feed — внутренний консюмер `Friendship*`, `Post*`
    - Внешние: Search/Notifications/Moderation — по потребности


