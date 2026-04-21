Практическая 20
# Users API


Простое API для управления списком пользователей с MongoDB.

Запуск:

1. Скопируйте `.env.example` в `.env` и заполните переменные (укажите `MONGO_URI`).
2. Установите зависимости: `npm install`.
3. Создайте базу данных.
4. Запустите миграцию: `node src/migrate.js`.
5. Запустите сервер: `npm run dev` или `npm start`.

Эндпоинты:

- `POST /api/users` - создать пользователя
- `GET /api/users` - список пользователей
- `GET /api/users/:id` - получить пользователя
- `PATCH /api/users/:id` - обновить
- `DELETE /api/users/:id` - удалить


