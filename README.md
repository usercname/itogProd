# README: HouseScore Reviews (Верифицированный отзовик по работе УК)

> 🎯 **Статус:** `Готово к ревью с ментором` | 🗓 **Спринт:** Недели 1–2  
> 🛠 **Стек:** `React + Vite` (Frontend) • `Node.js 18+` (Backend, нативный `fetch`, `Fastify`) • `PostgreSQL + pgAdmin` (DB) • `DaData + HouseScore API` (Внешние данные)

---

## 🔧 Техническая архитектура (без лишних зависимостей)

| Компонент | Технология | Почему выбрано |
|-----------|------------|----------------|
| Frontend | React + Vite + React Router | Быстрая сборка, zero-config, клиентский роутинг без SSR-оверхеда Next.js |
| Backend | Node.js (ESM) + нативный `fetch` + `Fastify` | `fetch` встроен в Node 18+, `Fastify` даёт валидацию и маршрутизацию без тяжести Express |
| База данных | PostgreSQL 14+ + pgAdmin 4 | JSONB для зон покрытия, GIST-индексы для гео-поиска |
| Внешние API | DaData (`/clean`, `/suggest`) + HouseScore (`/houses`) | DaData чистит адрес → HouseScore возвращает привязку «адрес → компания» |
| Документация | OpenAPI 3.0 + `@fastify/swagger` | Автогенерация из схемы, эндпоинт `/docs` |

> 🔐 **Принцип:** Минимум зависимостей. Всё, что можно сделать нативно в Node 18+ (`fetch`, `crypto`), используется без обёрток.

---

## 📄 1. Описание проекта (Problem Statement)

**Проблема:** Отзовики об УК подвержены накруткам, ревью-бомбингу и фейкам от лиц, не проживающих в зоне ответственности компании. Компании не имеют канала для обжалования необоснованных жалоб.

**Решение:** Верифицированный отзовик, где писать отзывы могут только подтверждённые жильцы. Привязка адреса к компании происходит через **HouseScore API** + нормализацию через **DaData**. Регистрация проходит через документы (L1/L2) или социальное подтверждение (L3).

**Целевая аудитория:** Жильцы • Представители компаний • Модераторы • Внешние агрегаторы (API)

---

## 👥 2. User Stories (по ролям)

| Роль | User Story | Ценность |
|------|------------|----------|
| **Guest** | Как посетитель, я хочу искать компанию по адресу и видеть рейтинг | Быстрая оценка без регистрации |
| **User (L1/L2)** | Как собственник/арендатор, я хочу загрузить документ и оставить отзыв | Участие в оценке с высоким весом |
| **User (L3)** | Как жилец без договора, я хочу запросить подтверждение у соседей | Возможность оставить отзыв без бюрократии |
| **User (подтверждающий)** | Как верифицированный жилец, я хочу подтвердить соседа | Укрепление сообщества |
| **Company** | Как представитель компании, я хочу оспорить отзыв и вести профиль | Защита репутации |
| **Admin** | Как модератор, я хочу управлять очередью заявок | Поддержание качества контента |
| **System/API** | Как внешний сервис, я хочу получить рейтинг через GET | Интеграция проверенных данных |

---

## 🗃️ 3. Основные сущности и связи (PostgreSQL)

| Таблица | Ключевые поля | Связи |
|---------|--------------|-------|
| `users` | id, role (`user`/`admin`), status, verified_level (L1/L2/L3) | 1:N → `reviews`, `verification_requests` |
| `companies` | id, name, inn, coverage_houses (JSONB), last_synced_at | 1:N → `reviews`, `houses`, `flag_reports` |
| `houses` | id, fias_guid, address_full, geo_lat, geo_lon, company_id | N:1 → `companies`, `verification_requests` |
| `verification_requests` | id, user_id, house_id, applicant_type, target_level, status | 1:N → `social_confirmations` |
| `social_confirmations` | id, verification_request_id, confirmed_by_user_id | N:1 → `verification_requests`, `users` |
| `reviews` | id, user_id, company_id, rating, status, quarantined_until | N:1 → `users`, `companies` |
| `flag_reports` | id, review_id, reporter_id (company), reason, status | N:1 → `reviews`, `companies` |

---

## 🗄️ 4. ER-диаграмма базы данных

```mermaid
erDiagram
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ VERIFICATION_REQUESTS : submits
    USERS ||--o{ SOCIAL_CONFIRMATIONS : confirms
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
    }
    COMPANIES {
        uuid id
        string name
        string inn
        string coverage_houses
    }
    HOUSES {
        uuid id
        uuid fias_guid
        string address_full
        decimal geo_lat
        decimal geo_lon
        uuid company_id
    }
    VERIFICATION_REQUESTS {
        uuid id
        uuid user_id
        uuid house_id
        string applicant_type
        string target_level
        string status
    }
    SOCIAL_CONFIRMATIONS {
        uuid id
        uuid verification_request_id
        uuid confirmed_by_user_id
    }
    REVIEWS {
        uuid id
        uuid user_id
        uuid company_id
        int rating
        string status
        timestamp quarantined_until
    }
    FLAG_REPORTS {
        uuid id
        uuid review_id
        uuid reporter_id
        string reason
        string status
    }
```

---

## 🏗️ 5. Архитектура системы

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryTextColor': '#000000' }}}%%
graph LR
    A[🖥️ Frontend<br/>React + Vite] -->|REST/JSON| B[⚙️ Backend<br/>Node.js + Fastify]
    B -->|SQL| C[(💾 PostgreSQL)]
    B -->|Fetch| D[🌐 DaData API]
    B -->|Fetch| E[🌐 HouseScore API]
    
    classDef client fill:#e1f5ff,stroke:#0066cc,stroke-width:2px,color:#000;
    classDef server fill:#fff4e1,stroke:#cc6600,stroke-width:2px,color:#000;
    classDef db fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef ext fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000;
    
    class A client;
    class B server;
    class C db;
    class D,E ext;
```

---

## 🔄 6. Статусная модель жалобы на отзыв (Flag Report)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PUBLISHED
    PUBLISHED --> FLAGGED
    FLAGGED --> UNDER_REVIEW
    UNDER_REVIEW --> DELETED
    UNDER_REVIEW --> RESTORED
    UNDER_REVIEW --> ARCHIVED
    DELETED --> [*]
    RESTORED --> PUBLISHED
    ARCHIVED --> [*]
    
    classDef published fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000;
    classDef flagged fill:#fff3cd,stroke:#856404,stroke-width:2px,color:#000;
    classDef review fill:#d1ecf1,stroke:#0c5460,stroke-width:2px,color:#000;
    classDef deleted fill:#f8d7da,stroke:#721c24,stroke-width:2px,color:#000;
    classDef restored fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000;
    classDef archived fill:#e2e3e5,stroke:#383d41,stroke-width:2px,color:#000;
    
    class PUBLISHED published, FLAGGED flagged, UNDER_REVIEW review
    class DELETED deleted, RESTORED restored, ARCHIVED archived
```

---

## 🗺️ 7. План действий (Roadmap)

```mermaid
gantt
    title HouseScore Reviews Roadmap
    dateFormat  YYYY-MM-DD
    
    section Проектирование
    Точка 1: Идея и план       :done,    t1, 2026-08-05, 14d
    Точка 2: Архитектура       :active,  t2, after t1, 7d
    
    section Фронтенд
    Роутинг и Layout          :         t3, after t2, 7d
    Формы верификации         :         t4, after t3, 7d
    Отзывы и профили          :         t5, after t4, 7d
    
    section Бэкенд
    Auth и CRUD               :         t6, after t2, 7d
    Верификация логика        :         t7, after t6, 7d
    Рейтинг и API             :         t8, after t7, 7d
    
    section Интеграции
    DaData + HouseScore       :         t9, after t8, 7d
    Public API + Swagger      :         t10, after t9, 7d
    
    section Финал
    Тесты и документация      :         t11, after t10, 7d
    Подготовка к защите       :         t12, after t11, 7d
```

---

## 🔗 8. Поток привязки адреса к компании

1. Пользователь вводит адрес → DaData `/suggest` для автодополнения
2. При выборе → DaData `/clean` → получаем `fias_guid` и координаты
3. Проверяем БД: если дом есть → возвращаем из кэша
4. Если нет → вызываем HouseScore `/houses/{fias_guid}` → получаем компанию
5. Сохраняем в `houses` + связываем с `companies`

> ✅ Все внешние вызовы через нативный `fetch` (Node.js 18+), без `axios`.

---

## 📐 9. Формула расчёта рейтинга

```
Rating = Σ(rating × weight × time_decay) / Σ(weight × time_decay)

weight: L1=1.0 | L2=0.8 | L3=0.4
time_decay = 1 / (1 + days_since_review / 180)
```

**Правила L3:**
- Влияние на рейтинг начинается через **7-дневный карантин**
- При оспаривании вес → `0`, отзыв архивируется
- Результат кэшируется в БД

---

## 🔐 10. Роли и защита от фрода

### Уровни пользователей
| Уровень | Кто | Вес | Подтверждение |
|---------|-----|-----|---------------|
| **L1** | Собственники | 1.0 | Выписка ЕГРН |
| **L2** | Официальные арендаторы | 0.8 | Договор / форма №3 |
| **L3** | «Серые» арендаторы | 0.4 | Подтверждение от 1 собственника ИЛИ 2 соседей |

### Антифрод-правила
| Мера | Реализация |
|------|-----------|
| Лимит подтверждений | ≤ 5 от одного user в месяц |
| Требование к стажу | Подтвердить может только аккаунт ≥ 30 дней |
| Частота заявок | >3 заявки L3 на адрес за 14 дней → флаг |
| Карантин | L3 не влияет на рейтинг первые 7 дней |

---

## 🔌 11. Публичное API (в разработке)

Планируется разработка REST API для интеграции с внешними системами.

### Запланированные эндпоинты

#### Получить сводку по компании
```
GET /api/v1/companies/:id/summary
```
**Статус:** 🟡 Спроектировано, реализация на неделе 8-9

#### Получить список отзывов
```
GET /api/v1/companies/:id/reviews?page=1&limit=20&level=L1
```
**Статус:** 🟡 Спроектировано

### Планируемые ограничения
| Параметр | Значение |
|----------|----------|
| Rate Limit | 100 запросов/мин с одного IP |
| Аутентификация | Public (без ключа для чтения) |
| CORS | Разрешён с любых доменов (GET) |

### Roadmap API
| Неделя | Задача |
|--------|--------|
| 1–2 | Проектирование контрактов ✅ |
| 6–7 | Реализация базовых CRUD |
| 8 | Public API + кэширование |
| 9 | Swagger документация + rate limiting |
| 10 | Тестирование и оптимизация |

---

## 🛠️ 12. Артефакты и инструменты

| Артефакт | Инструмент | Статус |
|----------|-----------|--------|
| Problem Statement + User Stories | Notion / README | ✅ |
| ER-диаграмма | Mermaid / pgAdmin | ✅ |
| Wireframes | Figma | ⬜ |
| Доска задач | Linear / Trello | ⬜ |
| OpenAPI спецификация | `@fastify/swagger` | ⬜ |
| Чек-лист модерации | Markdown | ✅ |

---