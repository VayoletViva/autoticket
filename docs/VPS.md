# autoticket на VPS: пошаговая настройка

Зачем VPS: время захвата почти целиком состоит из дороги до сервера техподдержки и обратно. С домашнего компьютера это ~250 мс, с сервера в том же городе или дата-центре — единицы миллисекунд. Подробности и замеры — в [REPORT.md](REPORT.md). Установка на обычный компьютер описана в [INSTALL.md](INSTALL.md), здесь только то, что отличается для сервера.

Команды ниже выполняются в bash на сервере, если не сказано иное. `IP` — адрес вашего VPS, `at` — имя пользователя, которого мы создадим.

## Оглавление

0. [Что арендовать](#0-что-арендовать)
1. [Первый вход и защита сервера](#1-первый-вход-и-защита-сервера)
2. [Swap для сборки](#2-swap-для-сборки)
3. [Установка autoticket](#3-установка-autoticket)
4. [Первый запуск: autoticket setup](#4-первый-запуск-autoticket-setup)
5. [Сессия при входе через Telegram](#5-сессия-при-входе-через-telegram)
6. [Автозапуск](#6-автозапуск)
7. [Замер времени захвата](#7-замер-времени-захвата)
8. [Обновление](#8-обновление)
9. [Безопасность и обслуживание](#9-безопасность-и-обслуживание)
10. [Типичные проблемы](#10-типичные-проблемы)

---

## 0. Что арендовать

**Где.** Как можно ближе к серверу техподдержки. Узнать, где он, можно с любого компьютера:

```bash
dig +short bot.alibarda-ru.ru            # Windows: nslookup bot.alibarda-ru.ru
curl ipinfo.io/<IP_из_dig>               # город, страна, провайдер (org)
curl -sI https://bot.alibarda-ru.ru/ | grep -iE 'server|cf-ray|via'
```

На 2026-12 сервер `bot.alibarda-ru.ru` (144.31.168.222) стоял во **Франкфурте** у провайдера OC Networks (`vds…1cent.network`), за веб-сервером Caddy, без CDN. Значит, берите VPS во Франкфурте, лучше у того же провайдера: тогда задержка будет меньше 1 мс. Если в ответе появится `cf-ray` (Cloudflare), сервер мог переехать за CDN, и место нужно определять заново.

**Какой.**

| Параметр | Минимум |
|---|---|
| ОС | Ubuntu 24.04 LTS или Debian 12 |
| Процессор | 1 vCPU |
| Память | 1 ГБ (с 512 МБ тоже соберётся, но только со swap, раздел 2) |
| Диск | 10 ГБ (сборка занимает ~2 ГБ) |
| Сеть | публичный IPv4 |
| Виртуализация | KVM. **Не берите OpenVZ/LXC**: там часто нет пользовательского systemd, и автозапуск не включится |

**Проверка до оплаты.** У многих хостеров есть «looking glass» или тестовый IP в нужной локации. С него (или сразу после покупки, с самого VPS) выполните:

```bash
ping -c 10 bot.alibarda-ru.ru
```

Хорошо — `time=` меньше 2–3 мс. Если 20 мс и больше, вы в другом городе.

---

## 1. Первый вход и защита сервера

Хостер пришлёт IP и пароль root. На Windows 10/11 SSH уже встроен в PowerShell.

**1.1. Вход и обновление** (с вашего компьютера):

```bash
ssh root@IP
```

На сервере:

```bash
apt update && apt upgrade -y
timedatectl set-timezone Europe/Moscow     # или ваш часовой пояс; время в логах будет понятнее
timedatectl                               # «System clock synchronized: yes»
```

**1.2. Отдельный пользователь.** Программу не стоит запускать от root.

```bash
adduser at                 # задайте пароль, остальные вопросы — Enter
usermod -aG sudo at
```

**1.3. Вход по ключу.** На **вашем компьютере** (не на сервере):

```powershell
# Windows PowerShell
ssh-keygen -t ed25519          # Enter на всё, можно задать пароль ключа
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh at@IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

```bash
# Linux / macOS
ssh-keygen -t ed25519
ssh-copy-id at@IP
```

Проверьте в **новом окне**: `ssh at@IP` должен пустить без пароля пользователя.

**1.4. Запрет входа по паролю и под root.**

> ⚠️ Делайте это **только после** того, как вход по ключу из шага 1.3 сработал. Иначе вы закроете себе доступ, и останется только веб-консоль хостера.

```bash
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
PermitRootLogin no
EOF
sudo systemctl restart ssh
```

Не закрывая текущее окно, проверьте в новом: `ssh at@IP` пускает, а `ssh root@IP` — нет.

**1.5. Firewall.** Программе входящие соединения не нужны, открыт только SSH:

```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status            # Status: active, 22/tcp ALLOW
```

**1.6. Автоматические обновления безопасности:**

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades   # ответьте «Yes»
```

Дальше всё делается под пользователем `at`: заходите `ssh at@IP`, а не через `su`. Это важно для автозапуска (раздел 6).

---

## 2. Swap для сборки

Компилятору Rust нужно ~1 ГБ памяти. Если на сервере 1 ГБ и меньше, добавьте swap:

```bash
free -m                    # строка Mem: total
swapon --show              # если уже есть swap ≥ 1 ГБ — этот раздел пропустите
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Если `fallocate` пишет `Text file busy`, swap-файл уже есть и включён: ничего делать не нужно.

---

## 3. Установка autoticket

```bash
sudo apt install -y build-essential git curl pkg-config
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env
rustc --version            # нужен 1.88 или новее

git clone https://github.com/VayoletViva/autoticket.git ~/autoticket
cd ~/autoticket
cargo install --path . -j1         # 3–10 минут; -j1 бережёт память
autoticket --version
```

`cargo install` кладёт программу в `~/.cargo/bin/autoticket`. Этот путь и запомнит автозапуск, поэтому папку `~/autoticket` с исходниками можно не трогать при обновлениях (раздел 8).

OpenSSL ставить не нужно: программа использует rustls.

---

## 4. Первый запуск: autoticket setup

Если программа уже настроена у вас дома, проще всего пройти мастер заново, а не копировать файл (секреты не окажутся в истории команд и в переписке).

```bash
autoticket setup
```

Вопросы те же, что на компьютере ([INSTALL.md, раздел 7](INSTALL.md#7-первый-запуск-autoticket-setup)). Пароль, токены и cookie вставляются **только в ответ на вопрос мастера** (символы не отображаются), а не в командную строку. Вставка в терминал: правая кнопка мыши (PowerShell) или Ctrl+Shift+V.

Если вы меняли пути API в домашнем `config.toml`, ответьте `y` на «Настроить пути API сейчас?» и введите те же значения. Можно и перенести файл целиком, но тогда его нужно передать по `scp`, а не через мессенджер:

```powershell
# с вашего Windows-компьютера
scp $env:APPDATA\autoticket\config\config.toml at@IP:/tmp/config.toml
```

```bash
# на сервере
mkdir -p ~/.config/autoticket && mv /tmp/config.toml ~/.config/autoticket/ && chmod 600 ~/.config/autoticket/config.toml
```

Где что лежит:

```bash
autoticket paths
```

```
config: /home/at/.config/autoticket/config.toml
сессия: /home/at/.config/autoticket/session.json
логи:   /home/at/.local/share/autoticket/logs
замеры: /home/at/.local/share/autoticket/claims.csv
```

Проверьте права: у `config.toml` и `session.json` должно быть `-rw-------`.

```bash
ls -l ~/.config/autoticket/
autoticket test-notify       # в Telegram придёт тестовое сообщение
```

---

## 5. Сессия при входе через Telegram

Если на сайт вы входите кнопкой «Войти через Telegram», программе нужна строка `Cookie` из браузера ([INSTALL.md, раздел 6.6](INSTALL.md#66-сайт-со-входом-через-telegram-войти-через-telegram)). На VPS есть одна особенность: запросы теперь идут с **IP сервера**, а не с вашего домашнего.

**Вариант А — просто перенести cookie.** Возьмите строку `Cookie` в браузере у себя дома, как в INSTALL.md, и вставьте её в `autoticket setup` на сервере. Затем:

```bash
timeout 15 autoticket run
```

Если в выводе нет `вход истёк или отклонён сервером (HTTP 401)` и есть `autoticket запущен`, всё работает. Остановите (или дождитесь timeout) и переходите к разделу 6.

**Вариант Б — войти «с IP сервера».** Нужен, если сайт привязывает сессию к IP и вариант А сразу даёт 401. Браузер ходит в интернет через сервер по SSH-туннелю, поэтому сайт видит IP VPS.

1. На вашем компьютере откройте туннель и **не закрывайте окно**:

   ```powershell
   ssh -D 1080 -N at@IP
   ```

2. Откройте браузер с отдельным профилем, настроенным на туннель:
   - **Firefox:** создайте профиль (`about:profiles` → «Создать»), в нём «Настройки» → «Параметры сети» → «Настроить…» → «Ручная настройка прокси»: узел SOCKS `127.0.0.1`, порт `1080`, SOCKS v5, и отметьте **«Отправлять DNS-запросы через прокси при использовании SOCKS v5»**.
   - **Chrome / Edge** (Windows, одна строка в PowerShell):

     ```powershell
     & "C:\Program Files\Google\Chrome\Application\chrome.exe" --proxy-server="socks5://127.0.0.1:1080" --user-data-dir="$env:TEMP\autoticket-vps"
     ```

3. Проверьте, что туннель работает: откройте `https://ipinfo.io` — там должен быть IP вашего VPS.
4. Войдите на сайт через Telegram, откройте список тикетов, F12 → Network → запрос списка → Request Headers и скопируйте **всю** строку `Cookie`. Скопируйте также строку `User-Agent`.
5. На сервере выполните `autoticket setup`: способ `2`, вставьте cookie, имя заголовка `Cookie`, схему оставьте пустой.
6. Добавьте User-Agent этого браузера в `~/.config/autoticket/config.toml` (если секции ещё нет):

   ```toml
   [helpdesk.extra_headers]
   "User-Agent" = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) …строка из шага 4…"
   ```

7. Закройте окно браузера, **не нажимая «Выйти»** на сайте, потом закройте туннель (Ctrl+C).

После этого программа сама держит сессию и сохраняет обновлённые сервером cookie в `session.json`.

---

## 6. Автозапуск

```bash
autoticket install-autostart
```

Команда создаёт пользовательскую службу systemd `~/.config/systemd/user/autoticket.service` и выполняет:

```bash
systemctl --user daemon-reload
systemctl --user enable --now autoticket.service
loginctl enable-linger $USER
```

`enable-linger` нужен, чтобы служба стартовала **после перезагрузки сервера без вашего входа по SSH**. Ожидаемый вывод:

```
Создан /home/at/.config/systemd/user/autoticket.service
Автозапуск включён. Проверка: systemctl --user status autoticket; логи: journalctl --user -u autoticket -f
```

Если напечатано «Не всё получилось сделать автоматически», выполните показанные команды вручную. Если `loginctl enable-linger` отказывает в доступе, выполните `sudo loginctl enable-linger at`.

Проверка и управление:

```bash
systemctl --user status autoticket        # active (running)
journalctl --user -u autoticket -f        # лог в реальном времени (Ctrl+C — выйти)
loginctl show-user at -p Linger           # Linger=yes
systemctl --user restart autoticket       # после autoticket setup или правки config.toml
```

**Проверка после перезагрузки (сделайте один раз):**

```bash
sudo reboot
```

Подождите пару минут, зайдите `ssh at@IP` и выполните `systemctl --user status autoticket`. В `journalctl --user -u autoticket` должна быть строка `autoticket запущен: …` со временем после перезагрузки.

---

## 7. Замер времени захвата

```bash
autoticket bench                                     # запросы к списку тикетов с вашим входом, тикеты не берутся
autoticket bench --url https://bot.alibarda-ru.ru/   # то же без авторизации, к главной странице
```

Смотрите строку «тёплое соединение»: это нижняя граница времени захвата. Дома было ~250 мс; на VPS рядом с сервером ожидается порядка 1–5 мс плюс время работы самого сервера.

Реальные захваты видны в сообщении бота (`Время захвата: … мс`) и в файле замеров:

```bash
tail -n 20 ~/.local/share/autoticket/claims.csv     # колонка claim_rtt_ms
```

Учтите: «время захвата» не включает время до обнаружения тикета, а оно зависит от интервала опроса (`poll_interval_ms`, по умолчанию 1000 мс, минимум 250). Его частоту согласуйте с работодателем: программа не должна нагружать техподдержку чаще, чем нужно.

---

## 8. Обновление

```bash
cd ~/autoticket
git pull
cargo install --path . -j1 --force
systemctl --user restart autoticket
journalctl --user -u autoticket -n 20     # строка «autoticket запущен» с новым временем
```

Настройки и сессия при обновлении сохраняются.

---

## 9. Безопасность и обслуживание

- Секреты (пароль, токены, cookie) вводите только в мастер `autoticket setup`. Не передавайте их аргументами команд и не пишите в `echo`: они останутся в `~/.bash_history`.
- `config.toml` и `session.json` должны иметь права `-rw-------` (`ls -l ~/.config/autoticket/`). Если права шире: `chmod 600 ~/.config/autoticket/*`.
- Не публикуйте папку `~/.config/autoticket` и не кладите её в git.
- Хостер может перезагрузить сервер для обслуживания. Благодаря linger программа поднимется сама. Если бот перестал присылать сообщения — зайдите и посмотрите `journalctl --user -u autoticket -n 50`.
- Раз в месяц: `sudo apt update && sudo apt upgrade -y` и при необходимости `sudo reboot` (обновления безопасности ставятся автоматически, но ядро применяется только после перезагрузки).

---

## 10. Типичные проблемы

| Симптом | Что делать |
|---|---|
| Сборка падает: `Killed`, `signal: 9` | Мало памяти: включите swap (раздел 2) и соберите с `-j1` |
| `linker 'cc' not found` | `sudo apt install -y build-essential` |
| `autoticket: command not found` | `source ~/.cargo/env` или перезайдите по SSH |
| `вход истёк или отклонён сервером (HTTP 401)` сразу после переноса cookie | Сессия привязана к IP или User-Agent: раздел 5, вариант Б |
| `systemctl --user` пишет `Failed to connect to bus` | Вы зашли через `su`/`sudo -i`. Выйдите и зайдите напрямую `ssh at@IP`. На OpenVZ/LXC user-systemd может не быть совсем — нужен KVM-сервер |
| Служба не стартует или сразу останавливается | `journalctl --user -u autoticket -n 50`. Код 78 — нет или ошибка `config.toml`: выполните `autoticket setup` |
| После перезагрузки служба не запущена | `loginctl show-user at -p Linger` должно быть `Linger=yes`, иначе `sudo loginctl enable-linger at` |
| `bench` показывает десятки миллисекунд | VPS не в том городе или сеть хостера идёт в обход: сравните `ping` (раздел 0) и выберите другую локацию |

Остальные ошибки и их значения — в [INSTALL.md, раздел 13](INSTALL.md#13-проблемы-и-их-решения).
