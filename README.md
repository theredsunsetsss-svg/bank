# Банк Авангард — расширенная версия

Проект сохраняет исходные HTML-страницы, стили, изображения и документы сайта из `bank.zip`. Добавлены REST API на Express, PostgreSQL, сессии, bcrypt, роли и кабинеты.

## Структура

```text
bank/
├── database/
│   └── schema.sql
├── public/
│   ├── index.html, private.html, business.html, about.html, offices.html
│   ├── images/                 # исходные изображения и PDF
│   ├── style.css               # исходный дизайн
│   ├── css/portal.css          # стили новых кабинетов
│   ├── js/portal.js            # клиентская логика API и форм
│   ├── login.html
│   ├── register.html
│   ├── client.html
│   ├── employee.html
│   ├── admin.html
│   └── uploads/                # загруженные фото
├── server/
│   ├── index.js
│   ├── db.js
│   ├── validation.js
│   ├── middleware/auth.js
│   └── routes/
│       ├── auth.js
│       ├── profile.js
│       ├── admin.js
│       └── content.js
├── .env.example
├── .gitignore
└── package.json
```

## Требования

- Node.js 18 или новее
- PostgreSQL 13 или новее
- npm

## Запуск

1. Создайте базу данных PostgreSQL, например `bank_site`.
2. Перейдите в каталог проекта `bank`.
3. Установите зависимости:

   ```bash
   npm install
   ```
4. Скопируйте `.env.example` в `.env` и заполните `DATABASE_URL`, `SESSION_SECRET`, `ADMIN_LOGIN`, `ADMIN_PASSWORD`. Используйте длинный случайный `SESSION_SECRET`, а для первого администратора задайте уникальный сложный пароль.
5. Создайте таблицы:

   ```bash
   psql "postgres://postgres:your_password@localhost:5432/bank_site" -f database/schema.sql
   ```

   Либо выполните `database/schema.sql` через pgAdmin. При старте сервер также создаёт недостающие записи ролей.
6. Запустите:

   ```bash
   npm start
   ```

   Для разработки: `npm run dev`.
7. Откройте `http://localhost:3000`. Первый администратор создаётся автоматически из `ADMIN_LOGIN` и `ADMIN_PASSWORD`, если такого логина ещё нет. Сразу после первого входа смените временный пароль (смена пароля в текущем интерфейсе пока не реализована).

## Роли и маршруты

- `admin`: `/admin.html` — пользователи, роли, анкеты сотрудников, CRUD записей `content_items`.
- `employee`: `/employee.html` — собственная анкета и фото.
- `client`: `/client.html` — собственные контактные данные.
- Регистрация открыта только для роли `client`. Назначение роли `employee`/`admin` доступно администратору.

API:
- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- `GET/PUT /api/profile/account` — профиль текущего пользователя
- `GET/PUT /api/profile/me` — анкета сотрудника
- `POST /api/upload/photo` — загрузка изображения
- `/api/admin/stats`, `/api/admin/users`, `/api/admin/employees`
- `GET /api/content` — публичный контент; `/api/content` CRUD для администратора

## Важные замечания перед production

- Обязательно используйте HTTPS, `NODE_ENV=production` и сильный `SESSION_SECRET`.
- Настройте резервное копирование PostgreSQL, ограничения доступа к БД и мониторинг.
- Для production храните фотографии в объектном хранилище или на отдельном защищённом файловом сервере, настройте антивирусную проверку и очистку неиспользуемых файлов.
- Добавьте CSRF-защиту и политику Content Security Policy после настройки всех внешних ресурсов исходного сайта.
- Текущий CRUD контента управляет отдельной таблицей `content_items`; исходные статические HTML-разделы оставлены нетронутыми, чтобы не разрушить их существующую разметку и поведение. Для перевода конкретных блоков исходных страниц на динамическое редактирование потребуется отдельно определить соответствие полей и контентных блоков.
- В текущем интерфейсе нет механизма сброса/смены пароля, MFA и подтверждения email — перед реальным банковским использованием эти функции обязательны к отдельной реализации и аудиту безопасности.
