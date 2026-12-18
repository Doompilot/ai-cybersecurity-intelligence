---
date: 2026-12-18
language: ru
issue_type: daily
editorial_status: research_draft_for_review
sources_status: primary_verified_partial_coverage
---

# AI & Cybersecurity Intelligence — 18 декабря 2026

## 1. Security of AI: ServiceNow — критическая уязвимость платформы
17 декабря ServiceNow раскрыла три CVE, включая критическую CVE-2026-138442, допускающую выполнение кода без аутентификации. 18 декабря канадский центр кибербезопасности рекомендовал обновление. Производитель не обнаружил признаков вредоносной эксплуатации; заголовок The Hacker News от 18 декабря утверждает обратное. Независимое подтверждение эксплуатации не получено. Жертвы, ущерб и применение ИИ атакующими не установлены. Приоритет — проверить версии, обновить самостоятельно размещённые экземпляры, проверить журналы и аномалии доступа. Это риск платформы, а не доказанная атака на модель.
Источники: [ServiceNow, обновлено 17 декабря](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765); [Canadian Cyber Centre, 18 декабря](https://www.cyber.gc.ca/en/alerts-advisories/servicenow-security-advisory-av26-1285); [The Hacker News, 18 декабря](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html).

## 2. Цепочка поставок ИИ: Mercor
17 декабря CEO Mercor подтвердил инцидент, затронувший часть инфраструктуры поставщика услуг обучения и оценки моделей. По заявлению компании, инцидент локализован за 24 часа, отдельные проекты временно приостановлены. Reuters 17 декабря относит обнаружение к концу ноября. Вектор доступа, эксфильтрация, ущерб и использование ИИ атакующими неизвестны. Прогноз CEO о десятикратном росте атак на AI-компании — мнение, не измеренная динамика. Для покупателей важны изоляция проектов, минимизация доступа подрядчиков, договорные сроки уведомления и контроль происхождения данных.
Источники: [Mercor, 17 декабря](https://www.mercor.com/blog/update-from-mercor-december-17/); [Reuters, 17 декабря](https://www.reuters.com/legal/litigation/ai-startup-mercor-confirms-second-cyberattack-this-year-after-anthropic-pause-2026-12-17/).

## 3. AI-powered cybersecurity: Google Gemini Titanium
16 декабря Google представила специализированную модель для киберзащиты с ограниченным доступом через Fairwind Beacon. WSJ 17 декабря сообщает о более чем 100 потенциальных zero-day, выявленных за двухдневное испытание; это заявленные результаты, не независимая оценка и не число атак. Для российского рынка особенно актуальны доступность специализированных моделей, локальная инфраструктура и независимость защитных процессов от внешних сервисов. Не следует обещать эквивалентную функциональность без тестирования.
Источники: [Google, 16 декабря](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/); [WSJ, 17 декабря](https://www.wsj.com/tech/ai/google-rolls-out-new-gemini-cybersecurity-model-to-select-cyber-partners-1b5d6353).

## 4. Вредоносное применение ИИ и governance
Cybersecurity News 18 декабря сообщает о предполагаемой агентной активности Storm-3358 против финансовых систем. Первичный свежий отчёт не найден; Microsoft ранее документировала злоупотребление ARTEX (25 ноября). Новый масштаб, потери и автономность не подтверждены. Не использовать как новый подтверждённый кейс.
[Cybersecurity News, 18 декабря](https://cybersecuritynews.com/ai-powered-hackers-2/); [Microsoft, 25 ноября](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).
TechGig 18 декабря сообщает о проекте изменений критериев SOC 2 с учётом ИИ и сроке комментариев до 15 января 2027. Первичный проект не проверен; это не действующее требование. [TechGig](https://techgig.com/news/governance-policy/aicpa-proposes-2027-soc-2-criteria-revisions-to-incorporate-ai-checks/136836940).

## 5. Региональный охват и действия
США и Канада: основные проверенные материалы. Индия: отраслевой спонсорский материал от 17 декабря о переходе SOC-аналитиков к threat hunting и надзору за автоматизацией, не независимое исследование ([ETCISO](https://ciso.economictimes.indiatimes.com/news/brand-solution/if-ai-handles-the-alerts-what-should-security-analysts-be-doing/136814378)). Россия, META, Европа, остальной APAC, Африка, SOLA/NOLA и Центральная Америка: свежие локальные события недостаточно проверены. Новые изменения EU AI Act, NIST AI RMF, ISO 42001, случаи prompt injection, poisoning, MCP и Shadow AI не установлены в ограниченной выборке.
Для Kaspersky B2B: приоритеты — защита инфраструктуры ИИ наряду с моделями, контроль подрядчиков, проверяемые результаты AI-assisted vulnerability research, сочетание обновлений с расследованием компрометаций. Релевантны классы EDR/XDR, SIEM, MDR, IR и vulnerability management; конкретное покрытие продуктами не проверено. Редакционная самопроверка выполнена; независимой рецензии нет. Предыдущий выпуск не перечитан.
