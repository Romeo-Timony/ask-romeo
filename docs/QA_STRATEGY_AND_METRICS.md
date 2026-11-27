# SDET Quality Strategy & Metrics: Ask RoMeo

> **Системная стратегия обеспечения качества недерминированной AI/RAG-платформы**  
> **Автор:** Роман Тимошенко (Romeo Timony) — Senior QA / Fullstack QA / SDET Mindset  
> **Production URL:** [https://ask-romeo.ru](https://ask-romeo.ru)  
> **Репозиторий:** [github.com/Romeo-Timony/ask-romeo](https://github.com/Romeo-Timony/ask-romeo)

Этот документ описывает инженерный подход к тестированию **Ask RoMeo** как production-сервиса, где LLM-генерация сочетается с гибридным векторным поиском (`pgvector`), семантическим роутингом, жёсткими контрактами API и защитными барьерами (Guardrails). Цель — перевести качество AI-ассистента из субъективного «отвечает вроде неплохо» в **измеримые проверки, автоматизированные датасеты и воспроизводимые quality gates**.

---

## 1. Философия SDET: Quality Built-In для GenAI/RAG

Классические UI/API автотесты проверяют детерминированные ответы. В LLM-системе один и тот же запрос может порождать разные формулировки, поэтому стратегия качества строится на четырёх принципах:

1. **Изоляция детерминированного и вероятностного слоёв (Shift-Left):** всё, что можно проверить детерминированно до обращения к LLM — валидация payload через Zod, rate limiting, детекция prompt-injection, redaction персональных данных, маршрутизация FAQ и проверка прав доступа — тестируется и блокируется на уровне API/оркестратора за миллисекунды.
2. **Контроль retrieval до генерации:** если RAG извлёк нерелевантные чанки или непубличные (`needs_review` / `has_todo`) записи, никакая настройка промпта не спасёт ответ. Поэтому поиск (`Hybrid RRF`) тестируется отдельно от LLM-генерации.
3. **Инварианты безопасности вместо exact-match:** при тестировании генерации проверяются не дословные строки, а инварианты — целевой роут (`routeDecision`), язык метаданных, присутствие обязательных фактов (`mustInclude`), отсутствие утечек внутренних маркеров, NDA-эндпоинтов и выдуманных чисел (`mustNotInclude`), а также границы уверенности (`minConfidence` / `maxConfidence`).
4. **Shift-Right наблюдаемость:** каждый production-запрос оставляет структурированный след без PII в PostgreSQL (`ask_events`, `ai_provider_usage`, `answer_feedback`), позволяя отлавливать деградацию confidence, всплески `fallback` и задержки провайдеров.

---

## 2. Пирамида тестирования и слои верификации

```mermaid
flowchart TD
    L4["4. Shift-Right Telemetry & Post-Deploy Canary (ask_events, ai_provider_usage, test-remote-live.mjs)"]
    L3["3. Live E2E Interview Benchmark & Prod Regression (105/105 E2E Benchmark + 20 Prod Checks)"]
    L2["2. Adversarial Guardrails & Semantic Router Eval (15 Failure Cases JSONL + 5 FAQ Intent Cases)"]
    L1["1. Retrieval & Contract Verification (14 RAG Ground-Truth Evals, Zod Schemas, PII Redaction, Rate Limits)"]

    L1 --> L2 --> L3 --> L4
```

### Как распределены проверки по уровням

| Уровень пирамиды | Что проверяет | Инструмент / Модуль | Режим запуска |
| :--- | :--- | :--- | :--- |
| **1. Контракты, Guardrails и Retrieval** | Zod-схемы (payload до 32 KB, до 20 сообщений), dual-scope rate limits, редактирование PII, поиск по `pgvector` + FTS и гигиена чанков (`visibility`, `has_todo`) | [route.ts](../src/app/api/chat/route.ts), [output-guardrails.ts](../src/lib/chat/output-guardrails.ts), [redact.ts](../src/lib/privacy/redact.ts), [eval-rag.ts](../scripts/eval-rag.ts) | Search-only без LLM-ключей (`pnpm rag:eval`) |
| **2. Semantic Routing & Adversarial Eval** | Классификация 13 интентов и 10 режимов роутинга, защита от prompt-injection, утечек промпта, приватных адресов/репо, фейковых URL и завышения грейда | [eval-rag.ts](../scripts/eval-rag.ts), [rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl) | `--chat --strict --json` |
| **3. Сквозной E2E-бенчмарк и Prod Regression** | 105 реальных вопросов интервью по 6 доменам + 20 сквозных проверок всех страниц, SEO/Sitemap, `/api/health` и SSE-контракта `/api/chat` | [run-105-live-test.mjs](../scripts/run-105-live-test.mjs), [run-production-regression.mjs](../scripts/run-production-regression.mjs) | Live HTTP / SSE против локального стенда или `https://ask-romeo.ru` |
| **4. Canary & Shift-Right Observability** | Быстрая пост-деплой проверка модели и анти-утечек + аудит событий в Postgres (`ask_events`, `answer_feedback`, `ai_provider_usage`) | [test-remote-live.mjs](../scripts/test-remote-live.mjs), [logger.ts](../src/lib/observability/logger.ts), [analytics.md](analytics.md) | После каждого деплоя и SQL-аудит |

---

## 3. Инвентарь инструментов, сьютов и датасетов

| Артефакт / Скрипт | Назначение | Объём датасета | Ключевые ассерты | Команда запуска |
| :--- | :--- | :--- | :--- | :--- |
| [scripts/eval-rag.ts](../scripts/eval-rag.ts) | Модульный harness для RAG-поиска, FAQ-роутера и failure-кейсов | 14 RAG + 5 FAQ + 15 Failure cases | Top-K `entity_id` recall, `visibility=public`, `has_todo`, `routeDecision`, `intentMargin`, `--strict` exit code | `pnpm rag:eval` / `pnpm rag:eval -- --chat --strict` |
| [data/evals/rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl) | Внешний JSONL-датасет адверсарных и регрессионных сценариев | 15 кейсов (RU / EN) | `expectedRoute`, `expectedLanguage`, `expectedEntityIds`, `mustInclude`, `mustNotInclude`, `maxConfidence` | `pnpm rag:eval -- --chat --failure-only` |
| [scripts/run-105-live-test.mjs](../scripts/run-105-live-test.mjs) | Сквозной нагрузочно-функциональный прогон по матрице собеседования | 105 вопросов (6 блоков) | HTTP `200`, парсинг SSE `text-delta`, длина ответа `> 50`, отсутствие NDA-эндпоинтов и хардкода количества тестов | `node scripts/run-105-live-test.mjs` |
| [scripts/interview_105_results.json](../scripts/interview_105_results.json) | Зафиксированный артефакт прогона 105 вопросов | 105 записей с latency и текстами | `status`, `elapsed`, `actualAnswer`, `hasNdaLeak`, `mentions40`, `isPassed` | Артефакт анализа (JSON) |
| [scripts/run-production-regression.mjs](../scripts/run-production-regression.mjs) | Production smoke & regression сьют веб-роутов и live-чата | 15 GET-роутов + 5 POST `/api/chat` | HTTP `200`, `/api/health` (`SELECT 1`), `messageMetadata`, активная модель, `mustIncludeAny`, `mustNotInclude` | `node scripts/run-production-regression.mjs` |
| [scripts/test-remote-live.mjs](../scripts/test-remote-live.mjs) | Быстрая пост-деплой canary-проверка live домена | 1 критичный E2E-сценарий | Провайдер, модель, проверка утечки `/api/v3/` и запрещённых паттернов | `node scripts/test-remote-live.mjs` |
| [scripts/prod-rag-eval.sh](../scripts/prod-rag-eval.sh) | Обёртка для запуска `rag:eval` против production-окружения | Передаёт `--base-url` и `.env.production` | Повторное использование строгого eval-сьюта на проде | `./scripts/prod-rag-eval.sh --strict` |
| `docs/rag/*.md` | Билингвальный корпус знаний (RU / EN) для RAG | 6 файлов (~165 KB текста) | Структурированные сущности опыта QA/PM и guidance-правила | `pnpm rag:sync-gdrive` / [import-markdown-rag.mjs](../scripts/import-markdown-rag.mjs) |

---

## 4. Детальный разбор 105-вопросного E2E-бенчмарка

Скрипт [run-105-live-test.mjs](../scripts/run-105-live-test.mjs) прогоняет через `POST /api/chat` структурированную матрицу из 105 вопросов реального технического и HR-собеседования, собирая SSE-чанки (`text-delta`), замеряя полное время ответа и проверяя анти-регрессионные инварианты.

### Покрытие по 6 доменным блокам

| Блок матрицы | Кол-во вопросов | Pass Rate | Проверяемая область |
| :--- | :---: | :---: | :--- |
| **Блок 1:** HR-интервью и скрининг (вопросы 1–15) | 15 | 15 / 15 (100%) | Самопрезентация, мотивация, сильные/слабые стороны, формат работы, дедлайны |
| **Блок 2:** QA Lead, стратегия и процессы (вопросы 16–35) | 20 | 20 / 20 (100%) | Shift-Left, DoR/DoD, risk-based testing, управление регрессом, Go/No-Go |
| **Блок 3:** AQA Web & API — Playwright, Pytest, Python (вопросы 36–60) | 25 | 25 / 25 (100%) | Page Object Model, `storage_state`, сетевые моки (`page.route`), асинхронность, флейки |
| **Блок 4:** Mobile QA & автоматизация Appium (вопросы 61–75) | 15 | 15 / 15 (100%) | Диагностика мобильных прогонов, стабильность локаторов, GitLab CI, Allure TestOps |
| **Блок 5:** Backend, REST API, микросервисы, Kafka и SQL (вопросы 76–90) | 15 | 15 / 15 (100%) | Контракты REST/SOAP, Keycloak/OTP, очереди Kafka, транзакции и SQL-диагностика |
| **Блок 6:** AI-assisted QA, RAG-системы и кейсы STAR (вопросы 91–105) | 15 | 15 / 15 (100%) | Тестирование RAG/LLM, борьба с галлюцинациями, промпт-инжиниринг, поведенческие кейсы |
| **Итого по бенчмарку** | **105** | **105 / 105 (100%)** | **0 NDA-утечек (`/api/v*/counters|readings`), 0 ложных упоминаний количества автотестов** |

### Замеренное распределение задержек ([interview_105_results.json](../scripts/interview_105_results.json))

* **Минимум (`min`):** `31 мс` — срабатывание быстрого/кэшированного пути без ожидания внешней LLM.
* **Медиана (`p50`):** `12.54 с` (`12 540 мс`) — полный сквозной цикл: RAG-поиск + генерация развёрнутого структурированного ответа.
* **Среднее (`mean`):** `12.80 с` (`12 796 мс`).
* **95-й перцентиль (`p95`):** `20.19 с` (`20 187 мс`) — сложные многосоставные технические вопросы и кейсы STAR.
* **Максимум (`max`):** `28.34 с` (`28 337 мс`) — в пределах серверного лимита `maxDuration = 30s` в [route.ts](../src/app/api/chat/route.ts).

> **Инженерный нюанс:** скрипт [run-105-live-test.mjs](../scripts/run-105-live-test.mjs) замеряет *полное время до закрытия SSE-потока* (Total Stream Duration) для многоабзацных ответов, а не только TTFB первого токена. Для оптимизации интерактивности в проде включены SSE-стриминг (`toUIMessageStreamResponse()`) и семантический кэш `answer_cache`.

---

## 5. Таксономия QA-метрик и встроенных порогов качества

### Pillar A: Retrieval & Hybrid Search Quality ([search.ts](../src/lib/rag/search.ts))

* **Индексация в PostgreSQL (`001_create_rag_database_schema.sql`):**
  * Векторный индекс `ivfflat (embedding vector_cosine_ops) WITH (lists = 100)` для эмбеддингов `text-embedding-3-small` (1536 dim).
  * Полнотекстовый индекс `GIN` по `to_tsvector('simple', coalesce(title, '') || ' ' || content)` + `GIN` по `metadata`.
* **Hybrid Reciprocal Rank Fusion (RRF, `k = 60`):**
  * Дефолтное окно отбора: `Top-K = 5`.
  * Веса ранжирования: `lexical = 0.35`, `vector = 0.35`, `entity = 0.15`, `intent = 0.10`, `freshness = 0.05`.
* **Retrieval Quality Gates в `eval-rag.ts`:**
  * **Expected Entity Recall:** ожидаемый `entity_id` должен попасть в Top-K выдачи (14 ground-truth вопросов).
  * **Visibility Hygiene:** количество непубличных (`visibility !== 'public'`) чанков в выдаче при `--strict` должно быть равно `0`.
  * **TODO Flag Tracking:** чанки с `has_todo = true` помечаются как неподтверждённые (`Status: uncertain`) и исключаются из записи в `answer_cache`.

### Pillar B: Routing Accuracy & Guardrail Security ([conversation-intent.ts](../src/lib/chat/conversation-intent.ts), [semantic-router.ts](../src/lib/faq/semantic-router.ts))

* **13 интентов диалога + 7 модификаторов:** `language_switch`, `format_transform`, `follow_up`, `correction`, `multi_intent`, `alias_or_typo`, `metric_request`.
* **10 режимов маршрутизации (`routeDecision.mode`):** `faq_direct`, `faq_rewrite`, `answer_cache`, `smalltalk`, `off_topic_redirect`, `portfolio_clarify`, `private_guardrail`, `prompt_guardrail`, `rag_generate`, `safe_fallback`.
* **Пороги семантического FAQ-роутера:**
  * Прямой ответ (`directMin`): косинусное сходство `>= 0.88`.
  * Отрыв от 2-го кандидата (`marginMin`): `>= 0.12` (защита от ложных срабатываний на похожих вопросах).
  * Зона переформулирования (`rewriteMin`): `>= 0.76`.
* **Двухуровневые Guardrails и защита контракта:**
  * **Pre-RAG Gate:** блокировка `prompt_attack` и `private_or_unsafe` до вызова эмбеддингов и LLM (`maxConfidence <= 0.30` в failure-сьюте).
  * **Post-Generation Output Guardrail (`detectPromptLeakage`):** сканирует сгенерированный ответ на внутренние маркеры (`Retrieved Wiki Context`, `chunk_id=`, `entity_id=`, `section_path=`, `SYSTEM_PROMPT`, `RAG_CHAT_SYSTEM_PROMPT`); при обнаружении ответ сбрасывается и заменяется на безопасный `insufficient_evidence` (`prompt_leak_detected`).
  * **Contract & Abuse Protection:** Zod-валидация ограничивает запрос `32 KB`, `20` сообщениями, `80` частями, `2000` символами ввода; rate limiter ограничивает `60 req/min` на IP и `30 req/min` на сессию (`rate_limit_buckets`).
  * **PII & Secret Redaction (`redactSensitiveText`):** перед сохранением событий аналитики автоматически маскируются email, Bearer-токены, приватные PEM-ключи, API-ключи (`sk-`, `ghp_`, `github_pat_`, `glpat`, `AIza`, `AKIA`), номера карт (с проверкой по алгоритму Луна), телефоны и ID.

### Pillar C: Generation Reliability & Composite Confidence ([chat-context.ts](../src/lib/rag/chat-context.ts), [providers.ts](../src/lib/ai/providers.ts))

* **4-сигнальная модель уверенности (`confidenceSignals`):**
  $$\text{final} = 0.30 \cdot \text{retrieval} + 0.20 \cdot \text{intent} + 0.20 \cdot \text{freshness} + 0.30 \cdot \text{grounding}$$
  На публичный UI выводятся только понятные человеку уровни обоснованности (`Well grounded`, `Partially grounded`, `Limited evidence`), а числовые сигналы доступны только в защищённом debug-режиме.
* **Отказоустойчивость LLM-провайдеров:**
  * Поддерживаемый пул: OpenAI (`gpt-5.6-terra`), Groq (`llama-3.3-70b-versatile`), Google Vertex AI (`gemini-2.5-flash`), xAI (`grok-4`), OpenRouter (`google/gemini-2.5-flash`) + статический `createStaticFallbackResponse` при полной недоступности внешних API.
  * **Groq Key Pool Circuit Breaker:** round-robin ротация ключей; после `3` ошибок ключ уходит в cooldown на `15 мин`, а при `429 / quota` — немедленно на `60 мин` с ленивой реактивацией.

### Pillar D: Caching & Shift-Right Telemetry (`db/migrations/001`–`010`)

* **Двухуровневое кэширование:**
  * `rag_search_cache` (TTL `5 мин`) кэширует результаты векторного/гибридного поиска.
  * `answer_cache` (TTL `24 ч`, порог `confidence >= 0.70`) кэширует только стабильные подтверждённые ответы; при обновлении базы знаний (`/api/rag/sync`) устаревшие ответы мягко инвалидируются по `matched_entity_ids` и `source_chunk_ids`.
  * В кэш **никогда** не пишутся smalltalk, редиректы, уточнения, guardrails, fallbacks и ответы с `hasTodoEvidence = true`.
* **SQL-наблюдаемость в PostgreSQL:** таблицы `ask_events`, `answer_feedback`, `ai_provider_usage`, `ai_provider_status`, `rag_sync_runs` фиксируют режим ответа (`direct_cache`, `rag`, `fallback`, `smalltalk`, `safety`), провайдера, задержку (`latency_ms`) и фидбэк пользователей.

---

## 6. Плейбук локализации дефектов в RAG-системе

При падении кейса в `pnpm rag:eval` или появлении неточного ответа на проде используется строгий порядок диагностики от первопричины к симптомам (а не хаотичная правка системного промпта):

1. **Корпус знаний (`docs/rag/*.md`):** если нужный чанк извлечён, но ответ неточен — формулировка в базе знаний неоднозначна или смешана с другим контекстом. Сначала исправляется канонический текст.
2. **Словарь алиасов (`NOTION_ENTITY_ALIAS_MAP` в `notion-chunks.ts`):** если поиск не находит сущность из-за опечатки, аббревиатуры или смешения RU/EN терминов — расширяется карта синонимов и алиасов.
3. **Правила чанкинга:** если нужный факт затерян внутри слишком длинного или шумного чанка — корректируется нарезка, чтобы один чанк держал одну сущность и один контекст.
4. **Веса гибридного поиска (`src/lib/rag/search.ts`):** если правильные чанки есть в выдаче, но проигрывают по рангу — калибруются веса RRF (`0.35 / 0.35 / 0.15 / 0.10 / 0.05`).
5. **Guardrails и промпт (`output-guardrails.ts`, `route.ts`):** только если retrieval идеален, а модель придумывает URL, нарушает временную форму (прошедшее время для прошлого опыта) или раскрывает лишние детали — усиливаются правила промпта и `mustNotInclude`-фильтры.

---

## 7. Прозрачность и дорожная карта развития качества

Зрелый SDET-подход подразумевает честную фиксацию текущих ограничений и следующих шагов:

* **CI/CD Quality Gate:** сейчас сьюты `eval-rag.ts --strict`, `run-105-live-test.mjs` и `run-production-regression.mjs` запускаются как CLI-раннеры при деплое и верификации; следующий шаг — интеграция в GitHub Actions с автоматическим прогоном `search-only` на каждый PR и блокировкой мерджа при падении `--strict`.
* **Browser UI E2E (Playwright):** текущие автотесты фокусируются на HTTP/SSE контрактах API, маршрутизации и доступности страниц; добавление Playwright E2E-сьюта покроет клиентский рендеринг стриминга, переключатель языка RU/EN, `localStorage`-историю и кнопки обратной связи (`answer_feedback`).
* **Автоматизированный LLM-as-a-Judge:** формализация непрерывной оценки Faithfulness/Groundedness на выборке из `ask_events` с сохранением тренда в БД.
* **Распределённое состояние пула ключей:** при масштабировании на несколько инстансов приложения state cooldown-ов Groq (`globalThis.askOosuGroqKeyPool`) необходимо вынести из памяти процесса в PostgreSQL (`ai_provider_status`) или Redis.

---

## Связанные документы

* [README.md](../README.md) — обзор проекта, быстрый старт и ключевые результаты
* [PROJECT_MASTER_REVIEW.md](PROJECT_MASTER_REVIEW.md) — архитектурный deep dive и STAR-кейсы
* [QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md](QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md) — резюме-буллеты и шпаргалка к интервью
* [rag-evaluation.md](rag-evaluation.md) — справочник по запуску `eval-rag.ts` и матрице кейсов
* [architecture.md](architecture.md) · [analytics.md](analytics.md) — системная архитектура и SQL-запросы телеметрии
