# 📄 QA Automation & SDET Resume Dossier: Ask RoMeo

> **Кандидат:** Роман Тимошенко (Romeo Timony)  
> **Целевые позиции:** Senior QA Engineer / Fullstack QA / QA Lead / AI QA & SDET  
> **Проект:** Ask RoMeo — AI Conversational Portfolio & Quality-Engineered RAG Platform  
> **Стек:** Next.js 15, React 19, TypeScript 5, Tailwind CSS v4, Vercel AI SDK 6, Zod, PostgreSQL + `pgvector`, Docker, Nginx  
> **Production URL:** [https://ask-romeo.ru](https://ask-romeo.ru)  
> **GitHub:** [https://github.com/Romeo-Timony/ask-romeo](https://github.com/Romeo-Timony/ask-romeo)

---

## 🎯 Готовые формулировки для резюме (Resume Bullet Points)

### Русский вариант (HeadHunter / Хабр Карьера)

* **Обеспечение качества недерминированных AI/RAG-систем:** спроектировал и автоматизировал 4-уровневый контур тестирования AI-сервиса на базе [scripts/eval-rag.ts](../scripts/eval-rag.ts), [data/evals/rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl) (14 RAG ground-truth кейсов, 5 проверок FAQ-роутера, 15 адверсарных failure-кейсов со `--strict` quality gate) и production-регрессию из 20 проверок ([scripts/run-production-regression.mjs](../scripts/run-production-regression.mjs)).
* **Сквозной E2E-бенчмарк:** разработал и провёл автоматизированный прогон матрицы из **105 реальных вопросов собеседования** по 6 доменам (HR, QA Lead, Playwright/Pytest, Appium, Backend/SQL/Kafka, AI/RAG) с результатом **105 / 105 (100% Pass Rate)** и **0** утечками NDA-эндпоинтов ([scripts/run-105-live-test.mjs](../scripts/run-105-live-test.mjs)).
* **Безопасность, контракты и Guardrails:** реализовал валидацию API-контрактов через `Zod` (`<= 32 KB`), двухуровневый rate limiting в PostgreSQL (`60 req/min` IP / `30 req/min` session), pre-RAG защиту от prompt-injection, пост-генерационный сканер утечек промпта (`detectPromptLeakage`) и автоматическую маскировку PII/секретов перед логированием (`redactSensitiveText`).
* **Архитектура RAG и отказоустойчивость:** реализовал гибридный поиск в PostgreSQL + `pgvector` (`ivfflat` + GIN FTS + Reciprocal Rank Fusion), 4-сигнальную модель оценки уверенности (`retrieval`, `intent`, `freshness`, `grounding`), интеллектуальное кэширование (`answer_cache` с инвалидацией по `entity_id`) и multi-provider failover (OpenAI, Groq key-pool с circuit breaker, Google Vertex AI, xAI, OpenRouter).

### English Variant (LinkedIn / International CV)

* **AI & RAG Quality Engineering (SDET Approach):** Architected a multi-layer automated evaluation harness ([scripts/eval-rag.ts](../scripts/eval-rag.ts), [data/evals/rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl)) covering 14 ground-truth retrieval cases, 5 semantic FAQ routing checks, 15 adversarial guardrail failure cases (`--strict` CI-ready gate), and a 20-check production regression suite ([scripts/run-production-regression.mjs](../scripts/run-production-regression.mjs)).
* **End-to-End Interview Benchmark:** Built and executed a live SSE streaming benchmark across **105 technical and behavioral interview scenarios** spanning 6 QA/engineering domains, achieving **105 / 105 (100% Pass Rate)** with zero NDA endpoint leaks ([scripts/run-105-live-test.mjs](../scripts/run-105-live-test.mjs)).
* **Security, Contracts & Observability:** Enforced `Zod` API request boundaries (`<= 32 KB`), PostgreSQL-backed dual-scope rate limiting (`60 rpm` IP / `30 rpm` session), pre-RAG injection & privacy gates, post-generation prompt leakage detection, PII/secret redaction, and structured Postgres telemetry (`ask_events`, `answer_feedback`, `ai_provider_usage`).
* **Resilient Hybrid RAG Architecture:** Engineered hybrid retrieval on PostgreSQL + `pgvector` (`ivfflat` + GIN FTS + Weighted RRF), 4-signal answer confidence scoring, entity-aware cache invalidation, and multi-provider LLM failover with Groq key-pool circuit breaking.

---

## 📊 Верифицированные метрики и факты (для защиты на интервью)

| Метрика / Артефакт | Значение | Как измерено и где лежит в коде |
| :--- | :---: | :--- |
| **Pass Rate E2E-бенчмарка** | **105 / 105 (100%)** | Прогон по 6 доменным блокам: [run-105-live-test.mjs](../scripts/run-105-live-test.mjs) → [interview_105_results.json](../scripts/interview_105_results.json) |
| **NDA & Regression Leak Rate** | **0 / 105 (0%)** | Автоматическая проверка отсутствия `/api/v*/counters`, `/readings` и запрещённых счётчиков |
| **Latency (SSE полный поток)** | **Min 31 мс · p50 12.54 с · p95 20.19 с** | Замер полного времени генерации 105 ответов (`maxDuration = 30s`) |
| **Наборы оценок (Eval Coverage)** | **14 RAG + 5 FAQ + 15 Failure + 20 Prod** | [eval-rag.ts](../scripts/eval-rag.ts), [rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl), [run-production-regression.mjs](../scripts/run-production-regression.mjs) |
| **Hybrid RRF Weights** | **0.35 / 0.35 / 0.15 / 0.10 / 0.05** | Lexical, Vector, Entity, Intent, Freshness (`k = 60`, `Top-K = 5`) в [search.ts](../src/lib/rag/search.ts) |
| **Composite Confidence Formula** | **4 взвешенных сигнала** | `0.30*retrieval + 0.20*intent + 0.20*freshness + 0.30*grounding` в [chat-context.ts](../src/lib/rag/chat-context.ts) |

---

## 💼 Кейсы STAR для собеседований

### Кейс 1: Построение SDET-инфраструктуры для тестирования RAG и LLM
* **Situation:** После обновления базы знаний портфолио ручная проверка ответов ассистента перестала масштабироваться: оставался риск галлюцинаций, смешения контекста компаний и случайного раскрытия внутренних деталей.
* **Task:** Внедрить воспроизводимую систему автоматического контроля качества, отделяющую ошибки поиска (retrieval) от ошибок маршрутизации и генерации.
* **Action:**
  1. Написал [eval-rag.ts](../scripts/eval-rag.ts) с поддержкой `search-only` (без LLM-ключей) и строгого режима `--chat --strict --json`.
  2. Вынес адверсарные сценарии (инъекции, приватные данные, фейковые ссылки, завышение грейда) в [rag-failure-cases.jsonl](../data/evals/rag-failure-cases.jsonl).
  3. Сформировал сквозной live-сьют на 105 вопросов интервью и production-регрессию из 20 проверок.
* **Result:** Любое изменение корпуса знаний, роутера или промпта проходит формальную проверку за один прогон, а бенчмарк зафиксировал **105 / 105 PASS** без единой утечки NDA.

### Кейс 2: Отказоустойчивость LLM-шлюза и контроль стоимости
* **Situation:** Внешние LLM API подвержены лимитам (`429 Rate Limit`), сетевым таймаутам и высоким задержкам на типовых вопросах.
* **Task:** Обеспечить предсказуемую доступность сервиса, мгновенную отдачу частых ответов и изоляцию сбоев провайдеров.
* **Action:**
  1. Настроил семантический FAQ-роутер (`directMin = 0.88`, `marginMin = 0.12`) и кэш `answer_cache` (TTL 24 ч, порог `confidence >= 0.70`) с инвалидацией по `entity_id`.
  2. Внедрил в [providers.ts](../src/lib/ai/providers.ts) пул ключей Groq с circuit breaker (`3` ошибки → `15 мин` cooldown, `429` → `60 мин`) и автоматический failover на OpenAI, Vertex AI, xAI и OpenRouter.
* **Result:** Типовые запросы обслуживаются из кэша за десятки миллисекунд без вызова LLM, а деградация одного провайдера не ломает пользовательский поток.

---

## 🧠 Быстрая шпаргалка к вопросам на интервью

* **«Как вы тестировали RAG?»**  
  «Разделил контур на 4 слоя: 1) `search-only` проверка retrieval на 14 эталонных вопросах (попадание `entity_id` в Top-K, контроль `visibility` и `has_todo`); 2) проверка семантического FAQ-роутера (score + margin); 3) 15 адверсарных failure-кейсов в JSONL с проверкой роута, языка, границ confidence и запрещённых паттернов; 4) сквозной E2E-бенчмарк на 105 вопросов и 20-проверочная production-регрессия.»
* **«Как вы боретесь с галлюцинациями и утечками?»**  
  «Комбинация из 3 барьеров: pre-RAG фильтр (`prompt_attack`, `private_or_unsafe`), жёсткое заземление системного промпта на чанках со статусом `confirmed/uncertain` (с fallback `insufficient_evidence` при нехватке данных) и post-generation сканер `detectPromptLeakage()`.»
* **«Чего ещё не хватает в тестировании этого проекта?»**  
  «Следующие инженерные шаги — вынести CLI-сьюты в GitHub Actions как блокирующий PR quality gate, добавить Playwright E2E-тесты клиентского React-интерфейса и вынести runtime-состояние cooldown-ов ключей Groq из памяти процесса в Postgres при горизонтальном масштабировании.»

Полный разбор стратегии, метрик и SQL-телеметрии: [QA_STRATEGY_AND_METRICS.md](QA_STRATEGY_AND_METRICS.md).
