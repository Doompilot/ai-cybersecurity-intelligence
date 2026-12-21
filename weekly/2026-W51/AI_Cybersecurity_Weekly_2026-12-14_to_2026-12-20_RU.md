---
period_start: 2026-12-14
period_end: 2026-12-20
created_at: 2026-12-21
language: ru
issue_type: weekly_editorial
editorial_status: research_draft_for_review
source_coverage:
  available: 8
  expected: 14
  dates: [2026-12-15, 2026-12-16, 2026-12-18, 2026-12-20]
  missing:
    2026-12-14: [RU, EN]
    2026-12-17: [RU, EN]
    2026-12-19: [RU, EN]
---
# AI & Cybersecurity Weekly — 2026-W51
14–20 декабря 2026

**Охват: 8/14 файлов (57,1%).** Прочитаны обе редакции за 15, 16, 18 и 20 декабря; за 14, 17 и 19 декабря обе отсутствуют (404). События этих дат могут присутствовать в соседних выпусках. Это частичная сводка, не исчерпывающий мониторинг. Повторно проверены ключевые публикации NCSC, Google и Mercor; остальные сведения ниже наследуют ограничения Daily.

## Главный вывод
Скорость атак становится операционным риском, а безопасность AI требует защиты всей инфраструктуры и поставщиков. Для российского рынка это также вопрос управляемости и зависимости от внешних моделей.

## 1. Наблюдаемые AI-assisted атаки
Швейцарский NCSC 16 декабря подтвердил рост уведомлений: около 40 в среднем за месяц ранее, 82 в ноябре и 101 за первые две недели декабря. Это все уведомления, не только AI-инциденты. Reuters сообщает о 29 подтвержденных AI-assisted случаях с ноября, ни один не полностью автономный. Затронуты IT, финансы, энергетика, транспорт и государственный сектор; известны утечки, но отключения, по данным центра, были превентивными. Индивидуальные векторы, потери и атрибуция не раскрыты. Рекомендация центра — критические внешние уязвимости устранять в течение 24 часов; это не универсальный нормативный SLA. Для OT необходимы компенсирующие меры и безопасное управление изменениями.
Источники: [NCSC, 16.12](https://www.admin.ch/en/newnsb/e49tO-t4z6Nk), [Reuters, 16.12](https://www.reuters.com/legal/government/swiss-cybersecurity-incidents-key-infrastructure-hit-record-second-month-running-2026-12-16/).

15 декабря The Hacker News сообщил о предполагаемой агентной эксплуатации Citrix NetScaler SVM и краже конфигураций. Первичный отчет не проверен; автономность, число жертв и ущерб неизвестны. Проверять исправления, признаки компрометации и затронутые секреты. [Источник, 15.12](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html).
Сообщения о Storm-3358 от 18 декабря остаются предварительными: историческое исследование ARTEX не подтверждает новые масштабы. [Cybersecurity News](https://cybersecuritynews.com/ai-powered-hackers-2/).
The Guardian 19 декабря приводит данные Sophos о 26 затронутых клиентах за сутки после раскрытия NemesIIS против прежнего среднего одного в день. Это выборка поставщика, не глобальная статистика и не доказательство AI в каждом случае. [Источник](https://www.theguardian.com/technology/2026/dec/19/ai-enabled-hacks-cybersecurity-firms-maxed-out).

## 2. Security of AI и цепочка поставок
Mercor 17 декабря подтвердил несанкционированную активность в части инфраструктуры и временную приостановку ряда проектов. По заявлению компании, сдерживание заняло не более суток. Начальный доступ, утечки, потери и роль AI не установлены. Прогноз руководства о десятикратном росте атак — не статистика. Проверять изоляцию проектов, права подрядчиков и договорные уведомления. [Mercor, 17.12](https://www.mercor.com/blog/update-from-mercor-december-17/).

ServiceNow: архив фиксирует раскрытие CVE-2026-138442 17 декабря и противоречивые сообщения об эксплуатации. Производитель не сообщал о доказанной эксплуатации на момент исходного выпуска; записка CSA 19 декабря не устанавливает конкретных жертв. Уязвимость платформы не равна компрометации модели или AI-assisted атаке. Проверить актуальные исправления и журналы. [ServiceNow, 17.12](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765), [CSA, 19.12](https://labs.cloudsecurityalliance.org/research/csa-research-note-servicenow-cve-2026-138442-sandbox-escape/).

Health-ISAC 15 декабря выделил риски конфигураций Claude Code и Codex; исходные технические отчеты не проверены. Тесты публичных чатботов, описанные 16 декабря, не доказывают массовую утечку. Индийское сообщение о персональных агентах с доступом к почте и финансам — сигнал Shadow AI, не инцидент. Контроль целостности, независимая авторизация, инвентаризация токенов. [Health-ISAC, 15.12](https://health-isac.org/health-isac-daily-cyber-headlines-december-15-2026/), [GBHackers, 16.12](https://gbhackers.com/ai-chatbots-under-attack/), [Industry Odisha, 20.12](https://www.industryodisha.com/technology/personal-ai-agents-emerge-as-a-new-cybersecurity-worry-for-indian-companies).

## 3. Защитный AI и исследования
Google 16 декабря представил Gemini Titanium для проверенных партнеров Fairwind Beacon. Это ограниченный доступ, не общедоступный продукт. Сообщения о более чем 100 потенциальных zero-day в двухдневном тесте не являются независимой валидацией или числом атак. Для России важны доступность, локальность и переносимость процессов. [Google, 16.12](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/).
Эксперименты Tracebit с приманками для агентов — лабораторный результат; измерять задержку и стоимость автоматизации, не обещать гарантированную защиту. [Guardian, 15.12](https://www.theguardian.com/technology/2026/dec/15/ai-cyber-attacks-distracted-video-games-study-tetris-frogger-pong).
Сообщение о теоретическом криптографическом исследовании с Codex не подтверждает взлом Bitcoin. [The Block, 16.12](https://www.theblock.co/news/ecosystems/2026-12-16-ai-generated-research-claims-new-theoretical-advance-in-breaking-cryptography-used-by-bitcoin-but-method-remains-impractical-455792).

## 4. Governance и зависимость от поставщиков
BPI 15 декабря описал договорные риски банков при работе с поставщиками моделей: прозрачность обработки, аудит, уведомления. Это рекомендации, не закон. [BPI](https://bpi.com/key-cybersecurity-and-data-protection-considerations-for-financial-institutions-contracts-with-ai-model-providers/).
Anthropic 18 декабря расширила ограничения на помощь в исследованиях предварительного обучения LLM; это политика разработчика, не регуляторное требование. Оценивать переносимость процессов и альтернативы. [Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research).
Сообщение о проекте изменений SOC 2 от 18 декабря не проверено по первичному документу; не считать действующим требованием. [TechGig](https://techgig.com/news/governance-policy/aicpa-proposes-2027-soc-2-criteria-revisions-to-incorporate-ai-checks/136836940). Изменения EU AI Act, NIST AI RMF, ISO 42001 в корпусе не установлены.

## 5. Регионы
Россия: свежих локальных подтвержденных событий нет; обвинения Великобритании по июньскому энергетическому инциденту оспариваются российской стороной, роль AI неизвестна. [Al Jazeera, 16.12](https://www.aljazeera.com/news/2026/12/16/uk-accuses-russia-of-cyberattack-on-energy-are-they-on-the-rise). Европа: наиболее надежный сигнал — Швейцария. США/Канада: Mercor, Google, ServiceNow. APAC: сообщения о Японии (быстро исчезающая инфраструктура, первичный отчет не проверен), Австралии (ограниченное число неосновных сервисов Home Affairs, ущерб и AI неизвестны), Индии (Shadow AI и спонсорский материал о SOC). [Япония, 15.12](https://agentnewsdaily.com/brief/2026-12-15), [Австралия, 20.12](https://www.aljazeera.com/news/2026/12/20/cyberattack-hits-australias-home-affairs-department). META: сообщение Globes о финансировании Irregular на $200 млн, первично не подтверждено. [15.12](https://en.globes.co.il/en/article-security-lab-irregular-linked-to-rogue-agent-breaches-raises-200m-1001567541). Африка: вторичное сообщение о портах ЮАР; SOLA/NOLA и Центральная Америка — пробелы. Отсутствие в корпусе не означает отсутствия угроз.

## 6. Kaspersky enterprise advisory
- P1: обновить threat landscape швейцарской статистикой с четким разделением всех уведомлений и AI-assisted случаев.
- P1: измерять exposure-to-remediation и detection-to-containment, готовность MDR/IR к всплескам нагрузки; патчинг не заменяет расследование.
- P1: расширить модель поверхности атаки AI на платформы, подрядчиков, конфигурации и полномочия агентов.
- P2: развивать нарратив From AI-generated insight to trusted action через проверяемые результаты, авторизацию и аудит; сравнить ограничения доступа специализированных моделей.
- P2: для России выделить переносимость, контроль данных и независимость политик исполнения; локальность не гарантирует безопасность.
Релевантны классы EDR/XDR, SIEM, MDR, IR, vulnerability management и IAM. Конкретные возможности Kaspersky не проверены. Редакционная самопроверка выполнена; независимое рецензирование и продуктовый QA необходимы.
