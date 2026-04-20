# Глава 8. DNS-записи для XMPP и firewall

## 1. Обязательные A / AAAA

Укажите IP вашего VPS на том имени, с которым клиенты будут подключаться:

| Имя | Тип | Значение |
|-----|-----|----------|
| `example.ru` | A | `203.0.113.10` |
| `xmpp.example.ru` | A | тот же IP (если используете поддомен) |
| то же | AAAA | IPv6, если есть |

Если JID вида `user@example.ru`, клиенты резолвят **`example.ru`**, а не обязательно `xmpp.*`. Сертификат TLS и запись **SRV** должны быть согласованы с тем, **как клиенты находят сервер**.

## 2. Записи SRV (рекомендуется)

SRV говорит клиенту: «для сервиса XMPP на домене `example.ru` ходи на хост `xmpp.example.ru`, порт 5222».

### Client-to-server (c2s)

- Сервис: `_xmpp-client._tcp`
- Имя зоны: ваш домен (`example.ru`)
- Приоритет / вес / порт / целевой хост

Пример **концептуально** (в панели REG.RU / VK Cloud поля называются по-разному):

| Service | Protocol | Priority | Weight | Port | Target |
|---------|----------|----------|--------|------|--------|
| `_xmpp-client` | `_tcp` | 0 | 5 | 5222 | `xmpp.example.ru.` |

**Target** должен заканчиваться точкой в некоторых панелях — смотрите подсказки интерфейса.

### Server-to-server (s2s)

| Service | Protocol | Priority | Weight | Port | Target |
|---------|----------|----------|--------|------|--------|
| `_xmpp-server` | `_tcp` | 0 | 5 | 5269 | `xmpp.example.ru.` |

Если **нет SRV**, многие клиенты попытаются подключиться к **`example.ru` на порту 5222** напрямую — тогда **A/AAAA** должны быть на `example.ru`, либо вы явно задаёте сервер в клиенте.

## 3. Порты на сервере и в облаке

### Linux: ufw (простой вариант)

```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 5222/tcp
sudo ufw allow 5269/tcp
sudo ufw allow 5280/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

Порты 80/443 — для Let's Encrypt и/или веб-админки.

### Группы безопасности в VK Cloud / Yandex Cloud / Timeweb

В панели облака создайте правила **ingress**: разрешить перечисленные TCP-порты с `0.0.0.0/0` (и `::/0` для IPv6, если используете). SSH ограничьте своим IP, если возможно.

## 4. Проверка снаружи

С другой машины или через онлайн-проверку портов:

```bash
nc -vz xmpp.example.ru 5222
nc -vz xmpp.example.ru 5269
```

Проверка SRV:

```bash
dig SRV _xmpp-client._tcp.example.ru
dig SRV _xmpp-server._tcp.example.ru
```

Дальше — [Глава 9: Клиенты и проверка](09-klienty-i-proverka.md).
