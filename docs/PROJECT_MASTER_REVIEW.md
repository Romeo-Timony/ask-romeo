# 🏛️ PROJECT MASTER REVIEW: Ask RoMeo

> **Исчерпывающий обзор проекта для технических лидеров, QA-архитекторов и нанимающих менеджеров**  
> **Автор:** Роман Тимошенко (Romeo Timony) — Senior QA / Fullstack QA / AI Systems Engineer  
> **Production URL:** [https://ask-romeo.ru](https://ask-romeo.ru)  
> **GitHub:** [github.com/Romeo-Timony/ask-romeo](https://github.com/Romeo-Timony/ask-romeo)

---

## 📑 Оглавление

1. [Паспорт проекта и бизнес-контекст](#1-паспорт-проекта-и-бизнес-контекст)
2. [Архитектурный Deep Dive](#2-архитектурный-deep-dive)
3. [Бизнес-ценность для HR и нанимающих команд](#3-бизнес-ценность-для-hr-и-нанимающих-команд)
4. [Методология тестирования и QA-метрики](#4-методология-тестирования-и-qa-метрики)
5. [Шпаргалка для технического интервью (Q&A)](#5-шпаргалка-для-технического-интервью-qa)

---

## 1. Паспорт проекта и бизнес-контекст

| Параметр | Значение |
| :--- | :--- |
| **Название проекта** | **Ask RoMeo** |
| **Тип системы** | Диалоговое AI-портфолио с гибридным RAG, семантическим роутингом и автоматизированным QA-контуром |
| **Технологический стек** | Next.js `15.1.9` (App Router), React `19.0.1`, TypeScript `5`, Tailwind CSS `v4`, Vercel AI SDK `v6`, Zod, PostgreSQL + `pgvector`, Docker, Nginx |
| **LLM-пул** | OpenAI (`gpt-5.6-terra`), Groq (`llama-3.3-70b-versatile`), Google Vertex AI (`gemini-2.5-flash`), xAI (`grok-4`), OpenRouter (`google/gemini-2.5-flash`) |
| **Целевая аудитория** | CTO, QA Lead, Staff SDET, Нанимающие менеджеры, HR-директора и рекрутеры |
| **Ключевой инженерный вызов** | Объединить живой диалоговый UX со строгой фактологической точностью, защитой от prompt-injection и NDA-утечек, отказоустойчивостью провайдеров и воспроизводимым регрессионным тестированием |

---

## 2. Архитектурный Deep Dive

### 2.1 Поток обработки запроса и точки контроля качества

```mermaid
flowchart TD
    User["Visitor Question (RU / EN)"] -->|POST /api/chat| Guard["API Contract & Rate Limiter (Zod <= 32KB, 60rpm IP / 30rpm Session)"]
    Guard --> Gate["Conversation Intent Gate (13 Intents, 7 Modifiers)"]

    Gate -->|"prompt_attack / private_or_unsafe"| Refuse["Safe Guardrail Response (No RAG, No Cache)"]
    Gate -->|"smalltalk / off_topic / clarify"| Direct["Deterministic Conversational Reply"]
    Gate -->|"portfolio / technical / recruiter"| Semantic["Semantic FAQ Router (direct >= 0.88, margin >= 0.12)"]

    Semantic -->|"faq_direct"| Cache["FAQ / Postgres answer_cache (TTL 24h, conf >= 0.70)"]
    Semantic -->|"rag_required / faq_rewrite"| Retrieval["Hybrid RAG Search (pgvector ivfflat + GIN FTS + RRF Top-5)"]

    Retrieval -->|"No public evidence for high-risk link"| Fallback["Safe Fallback (insufficient_evidence)"]
    Retrieval -->|"Grounded Evidence + Policy Chunks"| Failover["LLM Generation + Multi-Provider Failover & Tools"]

    Failover --> OutputCheck["detectPromptLeakage() + 4-Signal Confidence"]
    OutputCheck -->|SSE Stream| User
    OutputCheck --> Telemetry["ask_events (PII-Redacted) + ai_provider_usage + answer_cache"]
```

### 2.2 Оркестрация Vercel AI SDK 6 и Agentic Tool Calling

* В [route.ts](../src/app/api/chat/route.ts) используется `streamText` (через `generateAnswerWithFallback`) и транспорт `toUIMessageStreamResponse()`, синхронизированный с React 19 `useChat`.
* Зарегистрировано 8 доменных инструментов, валидируемых через Zod (лимит `stepCountIs(2)`): `getProjects`, `getPresentation`, `getResume`, `getContact`, `getSkills`, `getInternship`, `getCrazy`, `getSports`.
* Системный промпт жёстко фиксирует правила: отвечать строго по извлечённым фактам, говорить о прошлом коммерческом опыте (в т. ч. Sminex) в прошедшем времени, не раскрывать возраст/личную жизнь и не упоминать внутренние названия файлов или `chunk_id`.

### 2.3 Гибридный RAG-конвейер в PostgreSQL (`pgvector`)

* **Векторизация и схема БД ([001_create_rag_database_schema.sql](../db/migrations/001_create_rag_database_schema.sql)):** таблица `rag_chunks` хранит эмбеддинги `text-embedding-3-small` размерностью `1536`, индекс `ivfflat (embedding vector_cosine_ops) WITH (lists = 100)`, а также `GIN`-индекс полнотекстового поиска (`to_tsvector('simple', ...)`) и `GIN` по `metadata`.
* **Hybrid Reciprocal Rank Fusion ([search.ts](../src/lib/rag/search.ts)):** объединяет лексический поиск, векторное сходство, буст по алиасам сущностей (`entity_id`), интент и свежесть с `k = 60`, `Top-K = 5` и весами `0.35 / 0.35 / 0.15 / 0.10 / 0.05`.
* **Умная инвалидация кэша:** `rag_search_cache` (TTL 5 мин) и `answer_cache` (TTL 24 ч) хранят `matched_entity_ids` и `source_chunk_ids`. При синхронизации знаний через `/api/rag/sync` устаревшие ответы в кэше автоматически инвалидируются.

### 2.4 Отказоустойчивость провайдеров и безопасность

* **Multi-Provider Failover & Groq Key Pool ([providers.ts](../src/lib/ai/providers.ts)):**
  * Поддерживаются OpenAI (`gpt-5.6-terra`), Groq (`llama-3.3-70b-versatile`), Google Vertex AI (`gemini-2.5-flash`), xAI (`grok-4`) и OpenRouter, плюс статический fallback при полной потере внешних API.
  * Для Groq реализован round-robin пул ключей: `3` ошибки подряд отключают ключ на `15 мин`, а `429 / quota` — на `60 мин`.
* **Двухуровневая защита от утечек ([output-guardrails.ts](../src/lib/chat/output-guardrails.ts), [redact.ts](../src/lib/privacy/redact.ts)):**
  * Pre-RAG фильтр отсекает `prompt_attack` и `private_or_unsafe`.
  * Post-generation сканер `detectPromptLeakage()` блокирует утечку `Retrieved Wiki Context`, `chunk_id=`, `entity_id=`, `section_path=`, `SYSTEM_PROMPT`, `RAG_CHAT_SYSTEM_PROMPT`.
  * `redactSensitiveText()` маскирует email, Bearer-токены, PEM-ключи, API-ключи, банковские карты (по алгоритму Луна) и телефоны перед сохранением событий в `ask_events`.

---

## 3. Бизнес-ценность для HR и нанимающих команд

1. **Интерактивный технический скрининг 24/7:** рекрутер или техлид может за 2 минуты проверить реальную глубину знаний кандидата в QA-стратегии, Playwright/Pytest, Appium, REST/SQL/Kafka и AI-инструментах.
2. **Экономия бюджета LLM за счёт многоуровневого кэша:** семантический роутер FAQ (`directMin = 0.88`, `marginMin = 0.12`), `rag_search_cache` и `answer_cache` (TTL 24 ч, `confidence >= 0.70`) исключают повторные вызовы платных моделей на частые и типовые вопросы.
3. **Доказательство T-Shaped инженерной зрелости:** проект объединяет QA-архитектуру, TypeScript/Next.js разработку, проектирование PostgreSQL-схем (`10` миграций), адверсарную безопасность и Docker/Nginx деплой.

### Ключевые кейсы в формате STAR

#### Кейс 1: Превращение недерминированного RAG-чата в тестируемый сервис
* **Situation:** при обновлении базы знаний (опыт в Sminex, DPD, Messer Group, KODE, проекты PM/QA) LLM могла смешивать контекст, использовать настоящее время для прошлого опыта или выдавать запрещённые NDA-детали.
* **Task:** выстроить многоуровневую систему автоматической валидации поиска, роутинга, безопасности и сквозного качества ответов.
* **Action:**
  1. Разделил тестирование на независимый retrieval-слой (14 кейсов), роутинг FAQ (5 кейсов) и адверсарный JSONL-датасет (15 failure-кейсов) в [eval-rag.ts](../scripts/eval-rag.ts).
  2. Собрал матрицу из 105 вопросов реального собеседования и автоматизировал её прогон в [run-105-live-test.mjs](../scripts/run-105-live-test.mjs).
  3. Настроил пост-деплой регрессионный прогон 15 веб-маршрутов и 5 live-запросов к `/api/chat` ([run-production-regression.mjs](../scripts/run-production-regression.mjs)).
* **Result:** зафиксированы **105 / 105 (100% Pass Rate)** в E2E-бенчмарке с **0** утечками NDA-эндпоинтов и **0** регрессий по запрещённым счётчикам.

#### Кейс 2: Защита AI-сервиса от злоупотреблений, утечек промпта и сбоев API
* **Situation:** публичный AI-чат без лимитов и фильтрации уязвим к DDoS по токенам, prompt-injection и ошибкам `429 Rate Limit`.
* **Task:** обеспечить защиту периметра, отказоустойчивость провайдеров и прозрачную диагностику без хранения PII.
* **Action:**
  1. Внедрил Zod-ограничение контракта (`32 KB`, до `20` сообщений) и атомарный Postgres rate limiter (`60 req/min` IP / `30 req/min` session).
  2. Реализовал pre-RAG intent gate + post-generation `detectPromptLeakage()` + `redactSensitiveText()`.
  3. Добавил каскадный failover провайдеров и circuit breaker для пула ключей Groq.
* **Result:** подтверждена устойчивость к инъекциям и утечкам в 15 адверсарных кейсах JSONL, а телеметрия в `ask_events` и `ai_provider_usage` позволяет отслеживать стабильность в реальном времени.

---

## 4. Методология тестирования и QA-метрики

Подробная SDET-документация с формулами, датасетами и SQL-запросами вынесена в отдельный документ: **[QA_STRATEGY_AND_METRICS.md](QA_STRATEGY_AND_METRICS.md)**.

### Сводка подтверждённых результатов и настроенных порогов

| Направление | Показатель / Конфигурация | Подтверждение в репозитории |
| :--- | :--- | :--- |
| **E2E Interview Benchmark** | **105 / 105 PASS (100%)**, 6 блоков | [interview_105_results.json](../scripts/interview_105_results.json) |
| **Анти-утечки в 105 E2E** | **0 / 105** NDA-эндпоинтов и хардкода счётчиков | [run-105-live-test.mjs](../scripts/run-105-live-test.mjs) |
| **Замер E2E Latency (полный поток)** | Min `31 мс`, Median `12.54 с`, Mean `12.80 с`, p95 `20.19 с`, Max `28.34 с` | [interview_105_results.json](../scripts/interview_105_results.json) |
| **RAG + FAQ + Failure Evals** | **14 RAG** + **5 FAQ** + **15 Adversarial JSONL** (`--strict` gate) | [eval-rag.ts](../scripts/eval-rag.ts), [rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl) |
| **Production Regression** | **20 проверок** (15 GET роутов + 5 POST `/api/chat`) | [run-production-regression.mjs](../scripts/run-production-regression.mjs) |
| **Composite Confidence** | `0.30*retrieval + 0.20*intent + 0.20*freshness + 0.30*grounding` | [chat-context.ts](../src/lib/rag/chat-context.ts) |
| **Hybrid RRF Search** | Веса `0.35 / 0.35 / 0.15 / 0.10 / 0.05`, `k = 60`, `Top-K = 5` | [search.ts](../src/lib/rag/search.ts) |

---

## 5. Шпаргалка для технического интервью (Q&A)

#### 1. Как вы тестируете недерминированные системы вроде LLM и RAG?
> Я разделяю тестирование на детерминированный и вероятностный контуры. Сначала независимо тестирую retrieval (попадание нужных `entity_id` в Top-K, отсутствие `needs_review` и контроль `has_todo` через `pnpm rag:eval`). Затем проверяю роутинг интентов и адверсарные инварианты (маршрут, язык, границы confidence, обязательные и запрещённые фрагменты в `data/evals/rag-failure-cases.jsonl`). Финальный слой — сквозной прогон 105 вопросов собеседования через live `/api/chat` и production-регрессия 20 проверок.

#### 2. Как устроена защита от Prompt Injection и утечки контекста?
> Защита работает в три эшелона: до поиска (`classifyConversationIntent` отсекает `prompt_attack` и `private_or_unsafe`), в системном промпте (запрет на упоминание внутренних ID и файлов) и после генерации (`detectPromptLeakage()` перехватывает `Retrieved Wiki Context`, `chunk_id=`, `entity_id=`, `section_path=`, `SYSTEM_PROMPT`, заменяя ответ на безопасный `safe_fallback`).

#### 3. Зачем нужны семантический роутер и `answer_cache`, если есть мощная LLM?
> Вызов LLM на каждый типовой вопрос увеличивает задержку и сжигает квоты. Семантический роутер сверяет эмбеддинг запроса с каноническими FAQ (`directMin = 0.88`, `marginMin = 0.12`), а `answer_cache` отдаёт проверенные ответы (`confidence >= 0.70`, TTL 24 ч) с автоматической инвалидацией при обновлении базы знаний.

#### 4. Почему для векторного поиска выбран `pgvector` вместо отдельной векторной БД?
> PostgreSQL уже используется для реляционных данных (`answer_cache`, `ask_events`, `answer_feedback`, `ai_provider_usage`, `rate_limit_buckets`). Использование `pgvector` с `ivfflat` + `GIN` полнотекстовым поиском позволило реализовать Hybrid RRF в одном транзакционном хранилище без усложнения инфраструктуры.

#### 5. Как обеспечена отказоустойчивость при сбоях LLM-провайдеров?
> В `src/lib/ai/providers.ts` реализован multi-provider failover (OpenAI / Groq / Vertex AI / xAI / OpenRouter) с circuit breaker для пула ключей Groq (`3` ошибки → cooldown `15 мин`, `429` → `60 мин`) и статическим fallback-ответом на случай полной недоступности внешних API.
