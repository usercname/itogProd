# README: HouseScore Reviews (Верифицированный отзовик по работе УК)

>  **Стек:** `React + Vite` (Frontend) • `Node.js 18+` (Backend, нативный `fetch`, `Fastify`/`Hono`) • `PostgreSQL + pgAdmin` (DB) • `DaData + HouseScore API` (Внешние данные)

## Техническая архитектура (без лишних зависимостей)
| Компонент | Технология | Почему выбрано |
|-----------|------------|----------------|
| Frontend | React + Vite + React Router | Быстрая сборка, zero-config, клиентский роутинг без SSR-оверхеда Next.js |
| Backend | Node.js (ESM) + нативный `fetch` + `Fastify` | `fetch` встроен в Node 18+, `Fastify` даёт валидацию, маршрутизацию и типобезопасность без тяжести Express |
| База данных | PostgreSQL 14+ + pgAdmin 4 | JSONB для зон покрытия, GIST-индексы для гео-поиска, строгая типизация через `pg` драйвер |
| Внешние API | DaData (`/clean`, `/suggest`) + HouseScore (`/houses`) | DaData чистит адрес → HouseScore возвращает готовую привязку «адрес → УК» |
| Документация | OpenAPI 3.0 + `@fastify/swagger` | Автогенерация из схемы, эндпоинт `/docs` без ручной поддержки |

---

## 1. Описание проекта (Problem Statement)
**Проблема:** Отзовики об УК подвержены накруткам, ревью-бомбингу и фейкам от лиц, не проживающих в зоне ответственности компании. УК не имеют канала для обжалования необоснованных жалоб, а жители не могут сравнивать качество услуг из-за непроверенных данных.

**Решение:** Верифицированный отзовик, где писать отзывы могут только подтверждённые жильцы. Привязка адреса к УК происходит автоматически через **HouseScore API** + нормализацию через **DaData**. Регистрация проходит через документы (L1(собственик)/L2(арендатор)) или социальное подтверждение (L3("сераяаренда")). Рейтинг считается по устойчивой формуле, внешние ресурсы получают данные через публичное REST API.

**Целевая аудитория:** Жильцы • Представители УК • Модераторы • Внешние агрегаторы (API)

---

## 2. User Stories (по ролям)
| Роль | User Story | Ценность |
|------|------------|----------|
| Guest | Как посетитель, я хочу искать УК по адресу и видеть рейтинг, отзывы и доску позора/почёта | Быстрая оценка репутации без регистрации |
| User (L1/L2) | Как собственник/арендатор с договором, я хочу загрузить документ и получить статус, чтобы оставить отзыв| Участие в оценке с высоким весом |
| User (L3) | Как жилец без договора, я хочу запросить подтверждение у собственника или 2 соседей, чтобы пройти верификацию | Возможность оставить отзыв без бюрократии |
| User (L1/L2) как подтверждающий | Как верифицированный жилец, я хочу подтвердить, что мой сосед живет в доме, чтобы его отзыв учли | Укрепление сообщества |
| company | Как представитель УК, я хочу отправить отзыв на модерацию, вести профиль и отвечать на запросы | Оперативная работа с репутацией без права блокировки |
| Admin | Как модератор, я хочу видеть очередь заявок, цепочку подтверждений и принимать решения в 2 клика | Поддержка чистоты контента с минимальной нагрузкой |
| System/API | Как внешний сервис, я хочу получить рейтинг УК и 3 релевантных отзыва через GET | Интеграция проверенных данных в сторонние продукты |

---

## 3. Основные сущности и связи (PostgreSQL)
| Таблица | Ключевые поля | Связи |
|---------|--------------|-------|
| `users` | id, role (`user`/`admin`), status, verified_level (L1/L2/L3), created_at | 1:N → `reviews`, 1:1 → `verification_requests` |
| `companies` | id, name, inn, house_score_id, coverage_houses (JSONB), last_synced_at | 1:N → `reviews`, 1:N → `houses`, 1:N → `flag_reports` |
| `houses` | id, fias_guid, address_full, geo_lat, geo_lon, company_id, last_synced_at | N:1 → `companies`, N:1 → `verification_requests` |
| `verification_requests` | id, user_id, house_id, applicant_type, target_level, status, approved_level, moderator_id | 1:N → `social_confirmations` |
| `social_confirmations` | id, verification_request_id, confirmed_by_user_id, type (landlord/neighbor), created_at | N:1 → `verification_requests`, N:1 → `users` |
| `reviews` | id, user_id, company_id, house_id, title, text, rating (1-10), status, content_hash, quarantined_until | N:1 → `users`, N:1 → `companies` |
| `flag_reports` | id, review_id, reporter_id (company), reason, status, company_response, admin_resolution | N:1 → `reviews`, N:1 → `companies` |

>  **HouseScore + DaData в БД:** При вводе адреса DaData нормализует строку → бэкенд запрашивает HouseScore → ответ кэшируется в `houses` и связывается с `companies`. Повторные запросы на тот же `fias_guid` не тратят лимиты API. Взаимодействие с УК происходит только через `flag_reports` (жалобы на отзывы) и редактирование профиля `companies`, без лишних промежуточных таблиц.
___
##  ER-диаграмма базы данных

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ VERIFICATION_REQUESTS : submits
    USERS ||--o{ SOCIAL_CONFIRMATIONS : confirms_as_neighbor
    USERS ||--o{ NEWS_POSTS : publishes_as_admin
    
    COMPANIES ||--o{ REVIEWS : receives
    COMPANIES ||--o{ HOUSES : manages
    COMPANIES ||--o{ FLAG_REPORTS : submits
    
    HOUSES ||--o{ REVIEWS : located_at
    HOUSES ||--o{ VERIFICATION_REQUESTS : address_for
    
    VERIFICATION_REQUESTS ||--o{ SOCIAL_CONFIRMATIONS : requires
    
    REVIEWS ||--o{ FLAG_REPORTS : flagged_in

    USERS {
        uuid id PK
        string email UK
        string password_hash
        string role "user/admin"
        string verified_level "L1/L2/L3/null"
        string status "active/banned/pending"
        int confirmations_this_month
        date last_confirmation_reset
        timestamp created_at
        timestamp updated_at
    }

    COMPANIES {
        uuid id PK
        string name
        string inn UK
        string ogrn
        string contact_email
        string contact_phone
        jsonb coverage_houses
        boolean is_verified
        timestamp last_synced_at
        timestamp created_at
        timestamp updated_at
    }

    HOUSES {
        uuid id PK
        uuid fias_guid UK
        string address_full
        string address_normalized
        decimal geo_lat
        decimal geo_lon
        uuid company_id FK
        timestamp created_at
        timestamp updated_at
    }

    VERIFICATION_REQUESTS {
        uuid id PK
        uuid user_id FK
        uuid house_id FK
        string applicant_type "owner/tenant_official/tenant_informal"
        string target_level "L1/L2/L3"
        string status "pending/approved/rejected"
        string approved_level "L1/L2/L3/null"
        uuid moderator_id FK
        text moderator_comment
        timestamp created_at
        timestamp updated_at
    }

    SOCIAL_CONFIRMATIONS {
        uuid id PK
        uuid verification_request_id FK
        uuid confirmed_by_user_id FK
        string confirmation_type "landlord/neighbor"
        timestamp created_at
    }

    REVIEWS {
        uuid id PK
        uuid user_id FK
        uuid company_id FK
        uuid house_id FK
        string title
        text text
        int rating "1-10"
        string status "published/quarantined/archived"
        string content_hash
        boolean is_flagged
        timestamp quarantined_until
        timestamp created_at
        timestamp updated_at
    }

    FLAG_REPORTS {
        uuid id PK
        uuid review_id FK
        uuid reporter_id FK "company"
        text reason
        string status "pending/resolved/rejected"
        text company_response
        text admin_resolution
        timestamp created_at
        timestamp updated_at
    }

    NEWS_POSTS {
        uuid id PK
        uuid admin_id FK
        string title
        text body
        boolean is_pinned
        timestamp published_at
        timestamp created_at
    }

## 4. Поток привязки адреса к УК (HouseScore + DaData)
1. Пользователь вводит адрес на фронтенде
2. Backend вызывает DaData `/suggest` для автодополнения
3. При выборе адреса Backend вызывает DaData `/clean` → получает `fias_guid` и координаты
4. Backend проверяет БД: если дом уже есть → возвращает из кэша
5. Если дома нет → вызывает HouseScore `/houses/{fias_guid}` → получает УК и характеристики
6. Результат сохраняется в БД и отдаётся фронтенду

>  Все внешние вызовы реализованы через нативный `fetch` (Node.js 18+).

---

## 5. Формула расчёта рейтинга
Применяется взвешенное среднее с затуханием по времени.
Rating = Σ(rating_i × weight_i × time_decay_i) / Σ(weight_i × time_decay_i)
Где:
weight_i: L1 = 1.0 | L2 = 0.8 | L3 = 0.4
time_decay_i = 1 / (1 + days_since_review / 180)
**Правила L3-отзывов:**
- Влияние на рейтинг начинается через **7-дневный карантин** (`quarantined_until`)
- При успешном оспаривании вес → `0`, отзыв архивируется
- Результат вычисляется на бэкенде, кэшируется в PostgreSQL, отдаётся по API
##  6. Роли и защита от фрода
В системе ровно 4 роли: `guest`, `user`, `company`, `admin`. Никаких промежуточных статусов.

### Уровни пользователей (`user`)
| Уровень | Кто проходит | Вес отзыва | Подтверждение |
|---------|-------------|-----------|---------------|
| **L1** | Собственники | 1.0 | Выписка ЕГРН / свидетельство |
| **L2** | Официальные арендаторы | 0.8 | Договор / форма №3 / квитанция |
| **L3** | «Серые» арендаторы | 0.4 | Подтверждение от 1 собственника (L1) ИЛИ 2 соседей (L1/L2) |

### Антифрод-правила
| Мера | Реализация | Зачем |
|------|-----------|-------|
| Лимит подтверждений | ≤ 5 от одного `user` в месяц | Блокировка ферм |
| Требование к стажу | Подтвердить может только аккаунт ≥ 30 дней | Отсечение ботов |
| Частота заявок | >3 заявки L3 на один адрес за 14 дней → флаг | Выявление накрутки |
| Карантин отзывов | L3 не влияет на рейтинг первые 7 дней | Время на обжалование |
| Роль `company` | Может подать `flag_report` и ответить модератору, но не блокирует отзывы | Баланс интересов |

---

## 🔌 7. Публичное API (v1)
появится