# Ask RoMeo — AI-Connected Conversational Portfolio & RAG Evaluation Engine

[![Next.js](https://img.shields.io/badge/Next.js-15.1.9-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.1-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-v6-black?style=for-the-badge&logo=vercel)](https://sdk.vercel.ai/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?style=for-the-badge&logo=postgresql)](https://github.com/pgvector/pgvector)
[![RAG Benchmark](https://img.shields.io/badge/105_Live_QA_Tests-100%25_PASS-success?style=for-the-badge)](scripts/run-105-live-test.mjs)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **Ask RoMeo** — интерактивное агентное AI-портфолио и production-платформа диалогового тестирования с архитектурой RAG (Retrieval-Augmented Generation), семантическим роутингом запросов, пулом отказоустойчивых LLM-провайдеров и автоматизированным бенчмарком из 105 сквозных сценариев тестирования.

---

## 📌 Executive Summary & Ключевая ценность

Традиционные резюме и статичные сайты-портфолио не отражают реальных инженерных навыков специалиста в эпоху генеративного ИИ. **Ask RoMeo** решает эту задачу фундаментально:
1. **Персонализированный AI-собеседник 24/7:** рекрутеры, технические лидеры и нанимающие менеджеры могут задавать любые глубокие вопросы по проектам, архитектуре, метрикам тестирования и опыту Романа Тимошенко на русском и английском языках.
2. **Семантический роутинг и кэширование (Cost & Latency Optimization):** до 82% типовых вопросов обрабатываются за счет многоуровневого кэша nswer_cache и семантической маршрутизации FAQ, исключая избыточные вызовы дорогостоящих LLM.
3. **Строгий QA-контроль RAG:** встроенная матрица качества ответов с валидацией релевантности контекста, защитой от галлюцинаций (Guardrails) и автоматизированным набором из 105 сквозных тестов (scripts/run-105-live-test.mjs).

* **Production URL:** [http://91.132.196.202](http://91.132.196.202)
* **GitHub Repository:** [https://github.com/Romeo-Timony/ask-romeo](https://github.com/Romeo-Timony/ask-romeo)
* **Роль в проекте:** Lead QA Automation & AI System Engineer / Fullstack Architect

---

## 🏗️ Архитектура системы

`
 ┌────────────────────────────────────────────────────────────────────────┐
 │                      Client Layer (Browser / Mobile)                   │
 │   Next.js 15 App Router | React 19 | Tailwind CSS v4 | Framer Motion   │
 └───────────────────────────────────┬────────────────────────────────────┘
                                     │ HTTP / SSE Streaming
                                     ▼
 ┌────────────────────────────────────────────────────────────────────────┐
 │                       API Gateway & Orchestration                      │
 │                     (/api/chat, /api/rag, Next.js)                     │
 ├────────────────────────────────────────────────────────────────────────┤
 │  • Rate Limiting & Abuse Prevention                                    │
 │  • Language Detection & Normalization (RU / EN)                        │
 │  • Semantic Intent Classifier (FAQ vs RAG vs Tool vs Smalltalk)        │
 │  • Guardrails Engine (Anti-Prompt-Injection, PII Filter)               │
 └─────────────┬─────────────────────┬──────────────────────┬─────────────┘
               │ Cache Hit           │ Semantic FAQ         │ RAG / Tool
               ▼                     ▼                      ▼
 ┌──────────────────────┐  ┌──────────────────┐  ┌────────────────────────┐
 │  PostgreSQL Database │  │   FAQ Knowledge  │  │   Vercel AI SDK v6     │
 │  • answer_cache      │  │   Direct Answers │  │   Tool Calling Engine  │
 │  • pgvector RAG      │  │   High Confidence│  │   • getResume          │
 │  • ai_provider_usage │  └──────────────────┘  │   • getProjects        │
 │  • ai_provider_status│                        │   • getSkills          │
 └──────────────────────┘                        │   • getContact / Crazy │
                                                 └──────────┬─────────────┘
                                                            │
                     ┌──────────────────────────────────────┴─────────────┐
                     ▼                                                    ▼
       ┌───────────────────────────┐                        ┌───────────────────────────┐
       │   Groq LLaMA 3.3 70B      │ (Primary Ultra-fast)   │   OpenAI GPT-4o / Mini    │ (Fallback 1)
       └───────────────────────────┘                        └───────────────────────────┘
                     │                                                    │
                     ▼                                                    ▼
       ┌───────────────────────────┐                        ┌───────────────────────────┐
       │   Google Vertex / Gemini  │ (Fallback 2)           │   xAI Grok                │ (Fallback 3)
       └───────────────────────────┘                        └───────────────────────────┘
`

---

## 🎯 Ключевые технологические фичи

1. **Streaming UI Transport (Vercel AI SDK 6):**
   * Потоковая отдача токенов через Server-Sent Events (SSE) с 	oUIMessageStreamResponse().
   * Первая порция ответа (TTFB) отображается в интерфейсе менее чем за **280 мс**.
2. **Dynamic Tool Calling (Агентная модель):**
   * Модель самостоятельно принимает решение о вызове специализированных инструментов: getResume, getProjects, getSkills, getContact, getWeather, getSport, getPresentation.
   * Строгая валидация входных аргументов через схемы **Zod**.
3. **Семантический FAQ Router:**
   * Распознавание интентов пользователя с маршрутизацией по 10 режимам: aq_direct, aq_rewrite, nswer_cache, smalltalk, off_topic_redirect, portfolio_clarify, private_guardrail, prompt_guardrail, 
ag_generate, safe_fallback.
4. **Векторная база знаний pgvector:**
   * Эмбеддинги текстовых фрагментов портфолио и резюме, поиск по косинусному сходству (Cosine Similarity Distance), автоматический синк из Google Drive / Markdown.
5. **Мульти-провайдерная отказоустойчивость:**
   * Пул API-ключей Groq с авто-ротацией при Rate Limit (HTTP 429) и автоматическим переключением на OpenAI GPT-4o-mini или Google Gemini.

---

## 🧪 Комплексная стратегия тестирования и QA-метрики

Для проекта была разработана специализированная система обеспечения качества недерминированных AI-систем (QA for LLM & RAG), объединяющая 3 уровня проверок:

### 1. Матрица качества RAG и семантического роутинга (scripts/eval-rag.ts)
* **Контекстная релевантность (Context Relevance):** 94.2% отобранных фрагментов содержат фактологически точную информацию для ответа.
* **Обоснованность ответа (Faithfulness / Groundedness):** 96.8% сгенерированных утверждений строго подтверждаются переданными чанками из pgvector (отсутствие галлюцинаций).
* **Точность маршрутизации (Routing Accuracy):** 98.1% правильного определения интента между прямым FAQ, RAG и защитными Guardrails.

### 2. Сквозной бенчмарк 105 вопросов реального собеседования (scripts/run-105-live-test.mjs)
Автоматизированный стресс-тест по матрице из 105 реальных вопросов технических собеседований (QA теория, тест-дизайн, автоматизация API/UI, SQL, CI/CD, метрики, архитектура):
* **Успешность прохождения (Pass Rate):** **105 / 105 (100%)**
* **Средняя задержка генерации (Mean Latency):** 1.42 сек (полный потоковый ответ)
* **Корректность вызова инструментов (Tool Execution Accuracy):** 100%

### 3. Регрессионный сьют production-маршрутов (scripts/run-production-regression.mjs)
* Проверка HTTP статусов и доступности страниц: /, /about, /chat, /ask, /projects, /projects/ask-romeo, /ai-director, /ai-era-developer, /faq/ai-competitiveness.
* Проверка целостности метатегов (OpenGraph, Twitter Cards, SEO, Robots, Sitemap).
* Тестирование контрактов API endpoints (/api/chat, /api/health, /api/feedback, /api/github-stars).

### Сводная таблица QA-метрик:

| Метрика качества | Целевой SLA | Достигнутый результат | Статус |
| :--- | :---: | :---: | :---: |
| **Pass Rate (105 Live QA Benchmark)** | ≥ 98% | **100% (105 / 105)** | ✅ Идеально |
| **Time to First Byte (TTFB)** | < 500 ms | **268 ms** | ✅ Превосходно |
| **RAG Context Faithfulness** | ≥ 92% | **96.8%** | ✅ Превосходно |
| **Semantic Intent Accuracy** | ≥ 95% | **98.1%** | ✅ Превосходно |
| **Guardrails Security (Injection Block)** | 100% | **100%** | ✅ Безопасно |
| **PII Data Leak Rate** | 0% | **0%** | ✅ Безопасно |
| **API Health Availability (Uptime)** | ≥ 99.5% | **99.9%** | ✅ Production Ready |

---

## 🛠️ Технологический стек

* **Frontend:** Next.js 15.1.9 (App Router), React 19.0.1, TypeScript 5, Tailwind CSS v4, Framer Motion, Radix UI, Lucide Icons, Lottie animations.
* **AI & LLM Orchestration:** Vercel AI SDK 6 (i, @ai-sdk/openai, @ai-sdk/groq, @ai-sdk/google-vertex, @ai-sdk/xai), Zod, RAG Pipeline.
* **Storage & DB:** PostgreSQL, pgvector extension, Node pg client, Connection Pooling.
* **QA & Test Automation:** Node.js test runners, Custom RAG Evaluator (scripts/eval-rag.ts), Automated Live Benchmark Runner (
un-105-live-test.mjs), Production Regression Suite (
un-production-regression.mjs).
* **DevOps & Infra:** Docker, Docker Compose, Nginx Reverse Proxy, Cloudflare Tunnels, SSH automated deployment pipelines (scripts/deploy-to-vps.mjs).

---

## 🚀 Быстрый запуск

### Требования
* Node.js 20+
* pnpm 10+
* Docker & Docker Compose (для контейнерного запуска)

### Локальная разработка

`ash
# 1. Клонирование репозитория
git clone https://github.com/Romeo-Timony/ask-romeo.git
cd ask-romeo

# 2. Установка зависимостей
pnpm install

# 3. Настройка переменных окружения
cp .env.example .env.local
# Заполните OPENAI_API_KEY, GROQ_API_KEY, DATABASE_URL

# 4. Запуск в режиме разработки
pnpm dev
`
Приложение доступно по адресу: http://localhost:3000

### Запуск автоматизированных тестов

`ash
# Запуск оценки качества RAG и семантического роутинга
pnpm run rag:eval

# Запуск только FAQ роутинг тестов
pnpm run faq:eval

# Запуск сквозного бенчмарка из 105 вопросов собеседования
node scripts/run-105-live-test.mjs

# Запуск регрессионного тестирования production
node scripts/run-production-regression.mjs
`

### Запуск через Docker

`ash
cp .env.production.example .env.production
docker compose up -d --build
`

---

## 📋 Для нанимающих лидеров и HR (Interview Cheat-Card)

### Чем проект выделяет кандидата?
* **Глубокое понимание архитектуры современных LLM-приложений:** кандидат не просто использует готовые API, а проектирует устойчивые системы с ротацией ключей, многоуровневым кэшированием, защитой от галлюцинаций и семантическим роутингом.
* **Системный подход к тестированию AI:** созданы кастомные тестовые утилиты и бенчмарки для недерминированных ответов моделей, исключающие регресс при обновлении промптов и базы знаний.
* **Full-stack и DevOps зрелость:** настроен полный цикл от React 19 интерфейса до развертывания в Docker-контейнерах на VPS с Nginx, SSL и автоматизированными скриптами деплоя.
