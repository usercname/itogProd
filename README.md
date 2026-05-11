# README: HouseScore Reviews (Верифицированный отзовик по работе УК)

>  **Стек:** `React + Vite` (Frontend) • `Node.js 18+` (Backend `fetch`, `Fastify`) • `PostgreSQL + pgAdmin` (DB) • `DaData + HouseScore API` (Внешние данные)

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
## 🗄️ ER-диаграмма базы данных

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ VERIFICATION_REQUESTS : submits
    USERS ||--o{ SOCIAL_CONFIRMATIONS : confirms
    USERS ||--o{ NEWS_POSTS : publishes
    
    COMPANIES ||--o{ REVIEWS : receives
    COMPANIES ||--o{ HOUSES : manages
    COMPANIES ||--o{ FLAG_REPORTS : submits
    
    HOUSES ||--o{ REVIEWS : located_at
    HOUSES ||--o{ VERIFICATION_REQUESTS : address_for
    
    VERIFICATION_REQUESTS ||--o{ SOCIAL_CONFIRMATIONS : requires
    
    REVIEWS ||--o{ FLAG_REPORTS : flagged_in

    USERS {
        uuid id
        string email
        string role
        string verified_level
        string status
        timestamp created_at
        timestamp updated_at
    }

    COMPANIES {
        uuid id
        string name
        string inn
        string coverage_houses
        timestamp created_at
        timestamp updated_at
    }

    HOUSES {
        uuid id
        uuid fias_guid
        string address_full
        decimal geo_lat
        decimal geo_lon
        uuid company_id
        timestamp created_at
        timestamp updated_at
    }

    VERIFICATION_REQUESTS {
        uuid id
        uuid user_id
        uuid house_id
        string applicant_type
        string target_level
        string status
        uuid moderator_id
        timestamp created_at
        timestamp updated_at
    }

    SOCIAL_CONFIRMATIONS {
        uuid id
        uuid verification_request_id
        uuid confirmed_by_user_id
        timestamp created_at
    }

    REVIEWS {
        uuid id
        uuid user_id
        uuid company_id
        uuid house_id
        string title
        string content
        int rating
        string status
        timestamp quarantined_until
        timestamp created_at
        timestamp updated_at
    }

    FLAG_REPORTS {
        uuid id
        uuid review_id
        uuid reporter_id
        string reason
        string status
        string admin_resolution
        timestamp created_at
        timestamp updated_at
    }

    NEWS_POSTS {
        uuid id
        uuid admin_id
        string title
        string body
        boolean is_pinned
        timestamp published_at
        timestamp created_at
    }
```

---
## 🏗️ Архитектура системы

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryTextColor': '#000000', 'edgeLabelBackground':'#ffffff' }}}%%
graph LR
    A[🖥️ Frontend<br/>React + Vite + TS] -->|REST/JSON| B[⚙️ Backend<br/>Node.js + Fastify]
    B -->|SQL| C[(💾 PostgreSQL<br/>pgAdmin)]
    B -->|Fetch| D[🌐 DaData API]
    B -->|Fetch| E[🌐 HouseScore API]
    B -->|SMTP| F[📧 Email Service]
    
    classDef client fill:#e1f5ff,stroke:#0066cc,stroke-width:2px;
    classDef server fill:#fff4e1,stroke:#cc6600,stroke-width:2px;
    classDef db fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef ext fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    
    class A client;
    class B server;
    class C db;
    class D,E,F ext;
    linkStyle default stroke:#ffffff,stroke-width:2px;
```
---
## 🔄 Статусная модель жалобы на отзыв (Flag Report)

```mermaid
stateDiagram-v2
    direction LR
    
    [*] --> PUBLISHED: Создан
    PUBLISHED --> FLAGGED: Жалоба
    FLAGGED --> UNDER_REVIEW: В работу
    UNDER_REVIEW --> DELETED: Нарушение
    UNDER_REVIEW --> RESTORED: Чисто
    UNDER_REVIEW --> ARCHIVED: Спорно
    DELETED --> [*]
    RESTORED --> PUBLISHED
    ARCHIVED --> [*]
    
    classDef published fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000
    classDef flagged fill:#fff3cd,stroke:#856404,stroke-width:2px,color:#000
    classDef review fill:#d1ecf1,stroke:#0c5460,stroke-width:2px,color:#000
    classDef deleted fill:#f8d7da,stroke:#721c24,stroke-width:2px,color:#000
    classDef restored fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000
    classDef archived fill:#e2e3e5,stroke:#383d41,stroke-width:2px,color:#000
    
    class PUBLISHED published
    class FLAGGED flagged
    class UNDER_REVIEW review
    class DELETED deleted
    class RESTORED restored
    class ARCHIVED archived

```
---
## 🗺️ План действий

```mermaid
gantt
    title HouseScore Reviews Roadmap
    dateFormat  YYYY-MM-DD
    
    section Проектирование
    Точка 1 Идея и план       :done,    t1, 2026-08-05, 14d
    Точка 2 Архитектура       :active,  t2, after t1, 7d
    
    section Фронтенд
    Роутинг и Layout          :         t3, after t2, 7d
    Формы верификации         :         t4, after t3, 7d
    Отзывы и профили          :         t5, after t4, 7d
    
    section Бэкенд
    Auth и CRUD               :         t6, after t2, 7d
    Верификация логика        :         t7, after t6, 7d
    Рейтинг и API             :         t8, after t7, 7d
    
    section Интеграции
    DaData HouseScore         :         t9, after t8, 7d
    Public API Swagger        :         t10, after t9, 7d
    
    section Финал
    Тесты и документация      :         t11, after t10, 7d
    Подготовка к защите       :         t12, after t11, 7d
```
---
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
В системе ровно 4 роли: `guest`, `user`, `company`, `admin`.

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

## 🔌 Публичное API (в разработке)

Планируется разработка REST API для интеграции с внешними системами (агрегаторы, мобильные приложения, аналитические платформы).

### 📋 Запланированные эндпоинты

#### Получить сводку по компании

```http
GET /api/v1/companies/:id/summary
#   f i n a l _ p r o j e c t _ e s o f t  
 