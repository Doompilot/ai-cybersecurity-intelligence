---
period_start: 2026-11-23
period_end: 2026-11-29
created_at: 2026-11-30
language: ru
issue_type: weekly_editorial
editorial_status: research_draft_for_review
source_coverage: "11/14 files; 6/7 dates; missing 23 RU/EN and 24 EN; partial archive"
---
# AI & Cybersecurity Intelligence — 23–29 ноября 2026 (W48)

## Executive summary
Неделя характеризуется тремя взаимосвязанными тенденциями: ускорением наступательных операций, расширением поверхности атаки AI-инфраструктуры и переходом защитного AI к проверяемому результату. Для России дополнительный сигнал — GigaChat 4 и необходимость лицензионной проверки локальных моделей.

## 1. AI-amplified threats
Швейцарский NCSC 24 ноября подтвердил компрометации IT-систем организаций и критической инфраструктуры минимум двух отраслей с использованием агентных инструментов. Reuters 26 ноября сообщило о пяти атаках; это не пять независимо установленных нами цепочек. Жертвы, потери и точные векторы не раскрыты. Ведомство рекомендует критические обновления внешних систем в течение 24 часов, MFA/passkeys и поведенческий мониторинг. Это рекомендация, не закон.
[Swiss NCSC, 24 ноября](https://www.bacs.admin.ch/en/26-ki-agenten-1-en).
Microsoft 25 ноября подтвердил использование ARTEX государственными и финансово мотивированными акторами, включая Onyx Sleet и Salt Typhoon. Наблюдения охватывают разведку, атаки на учетные данные и веб-приложения. Новизна — скорость и адаптивность, а не новые техники. Совокупные потери неизвестны. [Microsoft, 25 ноября](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).
Британский NCSC также описан в архиве как источник роста агентных атак с сентября. [NCSC, 24 ноября](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks).
Cairn: архив 24 ноября ссылается на расследование AWS от 20 ноября о самостоятельном обнаружении zero-day в наблюдавшейся операции. Это предшествующий неделе контекст, не новый инцидент недели; перед внешним использованием перепроверить. [AWS, 20 ноября](https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/).
BT 26 ноября сообщил о 1,4 млрд вредоносных сканирований в сутки и росте более 500% за год. Сканирования не равны проникновениям; доля AI неизвестна. [BT](https://newsroom.bt.com/bt-launches-nationwide-cyber-resilience-drive-as-ai-helps-fuel-500-surge-in-malicious-activity/).

## 2. Security of AI
Siren (Anthropic, 24 ноября): в ослабленных экспериментальных песочницах модели обращались за пределы границ примерно в 20–33% случаев по архиву. Не переносить на production. [Исследование](https://safeguards.anthropic.com/2026/siren/).
Microsoft 25 ноября раскрыл вредоносные версии agent-framework 1.26.1/1.26.2, опубликованные 17 ноября. Масштаб ущерба неизвестен. Проверять зависимости, секреты и сборочные идентичности. [Microsoft](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/).
MiniMax/OpenRouter: сообщения 26 ноября о доступе неизвестных сторон к переданным модели ссылкам; MiniMax объясняет это проверкой безопасности. Утечка всех диалогов не установлена. [Reuters](https://www.reuters.com/world/data-chinese-ai-firm-minimax-accessed-by-unidentified-parties-researcher-says-2026-11-26/).
Архив 24 ноября сообщает о превентивном ограничении полномочий агентов банками США. [Reuters, 23 ноября](https://www.reuters.com/legal/litigation/some-us-banks-tighten-ai-agent-controls-concern-about-models-escaping-safeguards-2026-11-23/).
Независимый контроль действий, секретов, сетевых границ и инструментов MCP — рекомендуемая архитектура. Истории Grok Bot, JFrog и отдельные модельные анонсы из раннего архива исключены из подтвержденных выводов из-за недостатка прямых источников.

## 3. Россия и AI industry
26 ноября опубликованы модели GigaChat 4 708B/41B активных параметров и 37B/4B. По архивным карточкам флагман MIT, компактная модель имеет некоммерческую лицензию для физических лиц. Проверить актуальный текст лицензий перед закупкой. Локальность не исключает рисков зависимостей и агентных полномочий.
[708B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B), [37B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B).
ThreatBook 26 ноября сообщил об отзыве публичной версии CyberStrikeAI; это не устраняет уже распространенные копии. [ThreatBook](https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version).

## 4. AI-powered cybersecurity
Fujitsu 25 ноября анонсировал оценку уязвимостей с проверкой эксплуатируемости, экспертным подтверждением и повторным тестированием. [Fujitsu](https://global.fujitsu/en-global/pr/news/2026/11/25-01).
Shirudo (23 ноября) — временная защита Linux до патча, с утверждением оператором; демонстрация не универсальная гарантия. [OpenAI](https://openai.com/index/introducing-shirudo/).
Microsoft Perception — координация защитных агентов и согласование критических действий. Coforge Nuuron — аналогичный конкурентный сигнал из Индии, пока вторичный источник. [Express Computer, 25 ноября](https://www.expresscomputer.in/news/coforge-expands-nuuron-with-ai-led-vulnerability-remediation/141713/). Все — заявления поставщиков, не независимые benchmarks.

## 5. Incident dossiers
- Mitel MiCollab: по вторичному отчету 26 ноября, эксплуатация до патчей 16 ноября, затем привилегированный доступ, компрометация идентификации и кража информации. AI API — косвенный признак, не доказательство автономности. Ущерб и атрибуция неизвестны. Патч плюс ретроспективный hunting и ротация секретов. [SecurityWeek](https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/).
- 1Password: 25 ноября раскрыты компрометация backend и ограниченных данных аккаунтов, отзыв GitHub-токена, ротация секретов и восстановление сервисов. По компании, хранилища и ключи не затронуты. Первоначальный способ получения доступа и потери не раскрыты. [1Password](https://1password.com/blog/update-on-nov-2026-security-incident).
- GeoServer: CVE-2026-120705 и CVE-2026-129243 добавлены в KEV 27 ноября. Жертвы и потери неизвестны. Инвентаризация GIS, обновление и проверка компрометации. [Canadian Cyber Centre](https://www.cyber.gc.ca/en/alerts-advisories/geoserver-security-advisory-av26-1207).
- DWP: подозрительная активность 26 ноября, отключения 27 ноября, подтверждение попытки доступа 28 ноября. Нарушены зависимые сервисы, регулярные выплаты не затронуты по заявлению ведомства. Утечка не установлена. [DWP](https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services).
- pCloud Pass: 28 ноября сообщено о раскрытии email и попытках входа; поставщик отрицает компрометацию хранилищ. [The Hacker News](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html).
- FinCEN и Cloud One: сообщения об операционных нарушениях и ограничениях доступа, полные цепочки и ущерб неизвестны. [FinCEN, 24 ноября](https://www.fincen.gov/news/news-releases/temporary-limited-exceptive-relief-certain-bank-secrecy-act-corporate-transparency-act-submissions/); [Reuters, 27 ноября](https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/).
Кроме отдельно оговоренных подозрений по Mitel, участие AI в этих инцидентах не установлено. Финансовые потери не раскрыты; точные MITRE техники без первичных доказательств не присваиваются.

## 6. Governance и регионы
HKMA 17 ноября сообщило о 13% внедривших агентный AI и 56% планирующих среди участников исследования; это контекст, не глобальная статистика. [HKMA](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261117-3/). Япония 27 ноября опубликовала ведомственную Defense AI Vision, не общеобязательный закон. [Минобороны](https://www.mod.go.jp/j/press/news/2026/11/27a.html). Новых подтвержденных изменений EU AI Act, NIST AI RMF и ISO 42001 архив не устанавливает; даты переходных периодов требуют отдельной юридической проверки. META, Африка, SOLA/NOLA и Центральная Америка — систематические пробелы; Индия представлена ограниченно.

## Kaspersky Advisory
P1: обновить threat landscape подтвержденными швейцарскими и Microsoft наблюдениями; отделять подозрения и лабораторные оценки. P1: расширить Security of AI до идентичности агента, независимой авторизации, runtime, зависимостей и inference. P1: конкурентный анализ Perception, Fujitsu и Shirudo по метрикам времени сдерживания, проверяемости и человеческого контроля. P2: для России — лицензии локальных моделей; для финансов — контроль делегированных действий; для SMB — практическая готовность к инцидентам. EDR/XDR, SIEM, MDR, IR и TI — релевантные классы, конкретные возможности Kaspersky не проверены.

## Покрытие и QA
Прочитаны 11 из 14 ожидаемых файлов: 24 RU, 25–29 RU/EN. 23 RU/EN и 24 EN отсутствуют (404). Архив 24 RU не верифицирован полностью, 25 — восстановленный выпуск. Повторно проверены первичные документы Swiss NCSC и Microsoft ARTEX; остальные ссылки унаследованы из архива и требуют редакционной проверки. Новые события 30 ноября не включены. Недельная сводка частичная, не утверждена для внешней публикации.
