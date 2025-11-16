### Вариант B — CQRS-ориентированное разбиение (Write/Read)

#### 1) Пользовательские сценарии
- Регистрация: POST `/user/register` → `user_id` (через Users-Write).
- Логин: POST `/login` → bearer `token` (Auth).
- Просмотр анкеты: GET `/user/get/{id}` (Users-Read, материализованная проекция).
- Поиск анкет: GET `/user/search?first_name&last_name` (Users-Read, внешний индекс).
- Дружба: PUT `/friend/set/{user_id}`, PUT `/friend/delete/{user_id}` (SocialGraph-Write).
- Посты: POST `/post/create`, PUT `/post/update`, PUT `/post/delete/{id}`, GET `/post/get/{id}` (Write для изменений, Read для чтения).
- Лента: GET `/post/feed?offset&limit` (Feed-Read, проекция).
- Диалоги: POST `/dialog/{user_id}/send` (Dialogs-Write), GET `/dialog/{user_id}/list` (Dialogs-Read).

#### 2) Общая схема взаимодействия сервисов
- Клиент → API Gateway/BFF → маршрутизация по write/read-сервисам.
- Write-путь (синхронно на запись + события):
  - → Auth: `/login`.
  - → Users-Write: `/user/register` → публикует `UserRegistered`.
  - → SocialGraph-Write: `/friend/*` → публикует `Friendship*`.
  - → Posts-Write: `/post/create|update|delete` → публикует `Post*`.
  - → Dialogs-Write: `/dialog/*/send` → публикует `MessageSent`.
- Read-путь (синхронно на чтение):
  - → Users-Read: `/user/get/*`, `/user/search`.
  - → Posts-Read: `/post/get/{id}`.
  - → Feed-Read: `/post/feed`.
  - → Dialogs-Read: `/dialog/*/list`.
- Асинхронно: шина событий для доставки от Write к Read-проекциям.

```mermaid
flowchart TB
    subgraph Client["Client (Web/Mobile)"]
    end

    Client -->|HTTPS| GW[API Gateway / BFF]

    %% Write side
    GW -->|/login| AUTH[Auth]
    GW -->|/user/register| UWR[Users-Write]
    GW -->|/friend/*| SGW[SocialGraph-Write]
    GW -->|/post/* write| PWR[Posts-Write]
    GW -->|/dialog/*/send| DWR[Dialogs-Write]

    %% Read side
    GW -->|/user/get + /user/search| URD[Users-Read]
    GW -->|/post/get/*| PRD[Posts-Read]
    GW -->|/post/feed| FRD[Feed-Read]
    GW -->|/dialog/*/list| DRD[Dialogs-Read]

    subgraph BUS["Event Bus"]
    end

    UWR -- UserRegistered --> BUS
    SGW -- Friendship* --> BUS
    PWR -- Post* --> BUS
    DWR -- MessageSent --> BUS

    BUS -.-> URD
    BUS -.-> PRD
    BUS -.-> FRD
    BUS -.-> DRD

    subgraph Storage
      UDBW[(Users Write DB)]
      UDBR[(Users Read DB/Index)]
      SDBW[(SocialGraph Write DB)]
      PDBW[(Posts Write DB)]
      PDBR[(Posts Read DB)]
      FRDB[(Feed KV/Materialized)]
      DDBW[(Dialogs Write DB)]
      DDBR[(Dialogs Read DB)]
      KMS[(JWKS/Keys)]
    end

    UWR --- UDBW
    URD --- UDBR
    SGW --- SDBW
    PWR --- PDBW
    PRD --- PDBR
    FRD --- FRDB
    DWR --- DDBW
    DRD --- DDBR
    AUTH --- KMS
```

#### 3) Сервисы: назначение и зона ответственности
- API Gateway/BFF: периметр, авторизация, маршрутизация между Read/Write сервисами.
- Auth Service: логин, выпуск/валидация токенов.
- Users-Write: валидация и запись профилей, генерация `UserRegistered`.
- Users-Read: хранение денормализованных проекций пользователей, быстрые `get` и `search`, подписка на `UserRegistered` (и будущие `UserUpdated`).
- SocialGraph-Write: управление дружбой, публикация `FriendshipSet/Deleted`.
- Posts-Write: создание/обновление/удаление постов, публикация `PostCreated/Updated/Deleted`.
- Posts-Read: материализованное чтение постов, быстрый `GET /post/get/{id}`, подписка на `Post*`.
- Feed-Read: материализованные ленты, подписка на `Friendship*` и `Post*`, отдача `/post/feed`.
- Dialogs-Write: запись сообщений, публикация `MessageSent`.
- Dialogs-Read: быстрый вывод истории, подписка на `MessageSent`, оптимизация под чтение.
- (Опционально) Search: внешний индекс для Users-Read и Posts-Read; Notifications/Moderation — как подписчики событий.

#### 4) Контракты взаимодействия
- Синхронные (через Gateway)
  - Auth:
    - POST `/login`
      - Вход (JSON): { id: string(UserId), password: string }
      - Выход (200): { token: string }
      - Ошибки: 400, 404, 5xx
  - Users-Write:
    - POST `/user/register`
      - Вход (JSON): { first_name: string, second_name: string, birthdate: date(YYYY-MM-DD), biography?: string, city?: string, password: string }
      - Выход (200): { user_id: string }
      - Ошибки: 400, 5xx
  - Users-Read:
    - GET `/user/get/{id}`
      - Путь: id: string(UserId)
      - Выход (200): User { id: string, first_name: string, second_name: string, birthdate: date, biography?: string, city?: string }
      - Ошибки: 400, 404, 5xx
    - GET `/user/search`
      - Query: first_name: string (req), last_name: string (req)
      - Выход (200): User[]
      - Ошибки: 400, 5xx
  - SocialGraph-Write:
    - PUT `/friend/set/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
    - PUT `/friend/delete/{user_id}` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
  - Posts-Write:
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
  - Posts-Read:
    - GET `/post/get/{id}`
      - Путь: id: string(PostId)
      - Выход (200): Post { id: string, text: string, author_user_id: string(UserId) }
      - Ошибки: 400, 401, 5xx
  - Feed-Read:
    - GET `/post/feed` (auth)
      - Query: offset?: number(min 0, default 0), limit?: number(min 1, default 10)
      - Выход (200): Post[]
      - Ошибки: 400, 401, 5xx
  - Dialogs-Write:
    - POST `/dialog/{user_id}/send` (auth)
      - Путь: user_id: string(UserId)
      - Вход (JSON): { text: string(DialogMessageText) }
      - Выход (200): пусто
      - Ошибки: 400, 401, 5xx
  - Dialogs-Read:
    - GET `/dialog/{user_id}/list` (auth)
      - Путь: user_id: string(UserId)
      - Выход (200): DialogMessage[] { from: string(UserId), to: string(UserId), text: string }
      - Ошибки: 400, 401, 5xx
- Асинхронные события (Write → Read/другие; JSON/CloudEvents)
  - Users-Write → Topic `users.events`:
    - UserRegistered
      - data: { user_id: string, first_name: string, second_name: string, birthdate: date, city?: string, created_at: string(ISO-8601) }
  - SocialGraph-Write → Topic `socialgraph.events`:
    - FriendshipSet
      - data: { user_id: string, friend_user_id: string, created_at: string(ISO-8601) }
    - FriendshipDeleted
      - data: { user_id: string, friend_user_id: string, deleted_at: string(ISO-8601) }
  - Posts-Write → Topic `posts.events`:
    - PostCreated
      - data: { post_id: string, author_user_id: string, text: string, created_at: string(ISO-8601) }
    - PostUpdated
      - data: { post_id: string, author_user_id: string, text: string, updated_at: string(ISO-8601) }
    - PostDeleted
      - data: { post_id: string, author_user_id: string, deleted_at: string(ISO-8601) }
  - Dialogs-Write → Topic `dialogs.events`:
    - MessageSent
      - data: { message_id?: string, from_user_id: string, to_user_id: string, text: string, created_at: string(ISO-8601) }
  - Подписчики:
    - Users-Read: `UserRegistered`
    - Posts-Read: `Post*`
    - Feed-Read: `Friendship*`, `Post*`
    - Dialogs-Read: `MessageSent`


