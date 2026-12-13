# 🚕 EcoTaxi · Backend

Серверная часть такси-платформы **EcoTaxi** (Wazir KG). Один сервис на FastAPI обслуживает четыре роли: водителей и клиентов из мобильных приложений, диспетчеров и суперадминистраторов из веб-панелей.

> Заказы, статусы и онлайн-водители обновляются в реальном времени по WebSocket.

---

## ✨ Возможности

| Роль | Что можно делать |
|---|---|
| 🧑‍✈️ **Водитель** | вход по SMS-коду, регистрация с данными авто и таксопарка, онлайн-статус, принятие и отказ от заказов, баланс и транзакции, статистика за неделю, фото-верификация, push-уведомления (FCM) |
| 🙋 **Клиент** | регистрация и вход, создание заказа, статус заказа, способ оплаты |
| 🎛️ **Диспетчер** | панель заказов, онлайн-водители, создание заказа с картой 2GIS, пополнение баланса водителей, проверка фото, аналитика |
| 🛡️ **Суперадмин** | таксопарки и комиссии, администраторы, блокировка водителей и клиентов, метрики и аналитика |

## 🧱 Стек

- **FastAPI** и **Uvicorn**: API и веб-панели на Jinja2
- **SQLAlchemy** и **SQLite**: база создаётся автоматически при старте
- **JWT** (python-jose) и **passlib** для авторизации
- **WebSocket**: заказы для водителей, клиентов и диспетчеров
- Интеграции: **Devino** (SMS-коды 2FA), **Firebase Cloud Messaging**, **2GIS**

## 🏗️ Архитектура

```mermaid
flowchart LR
    D["Приложение водителя"] -- REST и WebSocket --> API
    C["Приложение клиента"] -- REST и WebSocket --> API
    W["Панель диспетчера и суперадмина"] -- HTML и REST --> API
    API["FastAPI · main.py"] --> DB[("SQLite")]
    API --> SMS["Devino · SMS 2FA"]
    API --> FCM["Firebase · push"]
    W --> MAP["2GIS · карта"]
```

## 📁 Структура

```
.
├── main.py                    # точка входа, подключение роутеров
├── api.py                     # мобильное API: таксопарки, SMS, вход и регистрация водителей
├── api_balance.py             # баланс и транзакции водителя
├── api_driver_profile.py      # профиль, автомобиль, недельные результаты
├── api_photo_control.py       # фото-верификация водителей
├── app/
│   ├── api/                   # роутеры: auth, client, dispatcher, driver, superadmin
│   ├── core/                  # настройки (pydantic-settings) и безопасность
│   ├── database/              # сессия и инициализация БД
│   ├── models/                # модели SQLAlchemy
│   ├── schemas/               # схемы Pydantic
│   ├── services/              # бизнес-логика, FCM, аналитика
│   └── websocket/             # менеджер соединений и эндпоинты заказов
├── templates/                 # шаблоны панелей диспетчера и суперадмина
├── static/                    # CSS, JS, иконки
├── migrations/                # точечные миграции схемы (запускаются вручную)
├── init_db.py                 # создание таблиц
├── optimize_db.py             # индексы для ускорения поиска
├── migrate_passwords.py       # перевод паролей с bcrypt на pbkdf2_sha256
└── nginx_websocket_config.txt # пример конфигурации nginx для WebSocket
```

## 🚀 Быстрый старт

Нужен **Python 3.13**.

```bash
git clone https://github.com/isikjon/eco.taxi.wazir-fastapi-backend.git
cd eco.taxi.wazir-fastapi-backend

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env     # заполните значения, см. таблицу ниже
python init_db.py        # создаёт таблицы
python main.py           # сервер на http://localhost:8081
```

После запуска документация API доступна по адресу `http://localhost:8081/docs`.

Для продакшена сервер ставится за nginx, пример конфигурации с WebSocket лежит в `nginx_websocket_config.txt`.

## ⚙️ Переменные окружения

| Переменная | Назначение |
|---|---|
| `SECRET_KEY` | ключ подписи JWT |
| `ADMIN_PASSWORD` | пароль администратора |
| `INIT_SUPERADMIN_PASSWORD` | пароль первого суперадмина при инициализации |
| `MIGRATE_DEFAULT_PASSWORD` | пароль по умолчанию для `migrate_passwords.py` |
| `DEVINO_API_KEY` | ключ Devino для SMS-кодов |
| `TWOGIS_API_KEY` | ключ 2GIS для карты в панели диспетчера |
| `DATABASE_URL` | в текущей версии не используется: сессия работает с SQLite `taxi_admin.db` |

Файл `firebase-service-account.json` (ключ сервисного аккаунта Firebase) кладётся в корень проекта, путь задаётся переменной `FCM_SERVICE_ACCOUNT_PATH`. В репозиторий он не попадает.

## 🔌 Эндпоинты

| Раздел | Пути | Кто использует |
|---|---|---|
| Мобильное API | `GET /api/parks`, `POST /api/sms/send`, `POST /api/drivers/login`, `POST /api/drivers/register`, `GET /api/drivers/status` | приложение водителя |
| Водители | `GET /api/drivers/profile`, `/car`, `/taxipark`, `/weekly-results`, `/balance`, `/transactions`, `/stats`, `POST /api/drivers/balance/topup`, `DELETE /api/drivers/delete-account`, `PUT /orders/{id}/accept`, `PUT /orders/{id}/reject`, префикс `/driver/api/...` | приложение водителя |
| Клиенты | `/api/clients/register`, `/login`, `/status`, `/update`, `/update-payment-method`, `/create-order`, `GET /api/clients/orders/{id}/status` | приложение клиента |
| Фото-контроль | `/api/photo-control/submit`, `/status`, `/pending`, `/approve`, `/upload-single`, `/stats` | водители и диспетчеры |
| Диспетчер | `/auth/login`, страницы `/disp/...`, API `/disp/api/...` | веб-панель |
| Суперадмин | `/superadmin/login`, страницы `/superadmin/...`, API `/superadmin/api/...` (таксопарки, администраторы, водители, клиенты, аналитика) | веб-панель |
| WebSocket | `/ws/orders`, `/ws/orders/dispatcher`, `/ws/orders/driver/{driver_id}`, `/ws/orders/client/{client_phone}` | приложения и панели |
| Служебные | `GET /health`, `GET /` (редирект на вход суперадмина) | мониторинг |

## 🗄️ База данных

Таблицы: `superadmins`, `administrators`, `taxiparks`, `drivers`, `clients`, `orders`, `transactions`, `photo_verifications`. Создаются при старте приложения и через `init_db.py`.

## 🧩 Миграции и служебные скрипты

| Файл | Что делает |
|---|---|
| `init_db.py` | создаёт таблицы |
| `optimize_db.py` | добавляет индексы для поиска |
| `migrate_passwords.py` | переводит пароли с bcrypt на pbkdf2_sha256 |
| `migrations/*.py` | точечные изменения схемы SQLite: поля водителей, координаты, онлайн-статус, FCM-токен, фото-верификация, счётчики таксопарков, номера заказов |

Скрипты из `migrations/` запускаются вручную, по одному.

## 🔐 Данные и безопасность

- Секреты хранятся только в `.env`. В репозитории лежит шаблон `.env.example` без значений.
- `admin_data.json`, `taxi_admin.db` и папка `uploads/` содержат персональные данные водителей и клиентов. В репозиторий они не попадают (см. `.gitignore`).
- Для локальной проверки без SMS-шлюза в `api.py` есть тестовый код. Перед выходом в продакшен SMS-проверку через Devino нужно включить.
