# CompTIA Security+ (SY0-701) — флагманский конспект

> **Security+** — базовый вендор-нейтральный сертификат CompTIA по кибербезопасности. Проверяет не узкую технику, а **широту**: термины, контроли, архитектуру, операции, риск и комплаенс. Ценен как «входной билет» в HR-фильтры (в т.ч. DoD 8140 в США) и как общий словарь с заказчиком.

> **Формат SY0-701 (по данным CompTIA):** до **90 вопросов**, **90 минут**, проходной **750 из 100–900**. Вопросы — multiple choice + **PBQ** (performance-based: перетащи, настрой правило, разбери лог). Рекомендуемый опыт: Network+ и ~2 года в администрировании/безопасности (рекомендация, не требование).

> ⚠️ **Важно на декабрь 2026:** 17.11.2026 вышла новая версия **SY0-801 (V8)**. **SY0-701 на английском снимается 11.06.2027** (японский/португальский/испанский/тайский — 13.08.2027). Сертификат один и тот же — Security+. Эти материалы под 701, поэтому план ниже рассчитан на сдачу **701 до конца мая 2027** с запасом. См. [§8 701 vs 801](#8-sy0-701-vs-sy0-801-что-выбрать).

> Конспект построен по **5 официальным доменам SY0-701** (формулировки пересказаны своими словами) и сведён с 16 разделами курса. Практика — в [лабах](../labs/secplus-labs.md), график — в [плане подготовки](../labs/secplus-study-plan.md).

---

## Карта: домены экзамена → разделы курса → конспект

| Домен SY0-701 | Вес | Разделы курса | Здесь |
|---|---|---|---|
| 1. General Security Concepts | **12 %** | 1, 3 (крипто), 14.5 (change mgmt) | [§1](#1-general-security-concepts-12) |
| 2. Threats, Vulnerabilities & Mitigations | **22 %** | 2, 8.4–8.5, 13 | [§2](#2-threats-vulnerabilities--mitigations-22) |
| 3. Security Architecture | **18 %** | 5, 6, 7 | [§3](#3-security-architecture-18) |
| 4. Security Operations | **28 %** | 4 (IAM), 8, 9, 10, 11, 12, 14.7 | [§4](#4-security-operations-28) |
| 5. Security Program Management & Oversight | **20 %** | 14, 15, 16 | [§5](#5-security-program-management--oversight-20) |

**Вывод из весов:** домены 4 + 5 = почти половина экзамена. Операции (IAM, уязвимости, мониторинг, IR) и governance/риск — главный объём. Крипто и «концепции» — 12 %, но их термины всплывают во всех доменах.

---

## 0. Главная ментальная модель

Security+ — экзамен на **выбор лучшего контроля под ситуацию**. Почти каждый вопрос — это «вот сценарий, что сделать **первым / лучше всего / наиболее эффективно**». Три правила, которые решают половину спорных вопросов:

1. **Читай квалификатор.** «BEST», «FIRST», «MOST likely», «LEAST» — меняют правильный ответ. Технически верных вариантов часто два; верный — тот, что отвечает именно на квалификатор.
2. **Процесс важнее инструмента.** Если вопрос про IR — ответ почти всегда «следующий шаг процесса», а не «купить EDR». Если про риск — «провести BIA / анализ», а не «поставить файрвол».
3. **Административное > техническое в governance-вопросах.** Политика, обучение, согласование с владельцем — часто правильнее, чем технический фикс.

**Триады:** **CIA** (Confidentiality, Integrity, Availability) — что защищаем. **DAD** (Disclosure, Alteration, Denial) — что делает атакующий (зеркало CIA). Плюс **non-repudiation** (нельзя отказаться от действия — цифровая подпись) и **AAA** (Authentication, Authorization, Accounting).

**Твой OT-угол:** в 701 есть ICS/SCADA, RTOS и embedded (домены 3–4). В 801 их **убрали**. Это аргумент сдавать именно 701 — он ближе к твоей специализации и к разговору с заводом.

---

## 1. General Security Concepts (12 %)

### 1.1 Категории и типы контролей (спрашивают всегда)

Две независимые оси. Любой контроль = категория × тип.

| Категория (кто/чем реализован) | Примеры |
|---|---|
| **Technical** (logical) | файрвол, шифрование, MFA, EDR |
| **Managerial** (administrative) | политики, оценка риска, процедуры найма |
| **Operational** (выполняют люди) | охрана, обучение, обработка инцидента |
| **Physical** | замки, ограждение, турникеты, камеры |

| Тип (что делает) | Смысл | Пример |
|---|---|---|
| **Preventive** | не даёт случиться | ACL, замок, MFA |
| **Deterrent** | отпугивает | табличка «ведётся видеонаблюдение», освещение |
| **Detective** | обнаруживает | IDS, логи, камера с записью |
| **Corrective** | исправляет после | восстановление из бэкапа, патч, перезапуск сервиса |
| **Compensating** | замена, когда основной нельзя | изоляция legacy-PLC вместо патча |
| **Directive** | предписывает поведение | политика, AUP, инструкция |

**Ловушка:** камера = **detective** (а для злоумышленника, который её видит, — ещё и deterrent). Вопрос решает формулировка сценария. Compensating — почти всегда про «нельзя применить основной контроль» (legacy, OT, стоимость).

### 1.2 Фреймворки и gap analysis

- **NIST CSF** — функции **Identify → Protect → Detect → Respond → Recover** (в CSF 2.0 добавлена **Govern** над ними).
- **Gap analysis** — сравнение «как есть» с целевым фреймворком/контролями → список разрывов → план. Это первый шаг программы безопасности.
- Роли: CISO/CSO, security manager, analyst, **owner** (отвечает за актив), **custodian** (технически обслуживает).

### 1.3 Zero Trust

«Никогда не доверяй, всегда проверяй» — доверие не даётся по сетевому положению.

- **Control plane** (решает): **adaptive identity** (контекст: место, устройство, поведение), **threat scope reduction** (минимум доступа), **policy-driven access control**, **Policy Engine** (решает) + **Policy Administrator** (исполняет решение, выдаёт токен).
- **Data plane** (пропускает): **subject/system** (кто запрашивает), **Policy Enforcement Point (PEP)** (шлюз), **implicit trust zones** (зоны, где проверка уже пройдена).

### 1.4 Физбезопасность и deception

- Физика: bollards, ограждение, **access control vestibule** (шлюз-«мантрап»), охрана, бейджи, освещение, датчики (инфракрасные, давления, микроволновые, ультразвуковые), видео.
- **Deception:** **honeypot** (ложный хост), **honeynet** (сеть ловушек), **honeyfile** (файл-приманка), **honeytoken** (фальшивые данные/креды — срабатывание = утечка или проникновение).

### 1.5 Change management (часто в PBQ и сценариях)

- Бизнес-процесс: **approval process**, **ownership**, **stakeholders**, **impact analysis**, **test results**, **backout plan** (как откатить), **maintenance window**, **SOP**.
- Технические последствия: allow/deny lists, restricted activities, **downtime**, **service/application restart**, **legacy applications**, **dependencies**.
- Документация и **version control** — обязательно обновлять схемы, политики, процедуры после изменения.

### 1.6 Криптография — ядро

**Симметричное vs асимметричное**

| | Симметричное | Асимметричное |
|---|---|---|
| Ключи | один общий | пара: публичный + приватный |
| Скорость | быстро | медленно |
| Применение | шифрование объёмов данных | обмен ключами, подписи |
| Примеры | **AES**, ChaCha20 (устаревшие: DES, 3DES, RC4) | **RSA**, **ECC**, Diffie-Hellman |

На практике — **гибрид**: асимметрия согласует сессионный ключ (DH/ECDHE), дальше всё шифруется симметрично (TLS так и работает).

**Что каким ключом**
- Зашифровать **для** Боба → **публичным ключом Боба** (расшифрует только его приватный).
- **Подписать** → **своим приватным**; проверяют твоим публичным. Подпись = хеш сообщения, зашифрованный приватным ключом → целостность + аутентичность + non-repudiation.

**Хеширование:** односторонняя функция фиксированной длины. **SHA-256/SHA-3** — норма; **MD5, SHA-1** — сломаны (коллизии). Для паролей — **соль** (уникальная случайная добавка против rainbow tables) и **key stretching** (PBKDF2, bcrypt, scrypt, Argon2 — делают перебор дорогим).

**Режимы и прочее:** блочные режимы (ECB — не использовать, видны паттерны; CBC; **GCM** — шифрование + аутентификация), **perfect forward secrecy** (эфемерные ключи DHE/ECDHE — компрометация ключа сервера не раскрывает старые сессии), длина ключа, **downgrade-атаки**.

**Обфускация данных:** **steganography** (прячет в картинке/файле), **tokenization** (замена значения токеном, оригинал в хранилище — карты), **data masking** (частичное скрытие `****1234`).

**Аппаратные корни доверия:** **TPM** (чип в устройстве: ключи, измерение загрузки, BitLocker), **HSM** (выделенное устройство для ключей CA/банков), **KMS** (облачное управление ключами), **secure enclave** (изолированная область процессора).

**Blockchain / open public ledger** — распределённый неизменяемый реестр (целостность через цепочку хешей).

### 1.7 PKI и сертификаты

- **CA** выпускает сертификаты; **RA** проверяет личность заявителя; **CSR** — запрос с публичным ключом; **root of trust** — корневой CA.
- Отзыв: **CRL** (список, скачивается периодически) vs **OCSP** (онлайн-запрос статуса; **OCSP stapling** — сервер прикладывает ответ сам).
- Типы: **wildcard** (`*.example.com`), **SAN** (несколько имён), self-signed (без доверенного CA — внутренние/тесты), third-party (публичный CA).
- **Key escrow** — хранение копии ключа у третьей стороны для восстановления. **Certificate pinning** — приложение доверяет только конкретному сертификату/ключу.

---

## 2. Threats, Vulnerabilities & Mitigations (22 %)

### 2.1 Субъекты угроз

| Субъект | Мотив | Ресурсы/уровень |
|---|---|---|
| **Nation-state** (APT) | шпионаж, саботаж, война | максимальные, долго и скрытно |
| **Organized crime** | деньги (ransomware, фрод) | высокие |
| **Hacktivist** | идеология, протест | средние |
| **Insider** | месть, деньги, ошибка | доступ изнутри — главная опасность |
| **Unskilled attacker** | любопытство, слава | низкие, готовые инструменты |
| **Shadow IT** | «удобство» | неучтённые системы сотрудников |

Атрибуты: **internal/external**, **resources/funding**, **sophistication**. Мотивы: data exfiltration, espionage, service disruption, blackmail, financial gain, philosophical/political, ethical, revenge, disruption/chaos, war.

### 2.2 Векторы и поверхность атаки

- **Message-based:** email, SMS, IM. **Image-based, file-based, voice call**, **removable devices** (USB).
- **Vulnerable software** (client-based vs agentless), **unsupported systems** (EOL), **unsecure networks** (wireless, wired, Bluetooth), **open service ports**, **default credentials**.
- **Supply chain:** MSP, vendors, suppliers — компрометация через доверенного поставщика.
- Поверхность по уровням OSI: L1/2 — физический/беспроводной доступ к сегменту; L3 — получить адрес (в т.ч. спуфинг) и достучаться в другие зоны; L4/7 — порты и сервисы. На каждом уровне свои контроли → **defense in depth**.
- Типовые слабости сети: **single point of failure**, сложные зависимости, доступность в ущерб C и I, нет документации, ставка только на периметр.

### 2.3 Социальная инженерия

**Phishing** (email), **vishing** (голос), **smishing** (SMS), **spear phishing** (таргет), **whaling** (топ-менеджмент), **BEC** (компрометация деловой переписки — «директор просит перевести деньги»), **pretexting** (легенда), **impersonation**, **watering hole** (заражение сайта, который посещает жертва), **typosquatting** / brand impersonation, **misinformation/disinformation**. Принципы влияния: authority, urgency, scarcity, social proof, familiarity, intimidation, trust.

### 2.4 Классы уязвимостей

- **Приложения:** memory injection, **buffer overflow**, **race condition** (**TOC/TOU** — проверили одно состояние, использовали уже другое), malicious update.
- **Web:** **SQLi**, **XSS** (stored/reflected/DOM), **CSRF**, directory traversal, SSRF.
- **ОС, hardware** (firmware, **end-of-life**, **legacy**), **virtualization** (**VM escape**, resource reuse), **cloud** (misconfiguration — открытые бакеты), **supply chain** (software provider, hardware, service provider), **cryptographic** (слабые алгоритмы), **misconfiguration**, **mobile** (**sideloading**, **jailbreaking/rooting**), **zero-day**.
- Перегрузки и память: overflow, **resource exhaustion**, **memory leak** (приложение не отдаёт память → деградация/падение).

### 2.5 Индикаторы вредоносной активности

**Малварь**

| Тип | Ключевой признак |
|---|---|
| **Virus** | нужен носитель и действие пользователя |
| **Worm** | самораспространяется по сети без пользователя |
| **Trojan** | маскируется под легитимное ПО; **RAT** — удалённый доступ |
| **Ransomware** | шифрует и требует выкуп (часто + кража = double extortion) |
| **Rootkit** | прячется на уровне ядра/загрузки, скрывает себя и процессы |
| **Spyware / keylogger** | сбор действий/ввода |
| **Logic bomb** | срабатывает по условию/дате |
| **Fileless** | живёт в памяти/реестре, использует легитимные инструменты (PowerShell, WMI — «living off the land») |
| **Bloatware** | предустановленный мусор, расширяет поверхность |

**Сетевые атаки:** **DDoS** (amplified/reflected — DNS/NTP-амплификация), **DNS-атаки** (poisoning, hijacking), **wireless** (evil twin, rogue AP, deauth, jamming), **on-path** (MITM, ARP poisoning), **credential replay**, malicious code.

**Атаки на приложения:** injection, buffer overflow, **replay**, **privilege escalation** (вертикальная/горизонтальная), **forgery** (CSRF, SSRF), directory traversal. Также **clickjacking**, **SSL stripping** (понижение HTTPS до HTTP — защита HSTS), API-атаки.

**URL-анализ:** percent encoding (`%2e%2e%2f` = `../`) — признак обхода фильтров/traversal.

**Криптоатаки:** **downgrade**, **collision**, **birthday attack** (вероятность коллизии хешей).

**Парольные:** **spraying** (один пароль — много аккаунтов, обходит lockout), **brute force**, dictionary, **credential stuffing** (утёкшие пары логин/пароль), rainbow tables (бьётся солью).

**Физические:** brute force (взлом двери), **RFID cloning**, environmental (отключить охлаждение/питание).

**Индикаторы компрометации (IoC) в логах/поведении:** account lockout, **concurrent session usage**, blocked content, **impossible travel** (вход из двух стран за час), resource consumption/inaccessibility, **out-of-cycle logging**, published/documented (утечка всплыла публично), **missing logs** (их стёрли).

### 2.6 Меры (mitigations)

Segmentation, access control (ACL, permissions), **application allow list**, isolation, patching, encryption, monitoring, **least privilege**, configuration enforcement, decommissioning, **hardening** (default creds, ненужные сервисы, хостовый файрвол, HIPS/EDR, закрытые порты).

---

## 3. Security Architecture (18 %)

### 3.1 Модели архитектуры

- **Cloud:** IaaS / PaaS / SaaS; public / private / community / hybrid / **multi-cloud**.
- **Responsibility matrix (shared responsibility):** чем выше модель, тем больше отвечает провайдер. **SaaS** — провайдер отвечает за ОС и приложение, клиент — за данные, учётки, настройки доступа. **IaaS** — ОС, патчи, приложения, данные — на клиенте; физика, гипервизор — на CSP. **Данные и доступы всегда на клиенте.**
- **IaC** (Terraform и т.п.) — инфраструктура описана кодом → повторяемость, ревью, но ошибка тиражируется. **Serverless**, **microservices**, **containerization**, **virtualization**.
- **Сеть:** physical isolation (**air-gap**), logical segmentation (VLAN), **SDN**.
- **Centralized vs decentralized**, on-premises.
- **IoT, ICS/SCADA, RTOS, embedded** — ограниченные ресурсы, долгий жизненный цикл, часто **нельзя патчить** → сегментация и компенсирующие меры.
- Соображения при выборе: availability, resilience, cost, responsiveness, scalability, ease of deployment, risk transference, ease of recovery, **patch availability / inability to patch**, power, compute.

### 3.2 Сетевая инфраструктура

- **Зоны и размещение устройств:** **screened subnet (DMZ)** для публичных сервисов, внутренние зоны, **jump server/bastion** для админского доступа.
- **Failure modes:** **fail-open** (при сбое пропускает — приоритет доступности) vs **fail-closed** (блокирует — приоритет безопасности).
- **Атрибуты устройств:** active vs passive, **inline** (в разрыв — может блокировать, IPS) vs **tap/monitor** (копия трафика — только видит, IDS).
- **Устройства:** proxy (forward/reverse), **IDS/IPS**, **load balancer**, sensors, **WAF** (L7, защищает веб-приложение), **UTM** (всё-в-одном), **NGFW** (application-aware L7, DPI), L4-файрвол (порты/протоколы).
- **Port security:** **802.1X** (аутентификация на порту; supplicant → authenticator (свитч/AP) → authentication server (RADIUS)), **EAP**.
- **Защищённая связь:** **VPN** (site-to-site, remote access), **IPsec** (AH — целостность; **ESP** — шифрование; tunnel vs transport mode), **TLS**, **SD-WAN**, **SASE** (сеть + безопасность как облачный сервис).

### 3.3 Защита данных

- **Типы:** regulated, trade secret, intellectual property, legal, financial, human- и non-human-readable.
- **Классификации:** public, private, sensitive, confidential, restricted, critical.
- **Состояния:** **at rest** (диск — FDE, шифрование БД), **in transit** (TLS, VPN), **in use** (в памяти — secure enclave).
- **Data sovereignty** (данные подчиняются законам страны хранения) и **geolocation**.
- **Методы:** geographic restrictions, encryption, hashing, masking, tokenization, obfuscation, segmentation, permission restrictions.

### 3.4 Устойчивость и восстановление

- **High availability:** **load balancing** (распределение, все узлы активны) vs **clustering** (active-passive/active-active, failover).
- **Резервные площадки:** **hot** (готова сразу, дорого), **warm** (оборудование есть, данные досинхронизировать), **cold** (помещение и питание, всё ставить с нуля), **geographic dispersion**.
- **Platform diversity**, **multi-cloud**, **COOP** (continuity of operations), **capacity planning** (люди, технологии, инфраструктура).
- **Тестирование:** **tabletop** (обсуждение сценария за столом), **failover**, **simulation**, **parallel processing** (запуск на резервной системе параллельно с основной).
- **Бэкапы:** onsite/offsite, частота, шифрование, **snapshots**, **replication**, **journaling**; типы — **full**, **incremental** (с последнего любого бэкапа — быстрый бэкап, долгое восстановление), **differential** (с последнего полного — дольше бэкап, быстрее восстановление). Правило **3-2-1** (3 копии, 2 носителя, 1 вне площадки); immutable/offline-копия против ransomware.
- **Питание:** **UPS** (мостик на минуты), **generator** (часы/дни), dual supply, PDU.

---

## 4. Security Operations (28 %)

### 4.1 Хардненг и безопасные базовые линии

- **Secure baseline:** establish → deploy → maintain. Источники — **CIS Benchmarks**, DISA **STIG**, гайды вендоров.
- **Хардненг-цели:** mobile, workstations, switches/routers, cloud, servers, **ICS/SCADA**, embedded, RTOS, IoT.
- **Свитчи/роутеры:** сменить default creds, выключить ненужные сервисы и порты, **SSH/HTTPS вместо Telnet/HTTP**, ACL, **port security**, сильные пароли, логирование.
- **Серверы/ОС:** default creds, ненужные сервисы, патчи, хостовый файрвол, HIDS/EDR, безопасная конфигурация, логирование и мониторинг, антималварь, физическая защита.

### 4.2 Беспроводная безопасность

| | Суть |
|---|---|
| **WPA2-PSK** | общий ключ; уязвим к **офлайн-перебору** перехваченного 4-way handshake |
| **WPA2-Enterprise** | 802.1X + RADIUS, учётка на пользователя |
| **WPA3-Personal** | **SAE** (Dragonfly) — защищает от офлайн-перебора, forward secrecy |
| **WPA3-Enterprise** | 192-битный режим для чувствительных сред |
| **WPS** | отключать — PIN перебирается |

- EAP-методы: **EAP-TLS** (сертификаты с двух сторон — самый сильный), **PEAP** и **EAP-TTLS** (TLS-туннель, внутри пароль).
- **Site survey** и **heat map** — планирование покрытия и поиск rogue AP.
- **Captive portal** — гостевые сети.

### 4.3 Мобильные устройства

- Модели: **BYOD** (своё устройство), **COPE** (корпоративное, личное использование разрешено), **CYOD** (выбор из корпоративного списка), COBO.
- **MDM/UEM:** принудительный PIN/биометрия, шифрование, удалённая очистка (**remote wipe**), **geofencing**, контейнеризация (разделение личного и рабочего), запрет sideloading, контроль jailbreak/root.
- Подключения: cellular, Wi-Fi, **Bluetooth** (bluejacking/bluesnarfing), NFC.

### 4.4 Безопасность приложений

**Input validation** (на сервере!), **secure cookies** (Secure, HttpOnly, SameSite), **SAST** (статический анализ кода), **DAST** (динамический — сканер против работающего приложения), **code signing**, **sandboxing**, обработка ошибок без утечки деталей, **параметризованные запросы** (против SQLi), **output encoding** (против XSS).

### 4.5 Управление активами

Acquisition/procurement → assignment/accounting (**ownership**, **classification**) → monitoring/asset tracking (inventory, enumeration) → **disposal/decommissioning**: **sanitization** (перезапись/крипто-стирание), **destruction** (шредер, дегауссинг, сжигание), **certification** (акт уничтожения), data retention.

### 4.6 Управление уязвимостями

1. **Identification:** vulnerability scan (credentialed vs non-credentialed, agent vs agentless), application security (SAST/DAST, package monitoring), **threat feeds** (OSINT, proprietary, **ISAC**, dark web), penetration testing, **responsible disclosure / bug bounty**, audits.
2. **Analysis:** подтверждение (**false positive** — тревога без уязвимости; **false negative** — уязвимость не найдена, хуже), приоритизация, **CVSS** (оценка тяжести 0–10), **CVE** (идентификатор), exposure factor, environmental variables, влияние на бизнес, risk tolerance.
3. **Response/remediation:** patching, страхование, сегментация, compensating controls, **exceptions/exemptions** (документированное принятие риска).
4. **Validation:** rescanning, audit, verification.
5. **Reporting.**

Источники разведки: **STIX** (формат описания угроз) / **TAXII** (транспорт обмена), **MITRE ATT&CK**, AIS, ISAC.

### 4.7 Мониторинг и инструменты

- **Активности:** log aggregation, alerting, scanning, reporting, archiving, alert response (quarantine, **alert tuning** — снижение ложных).
- **Инструменты:** **SCAP** (стандартизация проверок конфигурации), benchmarks, agents/agentless, **SIEM** (агрегация и корреляция), antivirus, **DLP**, **SNMP traps**, **NetFlow** (метаданные потоков: кто с кем, сколько — без содержимого), vulnerability scanners.

### 4.8 Корпоративные возможности (enterprise capabilities)

- **Firewall:** правила, ACL, порты/протоколы, **screened subnet**. Порядок правил сверху вниз, **implicit deny** в конце.
- **IDS/IPS:** **signature-based** (известные атаки) vs **anomaly/behavior-based** (отклонение от базовой линии — ловит новое, больше ложных).
- **Web filter:** agent-based, centralized proxy, URL scanning, content categorization, block rules, **reputation**.
- **OS security:** **Group Policy**, **SELinux** (MAC на Linux).
- **DNS filtering**.
- **Email security:** **SPF** (какие серверы вправе слать за домен), **DKIM** (подпись письма ключом домена), **DMARC** (политика, что делать при провале SPF/DKIM + отчёты), secure email gateway.
- **FIM** (file integrity monitoring), **DLP**, **NAC**, **EDR/XDR**, **UBA/UEBA** (поведенческая аналитика пользователей).

**NAC подробнее:** проверяет не только «кто ты», но и **состояние устройства** (версия ОС, патчи, антивирус, наличие агента) до допуска. **Agent-based** — агент на хосте, глубокая проверка, умеет автоисправление; **agentless** — по сети (DHCP-fingerprinting, сканирование портов). **Dynamic VLAN assignment** — NAC сам кладёт устройство в VLAN по идентичности/типу/месту/здоровью (несоответствующее → карантинный VLAN).

### 4.9 Безопасные протоколы и порты (зубрить)

| Небезопасный | Безопасная замена | Порт(ы) |
|---|---|---|
| Telnet (23) | **SSH** | 22 |
| FTP (20/21) | **SFTP** (поверх SSH) / **FTPS** (FTP+TLS) | 22 / 989–990 |
| HTTP (80) | **HTTPS** | 443 |
| LDAP (389) | **LDAPS** | 636 |
| SMTP (25) | SMTPS / STARTTLS | 465 / 587 |
| POP3 (110) | **POP3S** | 995 |
| IMAP (143) | **IMAPS** | 993 |
| SNMPv1/v2c (161/162) | **SNMPv3** (auth + шифрование) | 161/162 |
| SIP / RTP | **SIPS / SRTP** | 5061 / — |
| DNS (53) | **DNSSEC** (подлинность, не шифрование), DoH/DoT | 53 / 443 / 853 |
| NTP (123) | **NTS** (аутентификация источника времени, не шифрование самих данных) | 123 + 4460 |
| — | RDP (зашифрован по умолчанию) | 3389 |

Прочее: **DHCP** и **BGP** не имеют встроенной защиты — защищаются архитектурой и детектом (DHCP snooping, RPKI/фильтрация маршрутов). Kerberos 88, RADIUS 1812/1813, TACACS+ 49, SMB 445, Syslog 514 (TLS — 6514).

### 4.10 IAM

- **Жизненный цикл:** provisioning → permission assignment → **attestation** (периодическая ревизия прав) → deprovisioning (при увольнении — сразу).
- **Identity proofing**, **federation** (доверие между организациями), **SSO**: **SAML** (XML, корпоративный веб-SSO), **OAuth 2.0** (делегирование **авторизации**, токены доступа), **OpenID Connect** (аутентификация поверх OAuth), **LDAP** (каталог), **Kerberos** (билеты: AS выдаёт TGT, TGS — сервисные билеты; уязвим к рассинхрону времени).
- **Модели доступа:**

| Модель | Кто решает | Пример |
|---|---|---|
| **DAC** | владелец ресурса | NTFS-права, файл в Linux |
| **MAC** | система по меткам (classification/clearance) | военные, SELinux |
| **RBAC** | роль в организации | «Бухгалтер» |
| **Rule-based** | правила, общие для всех | ACL файрвола, время суток |
| **ABAC** | атрибуты субъекта/объекта/среды | «отдел=финансы И устройство=корпоративное И страна=DE» |

- **MFA-факторы:** something you **know** / **have** / **are** / **somewhere you are**. Два пароля = **не** MFA (один фактор). Реализации: биометрия, hard/soft tokens (**TOTP**/**HOTP**), security keys (FIDO2/WebAuthn — устойчивы к фишингу), push.
- **Биометрия:** **FAR** (ложный допуск — опасно), **FRR** (ложный отказ — неудобно), **CER/EER** — точка их равенства; ниже CER = лучше система.
- **Пароли:** длина важнее сложности, без повторов, менеджеры паролей, **passwordless** (passkeys/FIDO2).
- **PAM:** **just-in-time** права, **password vaulting**, **ephemeral credentials**, отдельные админ-учётки, **SAW/PAW** (защищённая станция администратора с минимальной поверхностью).

### 4.11 Автоматизация и оркестрация

- Use cases: user/resource provisioning, **guard rails**, security groups, ticket creation, escalation, enable/disable services, **CI testing**, интеграции через API.
- Плюсы: эффективность, единообразие базовых линий, масштаб, быстрая реакция, снятие нагрузки с людей.
- Минусы: сложность, стоимость, **single point of failure**, **technical debt**, поддержка.
- **SOAR** — оркестрация реагирования по playbook'ам.

### 4.12 Реагирование на инциденты (IR)

**Процесс (CompTIA):** **Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned.**

- **Containment** — сначала ограничить распространение (изоляция хоста/сегмента), **потом** чистить. Ловушка: «выключить сервер» уничтожает данные в памяти.
- **Root cause analysis**, **threat hunting** (проактивный поиск без алерта).
- Тесты: **tabletop**, **simulation**.
- **Форензика:**
  - **Order of volatility** — собирать от самого летучего: регистры/кэш CPU → RAM → сетевое состояние/процессы → диск → логи на удалённых системах → архивные носители.
  - **Legal hold** (запрет удаления данных для суда), **chain of custody** (журнал: кто, когда, где хранил улику), **acquisition** (образ диска с **write blocker**, хеш до и после), preservation, **e-discovery**, reporting.
- **Источники данных:** логи firewall, приложений, endpoint, ОС, IDS/IPS, сети, **metadata**; результаты сканов, автоотчёты, дашборды, **packet captures**.

---

## 5. Security Program Management & Oversight (20 %)

### 5.1 Governance

- **Иерархия документов:** **policy** (что и зачем — обязательна, верхнеуровневая) → **standard** (обязательные конкретные требования: «пароль ≥ 14 символов») → **procedure** (пошагово как) → **guideline** (рекомендация, необязательна).
- **Политики:** **AUP**, information security, **business continuity**, **disaster recovery**, **incident response**, **SDLC**, change management.
- **Процедуры:** change management, **onboarding/offboarding**, **playbooks**.
- Внешние факторы: regulatory, legal, industry, local/regional, national, global.
- Структуры: boards, committees, government entities, centralized vs decentralized.
- **Роли по данным:** **owner** (отвечает за данные, решает классификацию — топ/бизнес), **controller** (определяет цели обработки ПДн — GDPR), **processor** (обрабатывает по поручению controller), **custodian/steward** (технически хранит и обслуживает).

### 5.2 Управление рисками

- **Процесс:** identification → assessment (ad hoc, recurring, one-time, continuous) → analysis → treatment → monitoring.
- **Качественный** анализ (high/medium/low, матрица likelihood × impact) vs **количественный** (деньги).
- **Формулы (будут на экзамене):**
  - **SLE = AV × EF** (стоимость актива × доля потери за один инцидент)
  - **ALE = SLE × ARO** (ущерб за инцидент × ожидаемая частота в год)
  - Пример: сервер 50 000 €, EF 40 % → SLE 20 000 €; ARO 0,5 (раз в 2 года) → **ALE 10 000 €/год**. Контроль дороже ALE — экономически не оправдан.
- **Risk register:** риски, **KRI**, **risk owners**, **risk threshold**.
- **Risk appetite** (сколько риска готовы брать: expansionary / neutral / conservative) vs **risk tolerance** (допустимое отклонение).
- **Стратегии:** **mitigate** (контроль), **transfer** (страховка, аутсорс), **accept** (осознанно; exemption/exception), **avoid** (отказаться от деятельности).
- **BIA (business impact analysis):**
  - **RTO** — за сколько **восстановить** систему.
  - **RPO** — сколько **данных** можно потерять (определяет частоту бэкапов).
  - **MTTR** — среднее время ремонта. **MTBF** — среднее время между отказами (надёжность).

### 5.3 Риски третьих сторон

- Оценка вендора: pentest, **right-to-audit clause**, доказательства внутренних аудитов, независимые оценки (SOC 2), анализ цепочки поставок.
- Отбор: **due diligence**, **conflict of interest**.
- **Договоры:**

| Документ | Суть |
|---|---|
| **SLA** | измеримый уровень сервиса (uptime, время реакции) и штрафы |
| **MOU / MOA** | меморандум о намерениях / соглашение, мягче контракта |
| **MSA** | рамочный договор, условия на все будущие работы |
| **SOW / WO** | конкретные работы, сроки, результаты под MSA |
| **NDA** | конфиденциальность |
| **BPA** | партнёрство: роли, доли, обязательства |

- Мониторинг вендора, **questionnaires**, **rules of engagement** (для пентеста — что можно, когда, контакты).

### 5.4 Комплаенс и приватность

- **Регуляторика:** **GDPR** (ЕС), HIPAA (мед. США), **PCI DSS** (платёжные карты), SOX (финотчётность), GLBA; **NIS2** и **IEC 62443** — твоя рабочая зона.
- **ISO 27001** (ISMS, сертифицируемый), **ISO 27002** (контроли), ISO 27701 (приватность), ISO 31000 (риск); облако — **CSA CCM**, **SOC 2**; NIST 800-53, CSF.
- Последствия нарушения: штрафы, санкции, репутация, потеря лицензии, контрактные последствия.
- Мониторинг: due diligence/care, attestation, acknowledgement, internal/external, автоматизация.
- **Приватность:** data subject, controller vs processor, ownership, data inventory и retention, **right to be forgotten**, data sovereignty, уведомление об утечке (breach notification).
- **Принципы:** data minimization, purpose limitation, PII/PHI, анонимизация vs псевдонимизация.

### 5.5 Аудит, оценки и пентест

- **Attestation**; internal (compliance, audit committee, self-assessment) и external (regulatory, examinations, independent third-party audit).
- **Пентест:** physical, **offensive (red)**, **defensive (blue)**, **integrated (purple)**. Окружение: **known** (white box, полная информация), **partially known** (gray box), **unknown** (black box).
- **Разведка:** **passive** (OSINT, без касания цели) vs **active** (сканирование).
- **Жизненный цикл пентеста:** reconnaissance → initial exploitation → persistence → lateral movement/pivoting → privilege escalation → actions on objectives → cleanup → report.

### 5.6 Обучение и осведомлённость

Фишинг-кампании (распознать, сообщить), распознавание аномального поведения (risky, unexpected, unintentional), обучение: политики/handbooks, situational awareness, **insider threat**, пароли, removable media и кабели, социнженерия, **OPSEC**, гибридная/удалённая работа. Отчётность: initial и recurring; разработка → исполнение → метрики (click rate, report rate).

**Кадровые политики:** **separation of duties**, **job rotation**, **mandatory vacations** (вскрывают фрод), **least privilege**, **background checks**, NDA, **clean desk**.

---

## 6. PBQ: как не потерять время

PBQ (интерактивные задачи) обычно идут **первыми** и съедают время. Тактика:

1. Если PBQ сложный — **flag for review и пропусти**, вернись после MCQ. Не трать 15 минут на одну задачу в начале.
2. Типовые PBQ: расставить контроли по категориям, настроить правила файрвола (порядок, implicit deny), сопоставить атаки с логами, выбрать безопасный протокол/порт, разместить устройства в сети (DMZ/внутренняя зона), этапы IR/форензики по порядку, выбрать тип бэкапа/площадки под RTO/RPO.
3. Частичных баллов может не быть — заполняй всё, даже наугад.

---

## 7. Самые частые ловушки

- **Камера** — detective (и deterrent). **Табличка** — deterrent. **Политика** — directive.
- **Подпись** — приватным ключом отправителя; **шифрование для получателя** — публичным ключом получателя.
- **Хеш ≠ шифрование.** Хеш не расшифровывается.
- **DNSSEC** даёт подлинность, **не** конфиденциальность. **NTS** — тоже аутентификация, а не шифрование.
- **Incremental** — быстрый бэкап / медленное восстановление; **differential** — наоборот.
- **RPO** — про данные, **RTO** — про время.
- **FAR** — опасность, **FRR** — неудобство.
- **IDS** — видит (passive/tap), **IPS** — блокирует (inline).
- **False negative** хуже **false positive**.
- **Containment до eradication.** Не выключать хост до снятия памяти.
- **SAML** — аутентификация/SSO, **OAuth** — авторизация (делегирование доступа).
- **Policy** обязательна, **guideline** — нет.

---

## 8. SY0-701 vs SY0-801: что выбрать

| | SY0-701 (V7) | SY0-801 (V8) |
|---|---|---|
| Статус | доступен, EN снимается **11.06.2027** | вышел **17.11.2026** |
| Домены | 12 / 22 / 18 / 28 / 20 | 16 / 24 / 19 / 27 / 14 |
| ICS/SCADA, RTOS, embedded | **есть** | убраны |
| ИИ-риски (prompt injection, poisoning, агентный ИИ) | нет | **добавлены** |
| Материалы для подготовки | много, зрелые | пока мало |

**Рекомендация для тебя:** сдавать **701** до конца мая 2027 — материалы есть (этот курс), тема ICS в нём ближе к OtSec, а сертификат одинаковый. Если сдача сдвигается позже 11.06.2027 — только 801, и тогда добавить блок ИИ-рисков (он частично есть в треке [AI Security](ai.md)).

---

## 9. Мини-чеклист «готов к экзамену»

- [ ] Различаю 4 категории и 6 типов контролей на сценариях
- [ ] Объясняю, каким ключом подписывают и каким шифруют; знаю SHA-2 vs MD5, соль, key stretching
- [ ] CRL vs OCSP, wildcard vs SAN, роль RA и CSR
- [ ] Знаю безопасные замены протоколов и их порты (таблица §4.9)
- [ ] Порядок IR и order of volatility — без подсказки
- [ ] SLE / ALE / ARO считаю в уме; RTO / RPO / MTTR / MTBF не путаю
- [ ] DAC / MAC / RBAC / ABAC / rule-based — по примеру
- [ ] Hot / warm / cold site; full / incremental / differential
- [ ] SPF / DKIM / DMARC — что каждый делает
- [ ] WPA2-PSK vs WPA3-SAE vs Enterprise/EAP-TLS
- [ ] Policy → standard → procedure → guideline; SLA / MOU / MSA / SOW / NDA / BPA
- [ ] Практ-тесты стабильно **≥ 85 %** (запас над 750/900)

---

*Источники фактов о формате и датах: страницы CompTIA Security+ V7/V8 (comptia.org), декабрь 2026. Конспект — мой пересказ по официальным объективам и курсу; не копия учебных материалов.*
