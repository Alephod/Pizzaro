# Pizzaro — онлайн-сервис для заказа пиццы

Веб-приложение для заказа пиццы с доставкой. Каталог с настраиваемыми позициями, корзина, оформление заказа, личный кабинет и админ-панель для управления меню и заказами.

---

## О проекте

Pizzaro — fullstack-приложение на Next.js с PostgreSQL. Разделено на клиентскую часть и админ-панель.

**Клиентская часть**

- **Меню** — секции с карточками блюд, варианты размера, добавки и модальное окно конфигурации
- **Корзина** — добавление позиций, изменение количества, расчёт итоговой суммы
- **Оформление заказа** — адрес доставки, выбор времени, способ оплаты
- **Профиль** — данные пользователя, сохранённые адреса, история заказов
- **Авторизация** — вход по email через одноразовый OTP-код

**Админ-панель**

- **Меню** — CRUD секций и продуктов, загрузка изображений, гибкая JSON-схема вариантов и добавок
- **Заказы** — список заказов с пагинацией, смена статуса (Принято → Готовится → Доставляется → Доставлено)

**Стек**

![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-1.93-CC6699?logo=sass&logoColor=white)

![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![NextAuth.js](https://img.shields.io/badge/NextAuth.js-4-000000)

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-stable-009639?logo=nginx&logoColor=white)

---

## Скриншоты

| Меню |
|------|
| ![Меню](docs/screenshots/menu.png) |
| ![Меню](docs/screenshots/menu-popup.png) |

| Корзина и оформление |
|----------------------|
| ![Корзина](docs/screenshots/cart.png) |
| ![Оформление заказа](docs/screenshots/checkout.png) |

| Профиль |
|---------|
| ![Профиль](docs/screenshots/profile.png) |

| Админ-панель |
|--------------|
| ![Управление меню](docs/screenshots/admin-menu.png) |
| ![Заказы](docs/screenshots/admin-orders.png) |

---

## Запуск

### Docker (production)

```bash
git clone https://github.com/Alephod/Pizzaro.git
cd Pizzaro
```

Скопируйте `.env.example` в `.env` и заполните переменные:

```env
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
POSTGRES_DB=pizzaro
POSTGRES_HOST=db
POSTGRES_PORT=5432

DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}?schema=public

NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXTAUTH_SECRET=your_nextauth_secret

EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email_user
EMAIL_PASS=your_email_password

NODE_ENV=production
```

```bash
docker compose up --build -d
```

| Сервис | URL |
|--------|-----|
| Приложение (через Nginx) | http://localhost |
| Frontend (напрямую) | http://localhost:3000 |
| PostgreSQL | localhost:5432 |

Админ-панель: http://localhost/admin/login

### Docker (разработка)

```bash
cp .env.example .env.local
# заполните переменные, для локальной разработки POSTGRES_HOST=db
docker compose -f docker-compose.dev.yml up --build
```

Приложение будет доступно на http://localhost:3000 с hot-reload.

### Локальная разработка

**1. База данных**

Запустите PostgreSQL локально или через Docker:

```bash
docker compose -f docker-compose.dev.yml up db -d
```

**2. Frontend**

```bash
cd frontend
npm install
```

Файл `.env.local` в `frontend/.env.local`:

```env
POSTGRES_USER=admin
POSTGRES_PASSWORD=nimda
POSTGRES_DB=pizzaro
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

DATABASE_URL=postgresql://admin:nimda@localhost:5432/pizzaro?schema=public

NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXTAUTH_SECRET=your_nextauth_secret

EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email_user
EMAIL_PASS=your_email_password

NODE_ENV=development
```

**3. Миграции и seed**

```bash
npx prisma migrate deploy
npx prisma db seed
```

Seed создаёт администратора: логин `admin`, пароль `supersecret`.

**4. Запуск**

```bash
npm run dev
```

| Раздел | URL |
|--------|-----|
| Клиентская часть | http://localhost:3000 |
| Админ-панель | http://localhost:3000/admin |

---

## Структура

```
Pizzaro/
├── frontend/              # Next.js приложение (клиент + API routes + админка)
│   ├── prisma/            # схема БД, миграции, seed
│   └── src/
│       ├── app/
│       │   ├── (public)/  # меню, корзина, профиль, заказы
│       │   ├── (admin)/   # админ-панель
│       │   └── api/       # REST API (меню, заказы, auth, upload)
│       ├── components/    # UI-компоненты
│       ├── lib/           # Prisma, auth, nodemailer
│       └── providers/     # Cart, Modal, Session
├── nginx/                 # конфигурация reverse proxy
├── docs/screenshots/      # скриншоты для README
├── docker-compose.yml     # production (frontend + db + nginx)
├── docker-compose.dev.yml # development (frontend + db)
└── .github/workflows/     # lint и deploy
```

---

## API

| Метод | Endpoint | Описание |
|-------|----------|----------|
| GET/POST | `/api/menu-section` | Секции меню |
| GET/PATCH/DELETE | `/api/menu-section/[id]` | Секция по ID |
| GET/POST | `/api/menu-product` | Продукты |
| GET/PATCH/DELETE | `/api/menu-product/[id]` | Продукт по ID |
| GET/POST | `/api/orders` | Заказы |
| GET/PATCH | `/api/orders/[id]` | Заказ по ID |
| POST | `/api/send-otp` | Отправка OTP-кода |
| POST | `/api/upload` | Загрузка изображений |
| GET/PATCH | `/api/user/[id]` | Профиль пользователя |

---

## CI/CD

- **Lint** — ESLint при push и pull request в ветку develop (`.github/workflows/lint.yml`)
- **Deploy** — автоматический деплой на сервер при push в `main` через SSH и Docker Compose
