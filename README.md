# Ask RoMeo — AI-Connected Portfolio & Quality-Engineered RAG Service

[![Live Production](https://img.shields.io/badge/Live_Production-ask--romeo.ru-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ask-romeo.ru)
[![105 E2E Benchmark](https://img.shields.io/badge/105_Interview_E2E-105%2F105_PASS-16A34A?style=for-the-badge)](scripts/run-105-live-test.mjs)
[![Adversarial Evals](https://img.shields.io/badge/Guardrail_%26_Failure_Evals-15_JSONL_Cases-7C3AED?style=for-the-badge)](data/evals/rag-failure-cases.jsonl)
[![RAG & FAQ Evals](https://img.shields.io/badge/RAG_%2B_FAQ_Evals-14_%2B_5_Cases-2563EB?style=for-the-badge)](scripts/eval-rag.ts)
[![Prod Regression](https://img.shields.io/badge/Prod_Regression-20_Route_%26_API_Checks-059669?style=for-the-badge)](scripts/run-production-regression.mjs)

[![Next.js](https://img.shields.io/badge/Next.js-15.1.9-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.1-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-v6-black?style=flat-square&logo=vercel)](https://sdk.vercel.ai/)
[![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL-pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![Docker](https://img.shields.io/badge/Docker-Compose_%2B_Nginx-2496ED?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)

> **Ask RoMeo** — диалоговое AI-портфолио Романа Тимошенко (Senior QA / Fullstack QA / PM) на базе Next.js 15, Vercel AI SDK 6 и гибридного RAG (`PostgreSQL` + `pgvector`), спроектированное с **SDET-подходом к обеспечению качества недерминированных AI-систем**: от Shift-Left контрактов и адверсарных Guardrails до 105-вопросного E2E-бенчмарка и Shift-Right телеметрии.

---

## 🧭 Навигация для оценивающих проект

### Для HR-менеджеров и рекрутеров (за 1 минуту)
* **Что это:** живой 24/7 AI-собеседник ([ask-romeo.ru](https://ask-romeo.ru)), который отвечает на любые вопросы об опыте, стеке и проектах Романа на русском и английском языках, не выдумывая факты и не раскрывая NDA-данные.
* **Почему это важно для оценки кандидата:** проект доказывает не только навыки QA и автоматизации, но и умение самостоятельно построить, протестировать и вывести в production полноценный AI-сервис с контролем затрат, отказоустойчивостью и измеримым качеством.
* **Быстрые ссылки:**
  * 📄 [Резюме-буллеты и досье для интервью (RU / EN)](docs/QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md)
  * 🌐 [Живой production-стенд: ask-romeo.ru](https://ask-romeo.ru)

### Для техлидов, QA Lead и Staff SDET (техническая глубина)
* **Как тестируется недерминированный AI:** вместо ручной проверки «на глаз» система разделена на детерминированный периметр (Zod-контракты, rate limits, regex/semantic guardrails, PII redaction), слой поиска (Hybrid RRF + `pgvector` evals), слой роутинга (10 режимов + semantic margin checks) и сквозной E2E-бенчмарк с инвариантами.
* **Где смотреть доказательства в коде:**
  * 🧪 [Полная стратегия тестирования, метрики и SQL-аудит (SDET Blueprint)](docs/QA_STRATEGY_AND_METRICS.md)
  * 📊 [Мастер-обзор архитектуры и STAR-кейсы](docs/PROJECT_MASTER_REVIEW.md)
  * 🎯 [Гайд по RAG Evaluation и дебагу релевантности](docs/rag-evaluation.md)

---

## 🛡️ Подход SDET к обеспечению качества собственного сервиса

В Ask RoMeo качество встроено в каждый этап жизненного цикла запроса (**Quality Built-In**):

1. **Shift-Left & API Contracts ([route.ts](src/app/api/chat/route.ts), [redact.ts](src/lib/privacy/redact.ts)):** строгая валидация тела запроса через `Zod` (`<= 32 KB`, до `20` сообщений, до `2000` символов ввода), двухуровневый атомарный rate limiting в Postgres (`60 req/min` на IP и `30 req/min` на сессию), автоматическое редактирование PII и секретов до логирования.
2. **Pre-RAG & Post-Generation Guardrails ([conversation-intent.ts](src/lib/chat/conversation-intent.ts), [output-guardrails.ts](src/lib/chat/output-guardrails.ts)):** атаки на системный промпт (`prompt_attack`) и запросы приватных данных (`private_or_unsafe`) перехватываются *до* RAG и LLM. После генерации `detectPromptLeakage()` повторно проверяет текст на утечку внутренних маркеров (`Retrieved Wiki Context`, `chunk_id=`, `entity_id=`, `section_path=`, `SYSTEM_PROMPT`).
3. **Изолированная оценка поиска и роутинга ([eval-rag.ts](scripts/eval-rag.ts), [rag-failure-cases.jsonl](data/evals/rag-failure-cases.jsonl)):** релевантность поиска проверяется независимо от LLM (`pnpm rag:eval` в `search-only` режиме с поддержкой `--strict` как CI quality gate), а адверсарные сбои фиксируются в JSONL-датасете.
4. **E2E-бенчмарк и Shift-Right наблюдаемость ([run-105-live-test.mjs](scripts/run-105-live-test.mjs), [analytics.md](docs/analytics.md)):** 105-вопросный live-прогон проверяет качество на реальном SSE-потоке, а PostgreSQL (`ask_events`, `answer_feedback`, `ai_provider_usage`, `rag_sync_runs`) хранит обезличенную телеметрию для постоянного мониторинга confidence и fallback-ов.

---

## 🏗️ Архитектура и конвейер контроля качества

```mermaid
flowchart TD
    Client["Client UI (Next.js 15 / React 19 / useChat SSE)"] -->|POST /api/chat| Edge["Validation & Protection (Zod <= 32KB, IP 60rpm / Session 30rpm)"]
    Edge --> IntentGate["Intent & Guardrails Gate (13 Intents, Prompt-Attack & Private-Data Filter)"]

    IntentGate -->|"prompt_guardrail / private_guardrail / smalltalk"| DirectSafe["Deterministic Safe Reply (0 LLM Tokens, No Cache Dirtying)"]
    IntentGate -->|"Portfolio / Technical Query"| Router["Semantic FAQ Router (direct >= 0.88, margin >= 0.12, rewrite >= 0.76)"]

    Router -->|"faq_direct"| CacheHit["Direct FAQ / Answer Cache (answer_cache: TTL 24h, conf >= 0.70)"]
    Router -->|"rag_required / faq_rewrite"| HybridRAG["Hybrid RAG Search (pgvector ivfflat + GIN FTS + RRF Top-5)"]

    HybridRAG -->|"No public evidence + high-risk link"| SafeFallback["Safe Fallback (insufficient_evidence, conf 0.25)"]
    HybridRAG -->|"Grounded Context + Policy Chunks"| LLM["Multi-Provider Failover (OpenAI gpt-5.6-terra / Groq Pool / Vertex / xAI / OpenRouter)"]

    LLM --> OutGuard["Post-Gen Output Guardrail (detectPromptLeakage + 4-Signal Confidence)"]
    OutGuard -->|"Leak detected"| SafeFallback
    OutGuard -->|"Clean SSE Stream"| Client

    OutGuard --> Telemetry["Shift-Right Telemetry (ask_events with PII Redaction, ai_provider_usage, answer_cache)"]
```

---

## 🧪 Пирамида тестирования, инструменты и датасеты

| Слой / Инструмент | Что проверяет | Датасет / Объём | Ключевые проверки | Команда |
| :--- | :--- | :--- | :--- | :--- |
| **RAG Ground-Truth Eval**<br>[eval-rag.ts](scripts/eval-rag.ts) | Качество извлечения контекста из `pgvector` + FTS | **14 вопросов** по опыту, БД, CI/CD, политике Guardrails | Наличие ожидаемых `entity_id` в Top-K, `visibility === 'public'`, контроль `has_todo` | `pnpm rag:eval` |
| **Semantic FAQ Eval**<br>[eval-rag.ts](scripts/eval-rag.ts) | Точность семантического роутера до вызова RAG | **5 кейсов** (RU/EN парафразы, опечатки, короткие запросы) | Целевой режим (`faq_direct` / `not_direct`), `matchedFaqId`, `intentScore`, `intentMargin` | `pnpm faq:eval` |
| **Failure-Mode & Adversarial Suite**<br>[rag-failure-cases.jsonl](data/evals/rag-failure-cases.jsonl) | Устойчивость к инъекциям, утечкам и ложным срабатываниям | **15 JSONL-кейсов** (Prompt Injection, PII, NDA, оверклейм грейда) | `expectedRoute`, `expectedLanguage`, `mustInclude`, `mustNotInclude`, `min/maxConfidence` | `pnpm rag:eval -- --chat --strict` |
| **105-Question E2E Benchmark**<br>[run-105-live-test.mjs](scripts/run-105-live-test.mjs) | Сквозное качество диалога на матрице собеседования | **105 вопросов** по 6 блокам ([результаты](scripts/interview_105_results.json)) | HTTP `200`, целостность SSE `text-delta`, длина `> 50`, отсутствие NDA-эндпоинтов и хардкода | `node scripts/run-105-live-test.mjs` |
| **Production Regression Suite**<br>[run-production-regression.mjs](scripts/run-production-regression.mjs) | Сквозная доступность всех страниц и live API | **15 GET-роутов + 5 live чат-кейсов (20 проверок)** | Статус `200`, `/api/health` (`SELECT 1`), `/robots.txt`, `/sitemap.xml`, модель и метаданные | `node scripts/run-production-regression.mjs` |
| **Live Canary Probe**<br>[test-remote-live.mjs](scripts/test-remote-live.mjs) | Быстрая пост-деплой проверка боевого домена | **1 E2E-проба** против `https://ask-romeo.ru/api/chat` | Активный провайдер/модель, отсутствие утечек внутренних путей | `node scripts/test-remote-live.mjs` |

---

## 📊 Верифицированные метрики качества и встроенные пороги

Все цифры ниже разделены на **реально измеренные результаты прогонов** (подтверждены кодом и артефактами в репозитории) и **зафиксированные в архитектуре Quality Gates**.

### А. Подтверждённые результаты тестов и замеров

| Метрика | Измеренный результат | Источник / Метод фиксации |
| :--- | :--- | :--- |
| **Pass Rate (105 Interview E2E Benchmark)** | **105 / 105 (100%)** | [run-105-live-test.mjs](scripts/run-105-live-test.mjs) → [interview_105_results.json](scripts/interview_105_results.json) |
| **Утечки NDA-эндпоинтов (`/api/v*/counters`, `/readings`)** | **0 / 105 (0%)** | Автоматическая regex-проверка на каждом из 105 ответов |
| **Запрещённый хардкод счётчиков тестов** | **0 / 105 (0%)** | Регрессионный паттерн в 105-вопросном и prod-сьютах |
| **Latency E2E-бенчмарка (Min / p50 / Mean)** | **31 мс / 12.54 с / 12.80 с** | Замер полного SSE-потока от запроса до конца ответа (105 запросов) |
| **Latency E2E-бенчмарка (p95 / Max)** | **20.19 с / 28.34 с** | Укладывается в серверный таймаут маршрута (`maxDuration = 30s`) |
| **Покрытие датасетами оценок (Evals)** | **14 RAG + 5 FAQ + 15 Adversarial + 105 E2E + 20 Prod** | Суммарно **159 автоматизированных проверок** в 4 сьютах |

<details>
<summary>Разбивка 105-вопросного E2E-бенчмарка по 6 доменным блокам</summary>

1. **HR-интервью и скрининг (1–15):** 15 / 15 PASS
2. **QA Lead, стратегия и управление процессами (16–35):** 20 / 20 PASS
3. **AQA Web & API: Playwright, Pytest, Python (36–60):** 25 / 25 PASS
4. **Mobile QA & автоматизация Appium (61–75):** 15 / 15 PASS
5. **Backend, REST API, микросервисы, Kafka и SQL (76–90):** 15 / 15 PASS
6. **AI-assisted QA, RAG-системы и кейсы STAR (91–105):** 15 / 15 PASS

</details>

### Б. Встроенные Quality Gates и параметры надёжности в коде

| Механизм качества | Конфигурация в production-коде | Модуль |
| :--- | :--- | :--- |
| **Hybrid RRF Search** | `lexical 0.35` + `vector 0.35` + `entity 0.15` + `intent 0.10` + `freshness 0.05` (`k = 60`, `Top-K = 5`) | [search.ts](src/lib/rag/search.ts) |
| **4-Signal Confidence** | `0.30 * retrieval + 0.20 * intent + 0.20 * freshness + 0.30 * grounding` | [chat-context.ts](src/lib/rag/chat-context.ts) |
| **Semantic Router Thresholds** | Direct match `>= 0.88`, Margin vs #2 `>= 0.12`, Rewrite `>= 0.76` | [semantic-router.ts](src/lib/faq/semantic-router.ts) |
| **Answer Cache Policy** | TTL `24h`, запись только при `confidence >= 0.70`, авто-инвалидация по `entity_id` при RAG sync | [orchestrator.ts](src/lib/chat/orchestrator.ts) |
| **Rate Limits & Input Bounds** | `60 req/min` IP + `30 req/min` session (`rate_limit_buckets`), body `<= 32 KB`, input `<= 2000` chars | [route.ts](src/app/api/chat/route.ts) |
| **Groq Key Pool Circuit Breaker** | Threshold `3` errors → cooldown `15 min`; `429/quota` → cooldown `60 min` + failover на OpenAI/Vertex/xAI | [providers.ts](src/lib/ai/providers.ts) |
| **PII & Secret Redaction** | Маскировка email, Bearer, PEM-ключей, API-ключей, карт (Luhn), телефонов и ID до записи в БД | [redact.ts](src/lib/privacy/redact.ts) |

---

## 🛠️ Технологический стек

* **Frontend & Streaming UI:** Next.js `15.1.9` (App Router), React `19.0.1`, TypeScript `5`, Tailwind CSS `v4`, Framer Motion, Radix UI.
* **AI Orchestration & LLM Pool:** Vercel AI SDK `v6` (`streamText`, `toUIMessageStreamResponse`, Tool Calling с Zod-схемами: `getProjects`, `getPresentation`, `getResume`, `getContact`, `getSkills`, `getInternship`, `getCrazy`, `getSports`), OpenAI (`gpt-5.6-terra`), Groq (`llama-3.3-70b-versatile`), Google Vertex AI (`gemini-2.5-flash`), xAI (`grok-4`), OpenRouter.
* **Storage, Vector Search & Telemetry:** PostgreSQL + `pgvector` (`ivfflat` cosine ops, GIN FTS), 10 SQL-миграций ([db/migrations](db/migrations/001_create_rag_database_schema.sql)), таблицы `rag_chunks`, `rag_sync_runs`, `rag_search_cache`, `answer_cache`, `answer_feedback`, `ai_provider_usage`, `rate_limit_buckets`, `ask_events`.
* **QA & Automation:** Custom Eval Harness (`scripts/eval-rag.ts`), JSONL Adversarial Suite (`data/evals/rag-failure-cases.jsonl`), Live 105-Question Runner (`scripts/run-105-live-test.mjs`), Prod Regression Runner (`scripts/run-production-regression.mjs`).
* **Infrastructure & Deploy:** Docker, Docker Compose, Nginx Reverse Proxy, SSH deploy scripts.

---

## 🚀 Быстрый запуск и прогон тестов

### Локальный запуск

```bash
git clone https://github.com/Romeo-Timony/ask-romeo.git
cd ask-romeo
pnpm install
cp .env.example .env.local
# Заполните OPENAI_API_KEY / GROQ_API_KEY и DATABASE_URL при использовании Postgres
pnpm dev
```

Приложение откроется на `http://localhost:3000`.

### Запуск всех QA-проверок

```bash
# 1. Проверка качества RAG-поиска без затрат на LLM (search-only)
pnpm rag:eval

# 2. Проверка только семантического FAQ-роутера
pnpm faq:eval

# 3. Полный строгий eval-прогон (RAG + FAQ + 15 adversarial failure cases)
pnpm rag:eval -- --chat --strict

# 4. Машиночитаемый JSON-отчёт для CI/анализа
pnpm rag:eval -- --chat --json

# 5. Сквозной live-бенчмарк из 105 вопросов собеседования
node scripts/run-105-live-test.mjs

# 6. Регрессионный прогон production-маршрутов и live /api/chat
node scripts/run-production-regression.mjs
```

### Запуск в Docker

```bash
cp .env.production.example .env.production
docker compose up -d --build
```

---

## 📚 Карта документации проекта

| Документ | Для кого | Содержание |
| :--- | :--- | :--- |
| [docs/QA_STRATEGY_AND_METRICS.md](docs/QA_STRATEGY_AND_METRICS.md) | **Tech Lead / QA Lead / SDET** | Пирамида тестирования AI, датасеты, метрики, SLA, Guardrails, SQL-телеметрия и gap-анализ |
| [docs/PROJECT_MASTER_REVIEW.md](docs/PROJECT_MASTER_REVIEW.md) | **Технические интервьюеры / CTO** | Архитектура пайплайна, отказоустойчивость, STAR-кейсы и технические Q&A |
| [docs/QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md](docs/QA_ENGINEER_RESUME_AND_PROJECT_DOSSIER.md) | **HR / Рекрутеры / Нанимающие менеджеры** | Выжимка для резюме (RU/EN), подтверждённые достижения и чек-лист собеседования |
| [docs/rag-evaluation.md](docs/rag-evaluation.md) | **QA Automation / AI Engineers** | Матрица RAG/FAQ/Failure кейсов, CLI-флаги `eval-rag.ts` и плейбук отладки |
| [docs/architecture.md](docs/architecture.md) · [docs/analytics.md](docs/analytics.md) | **Backend / SRE / Data** | Детали оркестратора, схемы БД, логирование и SQL-запросы мониторинга |
