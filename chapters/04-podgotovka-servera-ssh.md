# Глава 4. Подготовка сервера: SSH и базовая гигиена

## Первый вход по SSH

С поставщика VPS вы получите:

- **IP-адрес**;
- логин (часто `root` или пользователь с `sudo`);
- пароль **или** рекомендацию входить по **SSH-ключу**.

С вашего компьютера (Linux/macOS):

```bash
ssh root@ВАШ_IP
```

Windows: **PowerShell**, **Windows Terminal**, или PuTTY.

### SSH-ключ (рекомендуется)

На своём ПК:

```bash
ssh-keygen -t ed25519 -C "ваш_email@example.com"
```

Скопируйте публичный ключ на сервер:

```bash
ssh-copy-id root@ВАШ_IP
```

Затем в `/etc/ssh/sshd_config` (осторожно!) можно отключить вход по паролю, оставив только ключи — **только после проверки**, что вход по ключу работает.

## Обновление системы

**Debian/Ubuntu:**

```bash
apt update && apt full-upgrade -y
```

Перезагрузка при обновлении ядра:

```bash
reboot
```

## Часовой пояс и время

Точное время важно для TLS и логов:

```bash
timedatectl set-timezone Europe/Moscow
timedatectl status
```

## Создание отдельного пользователя (опционально)

```bash
adduser ejabber
usermod -aG sudo ejabber
```

Дальше вход под этим пользователем и `sudo` для администрирования — привычная практика вместо постоянной работы от root.

## Синхронизация времени

Обычно **systemd-timesyncd** или **chrony** уже включены; проверьте `timedatectl` — **NTP synchronized: yes**.

## Имя хоста (hostname)

Удобно задать осмысленное имя:

```bash
hostnamectl set-hostname xmpp
```

В `/etc/hosts` должна быть строка с `127.0.1.1 xmpp` или сопоставление с вашим FQDN — зависит от дистрибутива; для ejabberd критичнее **DNS в интернете**, чем локальный hosts.

## Что дальше

Установка ejabberd — [Глава 5](05-ustanovka-ejabberd.md).
