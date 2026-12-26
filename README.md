# Tuscany Tours — Travel & Excursion Booking System

Полнофункциональная система бронирования туров, индивидуальных экскурсий и аренды транспорта на **Laravel 11/12**. Проект спроектирован с упором на целостность данных при высокой конкурентности (защита от Double Booking), фоновую обработку задач и строгую ролевую авторизацию.

---

## 🛠 Технологический стек

* **Backend:** PHP 8.2+, Laravel 11/12
* **База данных:** MySQL (Production/Local), SQLite `:memory:` (Feature-тесты)
* **API & Auth:** REST API v1, Laravel Sanctum (Bearer Tokens), FormRequest Validation, API Resources
* **Асинхронность и планировщик:** Laravel Queues (`database` driver), Mailables (`ShouldQueue`), Task Scheduler
* **Frontend (Админ-панель и кабинет гида):** Blade, Tailwind CSS
* **Тестирование:** PHPUnit (Feature Tests)

---

## 🏗 Архитектурные решения

1. **Проектирование БД и слоты расписания (`Tour` → `TourSchedule` → `Booking`):**
   * Разделение шаблона тура и конкретных временных слотов позволяет гибко управлять датами, гидами, вместимостью и праздничными тарифами (`price_override`).
   * Использование PHP `Backed Enums` (`UserRole`, `TourType`, `BookingStatus`, `InquiryStatus`) вместо магических строк и чисел.
2. **Защита от Double Booking (Овербукинга):**
   * Вся логика бронирования инкапсулирована в `BookingService` внутри `DB::transaction()` с пессимистичной блокировкой строк (`lockForUpdate()`).
   * Учёт бизнес-правил по типам туров: групповые (`public`) и аренда (`rental`) списывают места поштучно, а индивидуальные (`private`) выкупают весь слот целиком по фиксированной цене.
3. **Автоматизация через Task Scheduler:**
   * `bookings:cancel-expired` (каждую минуту) — находит неоплаченные бронирования старше 30 минут (`expires_at`), отменяет их через `BookingService` и возвращает места в продажу.
   * `bookings:complete-finished` (каждые 15 минут) — переводит завершённые экскурсии в статус `completed`, открывая клиентам возможность оставить отзыв.
4. **Авторизация и защита от накрутки:**
   * Гранулярные политики (`BookingPolicy`, `ReviewPolicy`) и ролевой middleware (`role:admin,guide`).
   * Отзыв можно оставить только один раз (`unique` на `booking_id`) и только после фактического завершения тура (`completed`).

---

## 🚀 Установка и запуск локально

```bash
# 1. Клонирование репозитория и установка зависимостей
git clone <https://github.com/lidigor-coder/Tuscany-Tours.git>
cd travel-booking
composer install

# 2. Настройка окружения
cp .env.example .env
php artisan key:generate

# Укажите параметры подключения к MySQL в .env (DB_DATABASE=travel_booking)

# 3. Миграции и наполнение тестовыми данными
php artisan migrate --seed

# 4. Запуск локального сервера
php artisan serve
```

### Запуск фоновых процессов (Queues & Scheduler)
```bash
# Обработка очереди почтовых уведомлений
php artisan queue:work

# Ручной запуск планировщика задач
php artisan schedule:run
```

---

## 🧪 Тестирование

Проект покрыт Feature-тестами (`tests/Feature/BookingSystemTest.php`), проверяющими создание брони, постановку писем в очередь, защиту от овербукинга, работу планировщика и политики доступа:

```bash
php artisan test
```

---

## 🔑 Тестовые учётные записи (после `--seed`)

Пароль для всех пользователей: **`password`**

| Роль | Email | Доступ |
| :--- | :--- | :--- |
| **Admin** | `admin@travel.test` | Полная админ-панель, управление слотами, модерация отзывов и B2B-заявок |
| **Guide** | `guide@travel.test` | Кабинет гида (просмотр только назначенных экскурсий) |
| **Customer** | `client@travel.test` | Бронирование туров через API v1 и публикация отзывов |

*(В локальном окружении `APP_ENV=local` доступен быстрый вход в веб-панель по маршрутам `/dev-login/admin` и `/dev-login/guide`).*

---

## 📡 Основные эндпоинты REST API (`/api/v1`)

* `POST /login` — получение Sanctum Bearer-токена
* `GET /tours` — каталог туров с фильтрацией по типу (`type`), дате (`date`) и количеству гостей (`guests`)
* `GET /tours/{slug}` — детальная карточка тура и доступные слоты
* `POST /inquiries` — отправка корпоративной B2B-заявки
* `GET /bookings` / `POST /bookings` — список бронирований клиента и создание новой брони *(Auth)*
* `POST /bookings/{id}/confirm` / `cancel` — оплата или отмена брони с возвратом мест *(Auth)*
* `POST /reviews` — создание отзыва на завершённый тур *(Auth)*
