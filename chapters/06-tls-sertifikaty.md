# Глава 6. TLS-сертификаты (Let's Encrypt)

Клиенты XMPP проверяют, что сервер **действительно** обслуживает **ваш домен** и что соединение шифруется. Для этого нужен сертификат, выданный доверенным центром (например **Let's Encrypt**).

## Условия

1. Домен в DNS указывает на ваш VPS (**A**/**AAAA**).
2. Порты **80** и/или **443** доступны с интернета (для HTTP-01 / TLS-ALPN-01), либо используется DNS-01 (сложнее для новичков).

## Certbot (рекомендуемый путь для новичков)

**Ubuntu/Debian:**

```bash
sudo apt install -y certbot
```

### HTTP-01 (нужен веб-сервер или standalone)

Если на 80 порту ничего нет, временно:

```bash
sudo systemctl stop ejabberd   # только если ejabberd занял 80 — обычно нет
sudo certbot certonly --standalone -d xmpp.example.ru -d example.ru
sudo systemctl start ejabberd
```

Чаще ставят **nginx** как frontend на 80/443 и проксируют, либо используют **webroot**. Для минимальной установки ejabberd часто достаточно **standalone** на свободном 80 порту в момент выпуска сертификата.

Сертификаты окажутся в:

- `/etc/letsencrypt/live/ВАШ_ДОМЕН/fullchain.pem`
- `/etc/letsencrypt/live/ВАШ_ДОМЕН/privkey.pem`

## Подключение сертификатов к ejabberd

В `ejabberd.yml` (имена опций могут слегка отличаться по версии — сверяйте с вашим файлом и [документацией](https://docs.ejabberd.im/admin/configuration/)) задают пути к `certfile` и `keyfile` для модулей `ejabberd_c2s`, `ejabberd_s2s`, при необходимости HTTP — см. [Глава 7](07-konfiguracija-ejabberd.md).

**Важно:** пользователь, от которого работает ejabberd, должен **читать** ключи. Обычно добавляют ejabberd в группу `ssl-cert` или настраивают ACL на `/etc/letsencrypt/archive` — аккуратно с правами, не оставляйте `privkey.pem` доступным всем.

Пример (концептуально):

```yaml
certfiles:
  - "/etc/letsencrypt/live/example.ru/fullchain.pem"
  - "/etc/letsencrypt/live/example.ru/privkey.pem"
```

Точный формат в вашей версии может использовать отдельные поля `certfile` / `keyfile` в секциях слушателей — откройте шаблонный `ejabberd.yml` после установки.

## Автообновление

Let's Encrypt выдаёт короткие сертификаты. Certbot ставит **timer** systemd:

```bash
sudo systemctl status certbot.timer
```

После обновления сертификатов ejabberd нужно **перезагрузить**, чтобы подхватить новые файлы:

Создайте hook `/etc/letsencrypt/renewal-hooks/deploy/reload-ejabberd.sh`:

```bash
#!/bin/sh
systemctl reload ejabberd
```

```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-ejabberd.sh
```

## Замечание про имя в сертификате

JID пользователей `user@example.ru` требует, чтобы TLS на c2s предъявлял сертификат, **валидный для `example.ru`** (или чтобы клиенты доверяли wildcard и т.д.). Если сертификат только на `xmpp.example.ru`, а JID на `example.ru` — возможны ошибки проверки; выпускайте **SAN** с несколькими именами или используйте согласованную схему доменов.

Дальше — [Глава 7: Конфигурация ejabberd](07-konfiguracija-ejabberd.md).
