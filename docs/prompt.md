# Промт-блок для нового чата (server-infra v1.0.2)

Вставьте блок ниже в начало чата с ассистентом.

## Контекст: server-infra (базовая инфраструктура) — v1.0.2

- Репозиторий: https://github.com/antonkar1612-web/server-infra
- Назначение: bash-скрипты установки ОС (hardening, Docker, fail2ban, UFW,
  SSH). Опционально — WireGuard. Код приложений сюда не входит.
- Скрипт `bootstrap.sh` v5:
  - вход по паролю: `ssh anton@<SERVER_IP>`;
  - SSH-ключи НЕ настраиваются (пользователь работает с разных мест);
  - `PermitRootLogin no`, `PasswordAuthentication yes`;
  - `anton` в группе sudo. **Пароль `anton` скрипт НЕ задаёт** —
    только предупреждает (`passwd -S`). Задайте `passwd anton`
    **до** reload SSH, иначе после `PermitRootLogin no` потеряете доступ;
  - идемпотентен: при повторном запуске предлагает использовать
    сохранённые значения из `/root/secrets/server-infra.env` (chmod 600),
    симлинк `./.env -> /root/secrets/server-infra.env`.
- Секреты: только `/root/secrets/`, никогда в Git. `.env.example` в репо.
- Лог: `/root/server-infra-bootstrap.log`, диагностика по шагам `Шаг X/5`.
- Теги: `v1.0.0` — первое успешное развёртывание;
  `v1.0.1` — пароль вместо ключей, umask 077;
  `v1.0.2` — фикс `OS_CODENAME`, флаг `INSTALL_WG`.

## Флаг INSTALL_WG

- `INSTALL_WG=yes` (по умолчанию) — ставит WireGuard: пакет, ключи,
  `/etc/wireguard/wg0.conf`, `wg-quick@wg0`, UFW `WG_PORT/udp`.
- `INSTALL_WG=yes` — ставит WireGuard. В текущем развёртывании на `forcibly`
  WG **установлен и активно используется** (split-tunnel для Telegram, Meta, ChatGPT;
  привязка к `109.172.92.118`).
- `INSTALL_WG=no` — шаг 5 полностью пропускается, UFW открывает только SSH.
- Пример: `sudo INSTALL_WG=no ./bootstrap.sh`.

## fail2ban (sshd jail)

- Дефолт Ubuntu 24.04: maxretry=5, findtime=10m, bantime=10m.
- Фон на порту 22: ~200 попыток входа за 10 минут, 3-4 IP в бане — норма.
- Риск при работе с разных мест: 5 опечаток с одного IP → бан 10 мин.
- Разбан: `fail2ban-client unban --all` (или с другого IP / через VNC
  провайдера).
- Смену SSH-порта не предлагать без явного запроса.

## Известные грабли

- `wg genkey > file` создаёт файл с umask 022 → оборачивать в
  `( umask 077; wg genkey > file )`.
- `ask` с пустым дефолтом требует 4-й параметр `optional` (SERVER_IP,
  автоопределение через ifconfig.me).
- **`SERVER_IP` при запуске указывайте вручную** — автоопределение через
  `ifconfig.me` может вернуть не тот адрес (актуально для VPS с
  несколькими IP; на `forcibly` доступны оба IP, WG работает через
  `109.172.92.118`).
- `exec > >(tee -a log)` склеивает промпты в логе — это нормально,
  диагностировать по `Шаг X/5`.
- `apparmor.postinst: [: Illegal number: yes` — известный баг Ubuntu
  24.04, к скрипту отношения не имеет.
- `OS_CODENAME: unbound variable` в v1.0.1 — фикс в v1.0.2 через
  `. /etc/os-release` + `VERSION_CODENAME`.

## Правила для ассистента

- Не предлагать: Python 3.14, Cohere, LangGraph, голые bash-скрипты
  вместо Docker, смену доступа к серверу с пароля на SSH-ключи (ключи
  используются только для Git/GitHub).
- При изменении скриптов сохранять идемпотентность и `bash -n`.
- Новые сервисы — по паттерну `server-services/services/<name>/` +
  блок в `docker-compose.yml`.
- Учитывать бесплатный лимит OpenRouter (50 запросов/день).


## Последовательность восстановления (Disaster Recovery)

Если сервер полностью потерян (чистая Ubuntu 24.04), выполнять строго по шагам:

1. Базовая ОС: вход под root (через VNC провайдера).
   apt update && apt install -y git curl

2. server-infra:
   git clone https://github.com/antonkar1612-web/server-infra
   cd server-infra
   sudo INSTALL_WG=yes ./bootstrap.sh
   (При запросе SERVER_IP указать 109.172.92.118. После завершения: passwd anton, затем systemctl reload ssh)

3. server-services:
   git clone https://github.com/antonkar1612-web/server-services

4. Восстановление секретов и WG:
   Если есть бэкап (через rclone или локальный архив):
   mkdir -p /var/backups/server-services
   rclone copy gdrive:server-backups /var/backups/server-services/
   tar -xzf /var/backups/server-services/files-*.tar.gz -C /
   (Это восстановит /root/secrets/ и /etc/wireguard/)

5. Если бэкапа /etc/wireguard/ НЕТ (настройка WG с нуля):
   # 1. Скрипты маршрутизации (привязка к 109.172.92.118)
   install -m 755 /root/server-services/scripts/wg-routing-*.sh /usr/local/sbin/
   
   # 2. Скрипты split-tunnel
   install -m 755 /root/server-services/scripts/update-wg-allowed-ips.sh /usr/local/bin/
   install -m 644 /root/server-services/scripts/chatgpt-ips.txt /usr/local/share/
   /usr/local/bin/update-wg-allowed-ips.sh
   
   # 3. Конфиг wg0.conf (добавить в [Interface])
   FwMark = 0x109
   PostUp = /usr/local/sbin/wg-routing-up.sh
   PostDown = /usr/local/sbin/wg-routing-down.sh
   systemctl restart wg-quick@wg0
   
   # 4. Cron для обновления IP
   (crontab -l 2>/dev/null; echo "0 4 * * * /usr/local/bin/update-wg-allowed-ips.sh >> /var/log/wg-allowed-ips.log 2>&1") | crontab -

6. Portainer:
   cd /root/server-services
   docker compose up -d

7. Проверка:
   bash /root/server-services/scripts/healthcheck.sh

8. Cron-задачи (если не восстановились из бэкапа):
   (crontab -l 2>/dev/null; echo "0 3 * * * /root/server-services/scripts/backup-all.sh >> /var/log/backup-all.log 2>&1") | crontab -
   (crontab -l 2>/dev/null; echo "30 3 * * * /root/server-services/scripts/backup-to-gdrive.sh >> /var/log/backup-gdrive.log 2>&1") | crontab -
   (crontab -l 2>/dev/null; echo "0 4 * * 0 /root/server-services/scripts/update-all.sh >> /var/log/update-all.log 2>&1") | crontab -
