# Радиф Илалтдинов

**Senior Backend / Full Stack разработчик и DevOps-инженер. Автоматизирую процессы. Внедряю ИИ.**

Python (FastAPI, Django, AsyncIO) · TypeScript (React) · PHP · PostgreSQL · Docker · GitLab CI/CD · Grafana ·
локальные LLM, RAG, мульти-агентные системы. Язык и фреймворк — под задачу: от схемы БД и интерфейса
до инфраструктуры с нуля.

Казань · удалённо, гибридно, готов к переезду · 7+ лет в коммерческой разработке, стаж подтверждён
электронной трудовой книжкой.

**[Резюме — radif.ru](https://radif.ru)** · [Демо ИИ-агента](https://radif.ru/#demo) ·
[Telegram @radif_ru](https://t.me/radif_ru) · [i@radif.ru](mailto:i@radif.ru) ·
[Habr Career](https://career.habr.com/radif-ru)

## Сейчас

- **Ведущий fullstack-разработчик (Lead Fullstack Developer)** в ЭдПалм — ООО «Центр Поддержки
  Семейного Образования», с октября 2026 года. Цифровая школа семейного и заочного образования
  ([hss.center](https://hss.center/), [edpalm.land](https://edpalm.land/)). Перевёл код,
  сервисы и интеграции от подрядчика и прежних разработчиков под контроль компании (сервисы
  подрядчика переезжали за день), развернул инфраструктуру с нуля — свой GitLab, мониторинг и
  алерты, шифрованные бэкапы, гейты CI с автооткатом — и отвечаю за информационную безопасность.
  Монорепа с правилами для ИИ-агентов стала общей базой знаний команды: агент доводит задачу до
  прода под теми же гейтами, что и человек. Подробно — [radif.ru/#job-edpalm](https://radif.ru/#job-edpalm).
- **Старший разработчик и системный аналитик** в ООО «Творческое Образование» — две штатные
  должности с 2025 года. Платформа для двух федеральных сетей школ (GRAFIKA и ArtTech): веб,
  Android, iOS и Telegram-бот на одной кодовой базе. С 2026 года отвечаю за backend, frontend,
  DevOps, QA, архитектуру и системную аналитику.
- **Магистратура НИЯУ МИФИ**, 2026–2028 — «Обработка данных и применение искусственного
  интеллекта», очная форма: все итоговые оценки — «отлично» и «зачтено»,
  [проекты открыты](https://github.com/radif-ru?tab=repositories&q=topic%3Amephi-masters-data-ai).
  Параллельно учусь на Цифровой кафедре МИФИ (программа федерального проекта «Университеты для
  поколения лидеров») — второй диплом о профессиональной переподготовке, программа «Вайб-кодинг:
  разработка приложений с помощью AI».

## Цифры, которые можно проверить

| Число           | Что                                                                                                        | Где проверить                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **889**         | unit-тестов во флагманском проекте, покрытие 88% при гейте ≥80%                                            | [tests](https://github.com/radif-ru/ai-multi-agent-system/tree/main/tests)                         |
| **7**           | автоматических гейтов качества в CI — все детерминированные, без ИИ                                        | [test.yml](https://github.com/radif-ru/ai-multi-agent-system/blob/main/.github/workflows/test.yml) |
| **≈5 000**      | студентов заведено в продакшн федеральной платформы моими скриптами загрузки и миграции                    | [radif.ru/#platform-launch](https://radif.ru/#platform-launch)                                     |
| **2**           | федеральные сети школ на одной кодовой базе                                                                | [radif.ru/#one-codebase](https://radif.ru/#one-codebase)                                           |
| **Дни**         | вместо двух недель длится итерация на моей схеме ИИ-ассистированной разработки                             | [radif.ru/#ai-process](https://radif.ru/#ai-process)                                               |
| **1 день**      | чтобы поднять с нуля свой GitLab, мониторинг и бэкапы — и столько же на каждый переезд сервисов подрядчика | [radif.ru/#edpalm-handover](https://radif.ru/#edpalm-handover)                                     |
| **Каждый день** | автоматическая проверка уязвимостей образов, зависимостей и версий языков                                  | [radif.ru/#edpalm-security](https://radif.ru/#edpalm-security)                                     |
| **~2×**         | ниже расходы на инфраструктуру после переезда в Selectel — при бэкапах в трёх площадках                    | [radif.ru/#selectel-migration](https://radif.ru/#selectel-migration)                               |
| **13**          | ИТ-компетенций подтверждено независимой оценкой Минцифры, все на продвинутом уровне                        | [radif.ru/#certificates-mincifry](https://radif.ru/#certificates-mincifry)                         |
| **0**           | обращений к облачным LLM-API: инференс, эмбеддинги, vision и дообучение — на своём железе                  | [radif.ru/#hardware](https://radif.ru/#hardware)                                                   |

## Открытые проекты

- **[ai-multi-agent-system](https://github.com/radif-ru/ai-multi-agent-system)** — флагман.
  Локальная мульти-агентная система на self-hosted LLM (Ollama): цикл thought → action →
  observation, роли Planner / Executor / Critic, 19 инструментов (почта, Яндекс.Диск, веб, OCR,
  cron-планировщик), три канала — Telegram, MAX и консоль — на одном доменном контракте,
  RAG-память на sqlite-vec, vision и голос. 15 спринтов с Definition of Ready / Done,
  observability в self-hosted GlitchTip. [Скриншоты живых сессий](https://radif.ru/#demo).
- **[local-rag-mcp](https://github.com/radif-ru/local-rag-mcp)** — локальная база знаний на RAG
  и MCP: гибридный поиск BM25 + векторный со слиянием RRF, cross-encoder reranker, FAISS, ответы
  локальной LLM через Ollama.
- **[fine-tuning](https://github.com/radif-ru/fine-tuning)** — дообучение LLM методом LoRA (PEFT)
  на моделях из HuggingFace Hub.
- **[www](https://github.com/radif-ru/www)** — исходный код radif.ru: без фреймворков и сборки,
  0 рантайм-зависимостей, Docker + Nginx на своём VPS, строгий CSP, 8 проверок в CI, включая поиск
  секретов gitleaks по всей истории.

Ранние проекты — в основном 2021 года и раньше: Django, DRF + React, PyQt, data mining, свой
веб-фреймворк — лежат в [списке репозиториев](https://github.com/radif-ru?tab=repositories);
часть демо до сих пор работает на моём VPS.

## Как я работаю

- **Детерминированное — скриптом, а не ИИ.** Линтеры, тесты, контроль покрытия, синхронность
  документации и деплойные проверки — гейты в CI и один `preflight` до коммита. ИИ остаётся там,
  где нужно суждение.
- **ИИ-агенты ускоряют рутину, но не решают за инженера.** Один свод правил `AGENTS.md` для
  Cursor, Windsurf, Devin, Claude Code, GitHub Copilot и JetBrains AI; архитектура, ревью и
  финальные решения — за мной. Агент сам доводит задачу до прода — ветка, MR, CI, выкат, проверка,
  журнал — под теми же гейтами, что и человек; по этим правилам, кроме меня, работают и другие
  разработчики, и специалисты без опыта профессиональной разработки.
- **Проверяю результат, а не намерение.** После деплоя скрипт сверяет статусы всех джобов
  пайплайна и доступность стендов: «задеплоил» не означает «надеюсь, доехало».
- **Разбираюсь, как устроено под капотом.** С фреймворками читаю исходники, а часть инструментов
  писал сам: свой веб-фреймворк, клиент-сервер на голых сокетах.

## Рабочий проект «Творческого Образования» — масштаб без деталей под NDA

45+ таблиц PostgreSQL · ~100 версионных миграций · 140+ REST-эндпоинтов · 35+ тыс. строк бэкенда ·
110+ тыс. строк фронтенда · 9 ролей пользователей · гейт покрытия нового кода ≥90 %, сквозные
сценарии на Playwright · GitLab CI: у бэкенда 9 стадий и 22 джоба, у
фронтенда 8 стадий и 20 джобов, по три контура — тестовый стенд и два прода. Подробно —
[radif.ru/#job-creative](https://radif.ru/#job-creative).

## Стек

- **Backend:** Python, PHP, FastAPI, Django, Django REST framework, AsyncIO, SQLAlchemy 2.0 async,
  asyncpg, Alembic, Pydantic, Celery, Socket.IO, WebSocket, REST, GraphQL
- **Frontend:** TypeScript, JavaScript, React, Vue.js, Vite, Feature-Sliced Design, Effector,
  Vitest, Playwright, Storybook
- **Данные и брокеры:** PostgreSQL, Redis, SQLite, MySQL, MongoDB, RabbitMQ, MQTT
- **DevOps:** Linux, Docker, Docker Compose, Nginx, Caddy, GitLab CE и CI/CD, GitHub Actions,
  Grafana, Loki, VictoriaMetrics, Zabbix, restic, Let's Encrypt, автооткат и выкат без простоя
- **Безопасность:** аудит кода и инфраструктуры, разбор инцидентов, защита персональных данных
  (152-ФЗ), ежедневная проверка уязвимостей (Trivy, OSV), поиск секретов (gitleaks)
- **ИИ:** Ollama, мульти-агентные системы, RAG, sqlite-vec, FAISS, MCP, LoRA fine-tuning,
  Tesseract OCR, faster-whisper, vision-модели

<details>
<summary>In English</summary>

Senior Backend / Full Stack and DevOps engineer, 7+ years in commercial development (edtech,
fintech, vending, telephony). Since October 2026 — Lead Fullstack Developer at EdPalm (online
school for family education): moved the company's code, services and integrations from a
contractor and former developers under company control (each contractor service moved within a
day), built the infrastructure from
scratch (GitLab, monitoring and alerting, encrypted backups, CI gates with auto-rollback), and own
information security. Python (FastAPI, Django, AsyncIO), TypeScript (React), PostgreSQL, Docker,
GitLab CI/CD. I build local-first AI: multi-agent systems on self-hosted LLMs, RAG, MCP,
fine-tuning. Master's student at MEPhI (data processing and AI, 2026–2028). Full resume in
Russian: [radif.ru](https://radif.ru).

</details>
