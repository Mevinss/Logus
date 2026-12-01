# Тестирование Logus

Цифры ниже взяты из реального прогона 1 декабря 2026 года (коммит `c2a2b0b`, Linux, Node.js 22.23, Chromium из Playwright). Отчёты сформированы в формате JUnit XML (`node --test --test-reporter=junit` и `playwright test --reporter=junit`) и сведены в таблицы.

## Итог

| Набор | Команда | Проверок | Прошло | Упало |
|---|---|---:|---:|---:|
| Браузерные и API-сценарии (Playwright) | `npm test` | 24 | 23 | 1 |
| RAG и генерация вопросов | `npm run test:authoring` | 5 | 5 | 0 |
| Облачное хранилище | `npm run test:cloud` | 2 | 2 | 0 |
| Демо-данные | `npm run test:demo` | 1 | 1 | 0 |
| Сквозной API-сценарий | `npm run test:api` | 1 | 1 | 0 |
| **Всего** | | **33** | **32** | **1** |

Сборка `npm run build` прошла без ошибок TypeScript.

### Что упало и почему

`classroom.spec.ts` · «Учитель импортирует класс, проверяет ответы и скачивает журнал при 30 одновременных сдачах». Импорт класса, 30 одновременных сдач и проверка прошли. Тест упал на последнем шаге: браузер предложил имя файла `download` вместо `Журнал 7А.xlsx`. Журнал формируется в браузере библиотекой `write-excel-file`. В облачной среде прогона использовалась сборка Chromium старше той, которую ожидает Playwright 1.65, и, скорее всего, дело в ней. 26 ноября на Windows все 24 браузерные проверки прошли (см. [PASSPORT.md](../PASSPORT.md)). Повторный прогон этого теста в той же среде дал тот же результат. Повторить на Windows перед сдачей: `npx playwright test --config tests/playwright.config.ts tests/classroom.spec.ts`.

## Браузерные и API-сценарии (Playwright)

Каждый сценарий запускает отдельный сервер на свободном порту с временной базой. Учитель и ученики работают в независимых сессиях браузера.

| Файл | Проверок | Время, с | Итог |
|---|---:|---:|---|
| `acceptance.spec.ts` | 1 | 17,9 | ✓ |
| `authoring.spec.ts` | 1 | 4,0 | ✓ |
| `calendar-flow.spec.ts` | 1 | 7,0 | ✓ |
| `calendar.spec.ts` | 6 | 0,1 | ✓ |
| `class-concurrency.spec.ts` | 1 | 1,0 | ✓ |
| `classroom.spec.ts` | 1 | 15,4 | ✗ |
| `demo-teacher.spec.ts` | 1 | 0,6 | ✓ |
| `practice.spec.ts` | 1 | 13,4 | ✓ |
| `profile.spec.ts` | 2 | 4,4 | ✓ |
| `replacement.spec.ts` | 1 | 3,3 | ✓ |
| `results-flow.spec.ts` | 2 | 9,5 | ✓ |
| `test-policy.spec.ts` | 6 | 0,1 | ✓ |

<details>
<summary>Все 24 сценария</summary>

| Файл | Сценарий | Итог |
|---|---|---|
| acceptance | Ручной урок, PDF, журнал, выборочная разминка и постоянная база | ✓ |
| authoring | configurable authoring persists explanations, ordering, settings and scoped source search | ✓ |
| calendar-flow | calendar teacher creation reaches student, exports copies, survives restart and fits mobile | ✓ |
| calendar | recurrences retain wall time across DST and reject ambiguous and unbounded schedules | ✓ |
| calendar | API enforces ownership, student group visibility, assignment links, cancellation and exceptions | ✓ |
| calendar | ICS escapes newlines and punctuation and exports UTC boundaries | ✓ |
| calendar | series export retains recurrence periods with UTC DST transitions | ✓ |
| calendar | future edit preserves past occurrences and reports class overlaps | ✓ |
| calendar | series export filters moved occurrences by student class and material honors selected pages | ✓ |
| class-concurrency | a class starts and submits concurrently without duplicate attempts or leaked results | ✓ |
| classroom | Учитель импортирует класс, проверяет ответы и скачивает журнал при 30 одновременных сдачах | ✗ |
| demo-teacher | демо-кабинет учителя открывается без пароля и содержит класс и урок | ✓ |
| practice | Открытый практикум восстанавливает личные ответы после замены базы | ✓ |
| profile | profile persists language/theme/name, validates password and revokes other sessions | ✓ |
| profile | anonymous preferences persist and 360px layout stays within viewport | ✓ |
| replacement | Замена изменяет только выбранный вопрос после подтверждения | ✓ |
| results-flow | timed test hides results until teacher publishes and settings persist in three languages | ✓ |
| results-flow | offline answers are rejected after expiry and the server keeps the last saved answer | ✓ |
| test-policy | timed attempt requires explicit start and preserves clock/answers across reload and duplicate start | ✓ |
| test-policy | hidden submissions omit keys, scores, comments, explanations and skill totals until teacher publishes | ✓ |
| test-policy | publication is per submitted work; late work stays hidden until republished | ✓ |
| test-policy | expiry grades only saved answers and retry does not replace them or restart timer | ✓ |
| test-policy | legacy results stay immediate and new settings enforce opening and deadline boundaries | ✓ |
| test-policy | assignment and teacher details enforce ownership | ✓ |

</details>

## Модульные проверки (node:test)

| Набор | Сценарий | Итог |
|---|---|---|
| authoring | Unicode FTS indexes Kazakh, Russian and English and scopes owners | ✓ |
| authoring | chunk overlap preserves source identity and bounded context | ✓ |
| authoring | real retrieval filters selected pages and updates changed material | ✓ |
| authoring | AI deduplicates, caches by owner and model, logs actual usage and retries failure | ✓ |
| authoring | generation validates options, rejects invented quote without caching then accepts valid result | ✓ |
| cloud | seed preserves WAL, pending updates conflict and retry against fresh snapshots | ✓ |
| cloud | Vercel refuses API work without its store token | ✓ |
| demo | demo seed creates assigned source-backed lessons and preserves attempts on rerun | ✓ |

## Сквозной API-сценарий

`npm run test:api` проходит по API целиком: PDF, роли, версии уроков, проверка цитат, автосохранение, идемпотентная сдача, оценки, журнал, аналитика, адресная разминка, повторное проведение и SQLite. Итог прогона: «успешно».

## Что не проверялось автоматически

- Генерация вопросов через настоящий Gemini. В тестах провайдер ИИ подменяется локальным сервером, чтобы не тратить лимит и не зависеть от сети.
- Работа на опубликованном сайте Vercel. Её проверяют вручную через демо-кабинет по инструкции из [PASSPORT.md](../PASSPORT.md).

## Как повторить

```powershell
npm ci
npm run build
npm run test:api
npm run test:cloud
npm run test:authoring
npm run test:demo
npm test
```

Для отчёта JUnit: `npx playwright test --config tests/playwright.config.ts --reporter=junit` (путь к файлу задаёт `PLAYWRIGHT_JUNIT_OUTPUT_NAME`) и `node --test --test-reporter=junit --test-reporter-destination=report.xml tests/authoring.test.mjs`.
