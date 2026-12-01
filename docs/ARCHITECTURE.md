# Архитектура Logus

Logus устроен как одно приложение Next.js: интерфейс учителя и ученика, REST API и серверная логика работают в одном процессе. Данные хранятся в одной базе SQLite. Локально база лежит в папке `data/`, на Vercel её снимок хранится в приватном Vercel Blob.

<p align="center"><img src="assets/architecture.svg" alt="Схема архитектуры Logus" width="100%"></p>

## 1. Контекст

```mermaid
flowchart LR
  T[Учитель<br/>браузер компьютера] -->|урок, проверка, аналитика| L(Logus<br/>Next.js)
  S[Ученик<br/>телефон по личной ссылке] -->|ответы, результат, разминка| L
  R[Проверяющий<br/>/practice и демо-кабинет] --> L
  L -->|фрагменты материала| AI[[LLM-провайдер<br/>OpenAI-совместимый API<br/>Gemini 2.5 Flash]]
  L <-->|снимок базы и PDF| B[(Vercel Blob<br/>Франкфурт)]
```

## 2. Слои и где они в коде

| Слой | Что делает | Где в коде |
|---|---|---|
| Интерфейс | Кабинет учителя, кабинет ученика, публичный практикум, интерактивный масштаб, анимации | `app/Teacher*.tsx`, `app/Student.tsx`, `app/ScaleLab.tsx`, `app/practice/`, `app/student/` |
| Тексты интерфейса | Қазақша, русский, English | `app/I18n.tsx`, `app/*-messages.ts` |
| REST API | Один обработчик для всех маршрутов `/api/*`, проверка роли и владельца | `app/api/[...path]/route.ts`, описание в [API.md](../API.md) |
| Доменная логика | Уроки, вопросы, проверка цитат, проведения, работы, оценки | `lib/server-core.ts`, `lib/server-report.ts`, `lib/test-policy.ts` |
| Материалы и ИИ | Извлечение текста из PDF/DOCX/TXT, генерация вопросов, подсказка оценки | `lib/material.ts` |
| RAG | Фрагменты в SQLite FTS5, поиск по выбранным страницам, кеш и учёт запросов к ИИ | `lib/rag.ts`, `lib/rag-schema.mjs` |
| Расписание и профиль | Повторения, исключения, экспорт `.ics`, язык, тема, пароль | `lib/calendar.ts`, `lib/profile.ts` |
| Хранилище | SQLite через `node:sqlite`, облачный режим через Vercel Blob | `lib/server-schema.mjs`, `lib/server-cloud.mjs` |
| Демо-данные | Практикум, демо-класс, демо-кабинет без пароля | `scripts/example.mjs`, `scripts/demo-class.mjs`, `lib/demo-teacher.ts` |

## 3. Модель данных

Основные таблицы из `lib/server-schema.mjs`. Урок, проведение и ответы хранятся как JSON в полях `body`, `answers` и `points`. Это позволяет менять формат вопросов без миграций, а уже выданные работы сохраняют свою версию урока.

```mermaid
erDiagram
  teachers ||--o{ groups : "создаёт"
  teachers ||--o{ lessons : "владеет"
  teachers ||--o{ files : "загружает"
  groups ||--o{ students : "состав"
  groups ||--o{ runs : "проведения"
  lessons ||--o{ runs : "версия урока"
  runs ||--o{ runs : "разминка (parent)"
  runs ||--o{ assignments : "работы"
  students ||--o{ assignments : "сдаёт"
  teachers {
    text id PK
    text email UK
    text hash "scrypt"
    text salt
  }
  students {
    text id PK
    text grp FK
    text name
    text invite UK "личная ссылка"
  }
  lessons {
    text id PK
    text teacher FK
    text body "JSON: страницы, вопросы, настройки"
  }
  runs {
    text id PK
    text lesson FK
    text grp FK
    text kind "lesson | warmup"
    text parent FK
    text body "снимок урока на момент выдачи"
  }
  assignments {
    text run PK
    text student PK
    text status "not_started | in_progress | pending | graded"
    text answers "JSON"
    text points "JSON"
    text comment
  }
```

Дополнительные таблицы создаются автоматически при открытии базы: `sessions`, `material_chunks` (FTS5), `ai_cache`, `ai_usage`, `attempt_clock`, `published_results`, `run_archive`, таблицы расписания и профиля.

## 4. Ключевые сценарии

### 4.1. Генерация вопросов по выбранным страницам (RAG)

```mermaid
sequenceDiagram
  actor T as Учитель
  participant API as route.ts
  participant RAG as rag.ts (FTS5)
  participant AI as LLM-провайдер
  T->>API: POST /api/lessons/:id/generate (параметры)
  API->>RAG: retrieveContext(выбранные страницы)
  RAG-->>API: фрагменты ≤ 16 000 символов
  API->>RAG: cachedAi(ключ: учитель, контекст, модель)
  alt ответ уже в кеше
    RAG-->>API: сохранённые вопросы
  else новый запрос (лимит 6 в минуту)
    RAG->>AI: /chat/completions, JSON-ответ
    AI-->>RAG: вопросы с цитатами
  end
  API->>API: проверка: цитата есть на указанной странице
  API-->>T: черновик вопросов и список замечаний
  T->>API: PATCH /api/lessons/:id (сохранить после правки)
```

Вопрос с выдуманной цитатой не проходит проверку и не попадает в кеш. Это покрыто тестом `generation validates options, rejects invented quote` (см. [TESTING.md](TESTING.md)).

### 4.2. Ученик отвечает и сдаёт работу

```mermaid
sequenceDiagram
  actor S as Ученик (телефон)
  participant API as route.ts
  participant DB as SQLite
  S->>API: открыть /invite/:token, затем POST /api/join {token}
  API->>DB: найти ученика по приглашению, создать сессию
  API-->>S: cookie logus_session (HttpOnly, SameSite=Lax)
  S->>API: POST /api/student/:run/start
  API->>DB: attempt_clock: время начала на сервере
  loop каждый ответ
    S->>API: PATCH /api/student/:run/answers (изменения)
    API->>DB: слить ответы, статус in_progress
  end
  S->>API: POST /api/student/:run/submit
  API->>DB: проверить тестовые вопросы, открытые ждут учителя
  API-->>S: баллы (сразу или после публикации учителем)
```

Повторная сдача идемпотентна. По истечении времени сервер завершает работу по последним сохранённым ответам.

### 4.3. Запись в облачную базу без потери данных

```mermaid
sequenceDiagram
  participant API as route.ts
  participant C as server-cloud.mjs
  participant B as Vercel Blob
  API->>C: запрос, который меняет данные
  C->>B: прочитать снимок базы (etag)
  C->>C: выполнить запрос на временной копии SQLite
  C->>B: загрузить новые PDF
  C->>B: put(база, ifMatch: etag)
  alt снимок изменился за это время
    B-->>C: 409
    C->>B: удалить загруженные PDF
    C-->>API: просьба повторить действие
  else
    B-->>C: ok
  end
```

## 5. Безопасность и приватность

- Пароли учителей хранятся как `scrypt` с солью, сравнение через `timingSafeEqual`.
- Сессия хранится в cookie `HttpOnly; SameSite=Lax`, на HTTPS с флагом `Secure`. Ученик входит по личной ссылке, её можно заменить, и тогда старые сеансы перестают работать.
- Каждый маршрут проверяет роль и владельца: учитель видит только свои группы, уроки и проведения, ученик только свои работы. До публикации результатов ответ ученику не содержит ключей, баллов и объяснений.
- В ИИ передаются только фрагменты материала. Для подсказки оценки передаются вопрос, критерий и ответ без имени ученика. Ключ ИИ хранится только на сервере.
- Публичный практикум ограничивает число новых участников с одного адреса.
- База, пароли, приглашения и файлы учеников исключены из Git (`.gitignore`, `.vercelignore`).

## 6. Развёртывание

| Режим | Как запускается | Где данные |
|---|---|---|
| Vercel (прод) | автоматически после слияния в `main`, регион `fra1` | приватный Vercel Blob, Франкфурт |
| Ноутбук в школе | `npm start`, сервер слушает `0.0.0.0`, телефоны подключаются по Wi-Fi | `data/logus.sqlite` и `data/files/` |
| Render | `render.yaml`, постоянный диск 1 ГБ | `/var/data/logus` |

Файлы материалов на Vercel загружаются из браузера прямо в Blob (до 50 МБ), потому что тело запроса к функции Vercel ограничено 4,5 МБ.

## 7. Компромиссы и ограничения

- **Одна SQLite вместо серверной СУБД.** Проще запуск в школе без интернета и резервная копия одной командой. В облаке каждая запись переписывает снимок базы, поэтому режим рассчитан на пилот с небольшим числом классов. При конфликте пользователь повторяет действие.
- **Кеш и лимит ИИ живут в одном процессе.** На нескольких экземплярах нужен общий атомарный счётчик.
- **Сканы PDF без текстового слоя** не распознаются, нужен внешний OCR.
- **Нет регистрации учителя через сайт и сброса пароля.** Учителей создаёт оператор командой `npm run db:setup`, для проверки есть демо-кабинет.
- **Расписание экспортируется в Google Calendar и `.ics`**, двусторонней синхронизации нет.
- Диаграммы Mermaid в этом файле не проверялись локальным рендером. GitHub отображает их сам.
