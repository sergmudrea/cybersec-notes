# Bug Bounty / Web — флагманский конспект

> Не сертификат, а навык: находить реальные уязвимости **в скоупе** и показывать их impact. Опорные рамки: **OWASP Web Top 10 (2021)**, **OWASP API Security Top 10 (2023)**, CWE. Смежно с OSCP (web-вектор) и OSWE.

> ⚠️ Только авторизованные цели: публичные программы (в рамках их scope/правил) или свои лабы. Вне scope = не тестируем.

---

## Карта

| Блок | Раздел |
|---|---|
| Recon (главное преимущество) | [§1](#1-recon--где-выигрывают) |
| Классы уязвимостей (OWASP Web Top 10) | [§2](#2-классы-уязвимостей-owasp-web-top-10-2021) |
| API-специфика (OWASP API Top 10) | [§3](#3-api-owasp-api-security-top-10-2023) |
| Цепочки и эскалация impact | [§4](#4-цепочки-и-эскалация-impact) |
| Методология | [§5](#5-методология-workflow) |
| Отчёт (от него зависит выплата) | [§6](#6-отчёт--от-него-зависит-выплата) |

---

## 1. Recon — где выигрывают

Чем больше поверхности нашёл, тем больше шансов. Этап, который отделяет «нашёл баг» от «ничего».

- **Scope first:** прочитать правила программы, in/out-of-scope, запрещённые действия, тест-аккаунты.
- **Asset discovery:** subdomain enum (passive: crt.sh, amass, subfinder; brute: puredns), горизонтальный (ASN, acquisitions), обратный DNS, favicon-хеши.
- **Жив/нет:** httpx (статусы, тех-стек, тайтлы), скриншоты (gowitness/aquatone).
- **Content discovery:** директории/файлы (ffuf/feroxbuster), бэкапы, `.git`/`.env`, swagger/openapi, старые эндпоинты (wayback/gau).
- **JS-анализ:** вытащить эндпоинты, ключи, скрытые параметры из JS (LinkFinder, jsluice).
- **Параметры:** fuzz скрытых параметров (arjun, param-miner).
- **Фингерпринт:** CMS/фреймворк/версии → известные CVE.

---

## 2. Классы уязвимостей (OWASP Web Top 10 2021)

**A01 Broken Access Control** — №1 по находкам.
- **IDOR/BOLA:** смена id/объекта → чужие данные. Проверять горизонталь (другой юзер) и вертикаль (роль).
- **Обход авторизации:** forced browsing, изменение метода/роли, parameter tampering, path traversal к ресурсам.

**A02 Cryptographic Failures** — слабая/отсутствующая крипта: открытая передача, слабые алгоритмы, предсказуемые токены, секреты в ответах/JS.

**A03 Injection**
- **SQLi** (in-band/blind/time-based) → данные, иногда RCE.
- **Command injection** → RCE.
- **SSTI** (шаблонизаторы) → часто RCE.
- **NoSQLi, LDAP, XXE** (XML External Entity → файлы/SSRF).

**A03/клиент — XSS** — reflected/stored/DOM; impact: угон сессии, действия от имени юзера, в связке с CSP-обходами.

**A04 Insecure Design** — логические баги: гонки (race conditions), обход бизнес-логики (цена, количество, купоны), многошаговые флоу.

**A05 Security Misconfiguration** — дефолты, дебаг-режимы, открытые админки/панели, CORS-мисконфиг, листинг директорий, стек-трейсы.

**A06 Vulnerable & Outdated Components** — известные CVE в библиотеках/CMS/плагинах.

**A07 Identification & Auth Failures** — слабый сброс пароля, перечисление юзеров, отсутствие rate limit, слабые сессии/JWT (alg=none, слабый секрет), 2FA-обход, OAuth-мисконфиг.

**A08 Software & Data Integrity Failures** — небезопасная десериализация, CI/CD, зависимость от недоверенных источников.

**A09 Logging & Monitoring Failures** — отсутствие детекта (важно для impact-аргумента).

**A10 SSRF** — заставить сервер ходить по внутренним адресам → метаданные облака (169.254.169.254), внутренние сервисы, pivot. Часто критичный баг.

---

## 3. API (OWASP API Security Top 10 2023)

API — отдельная поверхность, свой топ:
- **API1 BOLA** (object-level, тот же IDOR, но №1 в API).
- **API2 Broken Authentication.**
- **API3 BOPLA** (broken object property level — массовое присвоение/избыточная выдача полей).
- **API4 Unrestricted Resource Consumption** (DoS/стоимость).
- **API5 BFLA** (function-level — доступ к привилегированным операциям).
- **API6 Unrestricted Access to Sensitive Business Flows.**
- **API7 SSRF.**
- **API8 Security Misconfiguration.**
- **API9 Improper Inventory Management** (старые/теневые версии, /v1 /v2).
- **API10 Unsafe Consumption of 3rd-party APIs.**

Проверять: swagger/openapi, лишние поля в ответе, смена id/роли в JSON, методы (GET→PUT/DELETE), версии API.

---

## 4. Цепочки и эскалация impact

Выплата зависит от **impact**, а не от наличия бага. Усиливай:
- self-XSS → stored/утечка токена;
- open redirect → SSRF/OAuth-token theft;
- IDOR на чтение → на запись → account takeover;
- SSRF → облачные метаданные → креды → доступ к инфраструктуре;
- info leak (.git/.env) → ключи → полный доступ.
Думай «как превратить low в critical».

---

## 5. Методология (workflow)

1. Recon (§1) — собрать поверхность.
2. Пройтись по приложению как пользователь (понять бизнес-логику, роли, объекты).
3. Проксировать трафик (Burp/Caddy), мапить эндпоинты и параметры.
4. По каждому эндпоинту — гипотезы по классам (§2–3): access control → injection → логика.
5. Подтвердить PoC, усилить impact (§4).
6. Отчёт (§6).

Инструменты: **Burp Suite** (основной), ffuf, nuclei (шаблоны), sqlmap (аккуратно/по разрешению), browser devtools.

---

## 6. Отчёт — от него зависит выплата

- **Воспроизводимость:** точные шаги, запросы/ответы, аккаунты, окружение.
- **Impact:** что реально можно сделать (данные/деньги/захват), в терминах бизнеса.
- **Severity:** CVSS + обоснование, привязка к OWASP/CWE.
- **PoC:** минимальный, безопасный (не ломать прод, не трогать чужие данные сверх доказательства).
- **Рекомендация по фиксу.**
- Соблюдать правила программы (no DoS, no data exfil сверх PoC, раскрытие по политике).

---

## Практика

- **PortSwigger Web Security Academy** — золотой стандарт, бесплатно, покрывает все классы §2–3 лабами. Пройти целиком.
- **HackerOne / Bugcrowd / Intigriti** — публичные программы (строго в scope).
- **PentesterLab**, **Damn Vulnerable Web App**, **Juice Shop** — локальные уязвимые цели.
- Своё: подними Juice Shop и прогони методологию §5.

Артефакт — отчёт по каждой находке по шаблону §6.

---

## Источники

- OWASP Web Top 10 (2021): <https://owasp.org/Top10/>
- OWASP API Security Top 10 (2023): <https://owasp.org/API-Security/>
- PortSwigger Web Security Academy: <https://portswigger.net/web-security>
- HackerOne Hacktivity / Bugcrowd VRT (таксономия): <https://bugcrowd.com/vulnerability-rating-taxonomy>

> Авторизованное тестирование: только в scope программ или на своих лабах; impact доказывается минимальным безопасным PoC.
