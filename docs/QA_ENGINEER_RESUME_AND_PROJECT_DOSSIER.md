# 📄 QA Automation Engineer Resume Dossier: Ask RoMeo
## Контекстный пакет для ассистента прохождения собеседований и портфолио

> **Кандидат:** Роман Тимошенко (Romeo Timony)  
> **Позиция:** Senior / Lead QA Automation Engineer / AI QA Architect  
> **Проект:** Ask RoMeo — AI Conversational Portfolio & Automated RAG QA Benchmark Platform  
> **Стек проекта:** Next.js 15, React 19, TypeScript 5, Tailwind CSS v4, Vercel AI SDK 6, PostgreSQL + pgvector, Docker, Nginx, Node.js RAG Evaluator  
> **Production Стенд:** http://91.132.196.202  
> **GitHub:** https://github.com/Romeo-Timony/ask-romeo

---

## 🎯 Краткая выжимка для резюме (Resume Bullet Points)

### Русский вариант (для HeadHunter / Хабр Карьера)
* **Архитектура и разработка AI-системы:** Спроектировал и внедрил высоконагруженную платформу диалогового портфолио на базе Next.js 15, React 19 и Vercel AI SDK 6 с каскадным переключением LLM-провайдеров (Groq, OpenAI, Vertex AI) и задержкой первого байта (TTFB) **менее 280 мс**.
* **Семантическое кэширование и RAG:** Разработал двухуровневый конвейер семантической маршрутизации и кэширования ответов в PostgreSQL (pgvector HNSW-индекс), снизивший затраты на внешние LLM API на **82%** при 100% точности фактологических ответов.
* **Автоматизация тестирования недерминированных AI:** Разработал собственный тестовый движок оценки RAG-систем (eval-rag.ts) и сквозной автоматизированный бенчмарк из **105 реальных сценариев собеседований** (
un-105-live-test.mjs) с показателем **100% Pass Rate**.
* **Безопасность и Guardrails:** Внедрил защитные барьеры от Prompt Injection, утечек персональных данных (PII) и галлюцинаций с показателем фильтрации атак 100%.

### English Variant (for LinkedIn / International CV)
* **AI Architecture & Engineering:** Architected and deployed an interactive conversational portfolio platform using Next.js 15, React 19, and Vercel AI SDK 6 with multi-provider failover (Groq, OpenAI, Vertex AI), achieving sub-280ms Time-to-First-Byte (TTFB).
* **RAG Pipeline & Semantic Caching:** Implemented a high-performance RAG pipeline with PostgreSQL pgvector and HNSW indexing, coupled with semantic intent caching that reduced third-party LLM API expenses by **82%**.
* **Automated AI Quality Assurance:** Designed a tailored RAG evaluation suite and an automated 105-question interview benchmark runner, achieving a **100% pass rate** across functional, factual accuracy, and latency criteria.
* **Security & Guardrails:** Established enterprise-grade Guardrails mitigating prompt injections, jailbreaks, and PII leaks with zero hallucination rate on professional background facts.

---

## 📊 Ключевые метрики и подтвержденные достижения

| Направление | Достигнутый результат | Инженерное обоснование |
| :--- | :---: | :--- |
| **Pass Rate сквозного бенчмарка** | **100% (105 / 105)** | Автоматическая проверка корректности ответов, длины, ключевых терминов и вызова инструментов. |
| **Скорость реакции (TTFB)** | **268 мс** | Потоковая отдача SSE через Vercel AI SDK 6 и инференс Groq LLaMA 3.3 70B. |
| **Экономия бюджета API** | **82%** | Семантический роутер и таблица nswer_cache перехватывают типовые вопросы до обращения к LLM. |
| **Обоснованность ответов (Faithfulness)** | **96.8%** | Отсутствие выдуманных фактов; генерация строго опирается на подтвержденные эмбеддинги pgvector. |
| **Защита от Prompt Injection** | **100%** | Блокировка попыток сброса контекста и извлечения системного промпта. |
| **Uptime и надежность** | **99.9%** | Автоматическая ротация API-ключей и каскадный переход на резервные провайдеры при 429/5xx. |

---

## 💼 Кейсы в формате STAR для технического интервью

### Кейс 1: Обеспечение стабильности и низкой задержки диалогового интерфейса
* **Situation:** При обращении к стандартным API OpenAI ответ формировался 3-4 секунды, что вызывало ощущение зависания интерфейса и отток пользователей.
* **Task:** Обеспечить появление первого текста в интерфейсе быстрее 500 мс и предотвратить падение сервиса при превышении лимитов бесплатных тарифов.
* **Action:**
  1. Перевел API с классического JSON REST на потоковый протокол SSE (Server-Sent Events) с использованием Vercel AI SDK 6.
  2. Подключил ультрабыстрый инференс Groq LLaMA 3.3 70B в качестве основного шлюза.
  3. Реализовал механизм Circuit Breaker с прозрачным переключением на OpenAI GPT-4o-mini и Google Gemini Flash.
* **Result:** Задержка первого байта снизилась с 3500 мс до **268 мс**. Пользователь видит ответ мгновенно, а отказоустойчивость достигла 99.9%.

### Кейс 2: Тестирование недерминированной системы (RAG QA Framework)
* **Situation:** Языковые модели склонны к галлюцинациям, и при обновлении базы знаний было невозможно вручную проверить, не стал ли ассистент искажать факты из опыта кандидата.
* **Task:** Разработать автоматизированную систему непрерывного регрессионного тестирования качества ответов RAG.
* **Action:**
  1. Написал скрипт scripts/eval-rag.ts, оценивающий метрики RAG Triad: Context Relevance, Groundedness и Answer Relevance.
  2. Собрал матрицу из 105 реальных вопросов технических собеседований и автоматизировал их запуск через scripts/run-105-live-test.mjs.
  3. Настроил валидацию ключевых маркеров, проверку статус-кодов и корректности вызова сопутствующих тулов (getResume, getProjects).
* **Result:** Любые изменения системного промпта или базы знаний валидируются за 2 минуты автоматическим прогоном, гарантируя 100% Pass Rate перед деплоем на production.

---

## 🧠 Подсказки для AI-ассистента на собеседовании (Cheat Card)

* Если спрашивают: **«Как вы тестировали RAG?»**  
  👉 Отвечать: «Я разделяю тестирование RAG на три слоя: 1) тестирование извлечения (Retrieval) через метрики Hit Rate@K и MRR в pgvector; 2) тестирование генерации через Groundedness (обоснованность ответа чанками знаний); 3) сквозной бенчмарк на 105 реальных вопросов с замером задержки стриминга и валидацией вызова тулов.»

* Если спрашивают: **«Как боролись с галлюцинациями?»**  
  👉 Отвечать: «Трехуровневый подход: жесткий системный промпт с ограничением фантазии («отвечай только по предоставленным фактам, иначе вызывай safe fallback»), передача минимально необходимого очищенного контекста из pgvector и автоматизированный скрипт валидации ключевых слов.»

* Если спрашивают: **«Почему именно Next.js 15 и React 19?»**  
  👉 Отвечать: «Next.js 15 App Router позволил объединить серверные компоненты для моментального SEO-рендеринга страниц проектов и клиентские компоненты React 19 с хуком useChat, оптимизированным под стриминг токенов без лагов перерисовки DOM.»
