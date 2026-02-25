# DOGODA Delivery - PWA для доставки їжі

Повнофункціональний Progressive Web App для доставки їжі з інтеграцією Google Sheets, LiqPay та Telegram.

## 🚀 Особливості

- ✅ Мобільно-орієнтований дизайн з премієм UI
- 🍕 Меню з категоріями (завантаження з Google Sheets)
- 🔐 Авторизація по номеру телефону
- 🛒 Кошик з розрахунком доставки
- 💳 Оплата через LiqPay
- 📱 Telegram-повідомлення для кухні
- 👨‍💼 Адмін-панель для управління замовленнями
- 📦 PWA з можливістю встановлення на головний екран

## 📋 Технології

- **Frontend**: Next.js 14 (App Router), TypeScript, TailwindCSS
- **Database**: Supabase (PostgreSQL)
- **UI Components**: shadcn/ui
- **Payments**: LiqPay
- **Notifications**: Telegram Bot API
- **Deployment**: Vercel-ready

## 🛠 Встановлення

### 1. Клонування репозиторію

```bash
git clone <repository-url>
cd dogoda-delivery
npm install
```

### 2. Налаштування змінних середовища

Створіть файл `.env.local` з наступними змінними:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_AUTH_SECRET=your_secret_key

# Google Sheets Menu
MENU_CSV_URL=your_google_sheets_csv_url

# LiqPay
LIQPAY_PUBLIC_KEY=your_liqpay_public_key
LIQPAY_PRIVATE_KEY=your_liqpay_private_key
LIQPAY_CALLBACK_URL=http://localhost:3000/api/liqpay/callback

# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# Admin
ADMIN_PASSWORD=your_admin_password
```

### 3. Налаштування Supabase

Проект вже містить міграції бази даних. База даних буде автоматично налаштована при першому запуску.

**Таблиці:**
- `users` - профілі користувачів
- `orders` - замовлення
- `cart_items` - елементи кошика

### 4. Налаштування Google Sheets для меню

#### Створення таблиці

1. Створіть новий Google Sheets документ
2. Додайте наступні колонки в першому рядку:
   - `ID` - Унікальний ідентифікатор (обов'язково)
   - `CATEGORY` - Категорія страви (обов'язково)
   - `NAME` - Назва страви (обов'язково)
   - `PRICE` - Ціна в грн (обов'язково)
   - `ACTIVE` - Чи активна позиція (TRUE/FALSE/1/0/так/ні)
   - `PHOTO_URL` - URL фото (опціонально)

#### Приклад даних:

| ID | CATEGORY | NAME | PRICE | ACTIVE | PHOTO_URL |
|----|----------|------|-------|--------|-----------|
| 1 | Піца | Маргарита | 150 | TRUE | https://... |
| 2 | Піца | Пепероні | 180 | TRUE | https://... |
| 3 | Бургери | Чізбургер | 120 | TRUE | https://... |
| 4 | Салати | Цезар | 90 | FALSE | https://... |

#### Публікація таблиці

1. Відкрийте: **Файл → Поділитися → Опублікувати в Інтернеті**
2. Виберіть: **Весь документ** → **Веб-сторінка**
3. Натисніть **Опублікувати**
4. Скопіюйте URL у форматі CSV:

```
https://docs.google.com/spreadsheets/d/e/YOUR_SHEET_ID/pub?output=csv&gid=0
```

5. Додайте цей URL у `.env.local` як `MENU_CSV_URL`

### 5. Налаштування LiqPay

1. Зареєструйтесь на [LiqPay](https://www.liqpay.ua/)
2. Перейдіть у розділ **API** в особистому кабінеті
3. Скопіюйте **Public Key** та **Private Key**
4. Додайте ключі до `.env.local`
5. Налаштуйте **Server URL** в особистому кабінеті LiqPay:
   ```
   https://your-domain.com/api/liqpay/callback
   ```

### 6. Налаштування Telegram Bot

#### Створення бота

1. Відкрийте Telegram і знайдіть [@BotFather](https://t.me/botfather)
2. Надішліть команду `/newbot`
3. Слідуйте інструкціям та створіть бота з ім'ям `dogoda_delivery_bot`
4. Скопіюйте **Bot Token**

#### Отримання Chat ID

1. Створіть групу в Telegram для кухні
2. Додайте свого бота до групи
3. Надішліть будь-яке повідомлення в групу
4. Відкрийте в браузері:
   ```
   https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
   ```
5. Знайдіть `chat.id` у відповіді (зазвичай від'ємне число)
6. Додайте **Chat ID** до `.env.local`

### 7. Додавання фото (опціонально)

#### Варіант 1: Використання Google Sheets

Додайте колонку `PHOTO_URL` до вашої таблиці та вставте прямі посилання на зображення.

#### Варіант 2: Локальні placeholder-зображення

1. Створіть папку `public/placeholders/`
2. Додайте зображення:
   - `pizza.jpg`
   - `burger.jpg`
   - `salad.jpg`
   - `drinks.jpg`
   - `dessert.jpg`
   - `food.jpg` (за замовчуванням)

Рекомендуємо використовувати безкоштовні фото з [Pexels](https://www.pexels.com/).

### 8. PWA іконки

Додайте до папки `public/`:
- `icon-192.png` - іконка 192×192 px
- `icon-512.png` - іконка 512×512 px

## 🚀 Запуск проекту

### Локальна розробка

```bash
npm run dev
```

Додаток буде доступний на `http://localhost:3000`

### Білд для продакшн

```bash
npm run build
npm start
```

## 📱 Використання

### Для клієнтів

1. **Головна сторінка** (`/`) - Перегляд категорій меню
2. **Категорія** (`/category/[name]`) - Перегляд страв у категорії
3. **Кошик** (`/cart`) - Управління замовленням
4. **Профіль** (`/profile`) - Вхід та редагування даних
5. **Оформлення** (`/checkout`) - Підтвердження замовлення
6. **Мої замовлення** (`/orders`) - Історія замовлень

### Для адміністраторів

1. Відкрийте `/admin`
2. Введіть пароль з `ADMIN_PASSWORD`
3. Переглядайте та керуйте замовленнями
4. Змінюйте статуси (автоматичні Telegram-повідомлення)

## 💰 Логіка доставки

- **Безкоштовна доставка**: при замовленні від 1000 грн
- **Платна доставка**: 100 грн при замовленні до 1000 грн

## 🔔 Telegram повідомлення

Бот надсилає повідомлення в груповий чат кухні при:
1. Створенні нового замовлення
2. Підтвердженні оплати
3. Зміні статусу замовлення

**Формат повідомлення:**
```
🟢 DOGODA DELIVERY
Замовлення #DG123456
Клієнт: Іван Петренко
Телефон: +380XXXXXXXXX
Адреса: вул. Хрещатик, 1
Позиції:
- Маргарита ×2 = 300 грн
Сума: 300 грн
Доставка: 100 грн
Разом: 400 грн
Статус: Оплачено
```

## 🎨 Дизайн

Додаток використовує спокійну природну палітру на основі зеленого кольору:
- Первинний колір: `#10b981` (Emerald)
- Акцент на мобільний UX
- Плавні анімації та переходи
- Skeleton loaders для покращення сприйняття швидкості

## 📦 Deployment на Vercel

1. Підключіть репозиторій до Vercel
2. Додайте всі змінні середовища в налаштуваннях проекту
3. Оновіть `LIQPAY_CALLBACK_URL` на продакшн URL
4. Оновіть `NEXT_PUBLIC_APP_URL` на продакшн URL
5. Deploy!

## 🔒 Безпека

- RLS (Row Level Security) активовано для всіх таблиць
- Користувачі бачать лише свої дані
- LiqPay callback перевіряється підписом
- Адмін-панель захищена паролем
- Service Role Key використовується лише на сервері

## 🐛 Troubleshooting

### Меню не завантажується

1. Перевірте, чи опубліковано Google Sheets
2. Переконайтесь, що `MENU_CSV_URL` правильний
3. Перевірте формат CSV (перші 5 колонок обов'язкові)

### Telegram повідомлення не надсилаються

1. Перевірте `TELEGRAM_BOT_TOKEN`
2. Переконайтесь, що бот доданий до групи
3. Перевірте правильність `TELEGRAM_CHAT_ID` (має бути від'ємне число для груп)

### LiqPay не працює

1. Перевірте ключі в `.env.local`
2. Налаштуйте Server URL в кабінеті LiqPay
3. Для тестування використовуйте sandbox режим

## 📄 Ліцензія

MIT License

## 👨‍💻 Підтримка

Для питань та підтримки звертайтесь до команди розробки.

---

**DOGODA Delivery** - Смачна їжа з доставкою! 🍕🚀
