# OSCP — конспект (OffSec Certified Professional)

> OSCP (PEN-200) — экзамен на 24 часа: практический пентест в лаборатории, затем 24 часа на отчёт. Проверяет не знание инструментов, а **методологию и упорство** («try harder»).

---

## 0. Формат экзамена (с ноября 2024)

- **100 баллов, проходной 70.**
- **Active Directory — 40 баллов** и **обязателен**: набор из 3 машин в домене, даёт **частичные баллы** за промежуточные шаги.
- 3 отдельные машины по **20 баллов** (standalone): локальный доступ + повышение привилегий.
- **Бонусных баллов больше нет.** **Buffer overflow убран** из экзамена.
- Сдал → получаешь **OSCP** и **OSCP+** (возобновляемый, срок 3 года).
- Разрешены: Metasploit (с ограничением — обычно на одну машину), собственные скрипты. Запрещены: автоматические эксплойт-фреймворки на весь экзамен, коммерческие сканеры, ИИ-ассистенты.

---

## 1. Методология (одна петля для каждой машины)

```
Enumerate → Foothold → Local enum → Privilege escalation → Loot → Pivot
```

Правило №1: **enumeration решает всё**. 80% времени — разведка, 20% — эксплуатация. Если застрял — вернись к энумерации, ты что-то пропустил. Веди заметки по каждому хосту с первой секунды (CherryTree/Obsidian/markdown): команда → вывод → вывод-сервисы → что попробовать.

---

## 2. Энумерация сервисов

**Порты:**
```
nmap -p- --min-rate 1000 -T4 <ip>           # все порты быстро
nmap -sC -sV -p <открытые> <ip>             # скрипты + версии
nmap -sU --top-ports 50 <ip>                # UDP (SNMP 161, TFTP 69)
```

**По сервисам:**
- **FTP (21):** anon-вход, `ftp`, читай/клади файлы.
- **SSH (22):** версия, слабые пароли, ключи.
- **SMB (139/445):** `enum4linux-ng`, `smbclient -L //ip -N`, `nxc smb ip -u '' -p ''` (null-сессия), шары, версия (EternalBlue на старых).
- **Web (80/443):** главная цель (см. ниже).
- **SNMP (161/UDP):** `snmpwalk -v2c -c public ip` — иногда вся конфигурация/пароли.
- **RPC (135), LDAP (389), Kerberos (88):** признак домена → AD-путь.
- **MSSQL (1433), MySQL (3306), Redis (6379):** слабые креды, RCE через функции БД.

---

## 3. Веб (вход на большинство машин)

Энумерация: `whatweb`, `gobuster dir -u url -w wordlist`, `feroxbuster`, поиск `/robots.txt`, бэкапов, `.git`, панелей входа, нестандартных параметров.

Классы уязвимостей (OWASP), которые реально встречаются на OSCP:
- **LFI/RFI** — чтение файлов, лог-пойзонинг → RCE.
- **File upload** — залить веб-шелл (обход фильтров: двойное расширение, `.phtml`, Content-Type).
- **SQLi** — дамп кредов, иногда `xp_cmdshell`/`INTO OUTFILE` → RCE.
- **Command injection** — прямая RCE в параметре.
- **SSTI, XXE, десериализация** — реже, но бывают.
- **Default/known creds** в CMS (WordPress, Joomla, Drupal) и админках.
- Публичные эксплойты: `searchsploit <продукт версия>` → читать и **понимать** код перед запуском.

Цель веба — получить **первый шелл** (reverse shell), потом стабилизировать (`python3 -c 'import pty;pty.spawn("/bin/bash")'`, `stty raw -echo`).

---

## 4. Privilege Escalation — Linux

Автоэнум: `linpeas.sh`, вручную — проверять:
- `sudo -l` — что можно без пароля (часто прямой путь, см. **GTFOBins**).
- **SUID/SGID:** `find / -perm -4000 -type f 2>/dev/null` → GTFOBins.
- **Cron** от root с правами на запись в скрипт.
- **Capabilities:** `getcap -r / 2>/dev/null` (напр. `cap_setuid` на python).
- Ядро (kernel exploit) — последняя опция, рискованно.
- Пароли в конфигах, истории, `.bash_history`, переменных.
- Запись в `PATH`, writable service-файлы, NFS `no_root_squash`.

---

## 5. Privilege Escalation — Windows

Автоэнум: `winPEAS`, `PowerUp.ps1`, `Seatbelt`. Вручную:
- `whoami /priv` — токен-привилегии. **SeImpersonate/SeAssignPrimaryToken** → Potato-атаки (JuicyPotato/PrintSpoofer/GodPotato) → SYSTEM.
- **Unquoted service path**, **weak service perms** (`sc config`), **AlwaysInstallElevated** (MSI от SYSTEM).
- **Хранимые креды:** `cmdkey /list`, реестр (`winlogon` autologon), SAM/SYSTEM-хайвы, файлы ответов (`unattend.xml`), DPAPI.
- Старые уязвимые сервисы/драйверы.

---

## 6. Active Directory — ГЛАВНЫЙ блок (40 баллов)

Полная цепочка: получить любой доменный аккаунт → собрать карту → эскалировать до Domain Admin → захватить DC.

**Разведка домена:**
- **BloodHound** (`SharpHound`/`bloodhound-python`) — граф путей к DA. Смотри «Shortest paths to Domain Admins».
- `nxc`/`CrackMapExec`, `ldapdomaindump`, `enum4linux-ng`.

**Получение/повышение кредов:**
- **AS-REP Roasting** — для юзеров с «не требуется преаутентификация» (`GetNPUsers.py`) → офлайн-крэк хеша.
- **Kerberoasting** — любой доменный юзер запрашивает TGS сервисных аккаунтов (с SPN) → офлайн-крэк (`GetUserSPNs.py` → hashcat `-m 13100`). Сервисные аккаунты часто со слабыми паролями.
- **Password spraying** — один частый пароль по многим юзерам (следи за lockout).
- **Pass-the-Hash / Pass-the-Ticket** — аутентификация NTLM-хешем/билетом без пароля (`nxc ... -H hash`, `psexec/wmiexec`).
- **DCSync** — при нужных правах выгрузить хеши из DC (`secretsdump.py`), включая `krbtgt` → **Golden Ticket**.
- Делегирования (unconstrained/constrained/RBCD), ACL-злоупотребления, GPO — встречаются в более сложных цепочках.

**Латеральное движение:** `psexec.py`, `wmiexec.py`, `evil-winrm`, RDP с полученными кредами.

**Логика экзамена:** за промежуточные шаги (первый юзер, BloodHound-путь, захват второй машины) дают частичные баллы — документируй **каждый** шаг со скриншотом.

---

## 7. Пивотинг и туннелирование

Когда с первой машины видны внутренние хосты:
- **Chisel** (reverse SOCKS), **Ligolo-ng** (удобнее всего, TUN-интерфейс), **sshuttle**, SSH `-L/-R/-D`.
- `proxychains nmap/CrackMapExec` через SOCKS.
- Проброс портов для доступа к сервисам внутренней подсети.

---

## 8. Парольные атаки

- Хеши: **hashcat** (`-m 1000` NTLM, `-m 13100` Kerberoast TGS, `-m 18200` AS-REP), **john**.
- Онлайн: `hydra`, `nxc` (осторожно с lockout).
- Словари: `rockyou.txt` + правила (`best64`), таргетные листы под жертву.

---

## 9. Отчёт (отдельные 24 часа — не завали здесь!)

- Без адекватного отчёта **баллы не засчитываются**.
- Структура: резюме, методология, по каждой машине — шаги **воспроизводимо**: команда, вывод, скриншот, как повышал привилегии, доказательство (`local.txt`/`proof.txt` + `whoami`/`hostname` в кадре).
- Веди отчёт **во время** экзамена, не после. Шаблоны: noraj, whoisflynn, OffSec official.

---

## 10. Подготовка (план)

1. **PEN-200 + Challenge Labs** — основной материал.
2. **Proving Grounds Practice** + **HTB** по **списку TJ Null** — экзаменоподобные машины (менее «за руку», чем TryHackMe).
3. AD-лаборатория: **GOAD** (Game of Active Directory) — прогнать все атаки руками.
4. Отработать отчёт на 2–3 машинах до автоматизма.
5. TryHackMe — хороший разогрев для базы, но ближе к экзамену переходи на PG/HTB ради реализма.

---

## Мини-чеклист «застрял — проверь»
- [ ] Все порты просканированы (`-p-`), включая UDP
- [ ] Для каждого веб-сервиса сделан dirbust и просмотрен исходник
- [ ] `sudo -l`, SUID, cron, capabilities (Linux) / `whoami /priv`, сервисы, креды (Windows)
- [ ] Признаки домена (88/389/445) → запущен BloodHound
- [ ] Kerberoast / AS-REP / spraying испробованы
- [ ] Каждый шаг заскриншочен для отчёта
