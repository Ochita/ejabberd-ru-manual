# Глава 7. Конфигурация ejabberd (`ejabberd.yml`)

Файл **`/etc/ejabberd/ejabberd.yml`** — главная настройка. Синтаксис **YAML**: отступы пробелами, не табами. После каждого изменения проверяйте логи и при необходимости `ejabberdctl live` / статус.

> **Внимание:** ключи и секции в разных версиях ejabberd могут отличаться. Всегда сопоставляйте примеры с **вашим** файлом и [официальной документацией](https://docs.ejabberd.im/admin/configuration/) для вашей версии.

## 1. Имя узла Erlang (node name)

В начале файла часто задают:

```yaml
hosts:
  - "example.ru"
```

Это **виртуальные хосты XMPP** — домены, для которых сервер принимает JID `*@example.ru`.

Можно несколько:

```yaml
hosts:
  - "example.ru"
  - "chat.example.ru"
```

## 2. Язык логов и админка (если включена)

Параметры вроде `loglevel`, пути логов — по умолчанию обычно достаточно для старта.

## 3. Слушатели (listeners)

Нужны минимум:

- **c2s** — клиенты, порт **5222**;
- **s2s** — другие серверы, **5269**;
- опционально **HTTP** для BOSH/WebSocket — **5280**.

Пример **концептуальный** (не копируйте слепо — сверьте с шаблоном вашей версии):

```yaml
listen:
  -
    port: 5222
    ip: "::"
    module: ejabberd_c2s
    max_stanza_size: 262144
    shaper: c2s_shaper
    access: c2s
    starttls_required: true
  -
    port: 5269
    ip: "::"
    module: ejabberd_s2s_in
    max_stanza_size: 524288
  -
    port: 5280
    ip: "::"
    module: ejabberd_http
    request_handlers:
      "/admin": ejabberd_web_admin
      "/bosh": mod_bosh
      "/ws": ejabberd_http_ws
```

У старых конфигов может быть другой формат — откройте **дефолтный** `ejabberd.yml` из пакета.

## 4. TLS / сертификаты

Часто используют глобальный блок:

```yaml
define_macro:
  'CERTFILE': "/etc/letsencrypt/live/example.ru/fullchain.pem"
  'KEYFILE': "/etc/letsencrypt/live/example.ru/privkey.pem"

c2s_certfile: 'CERTFILE'
c2s_keyfile: 'KEYFILE'
# аналогично для s2s, если отдельные директивы поддерживаются вашей версией
```

Или параметры внутри `listen` — зависит от версии. После установки пакета прочитайте **комментарии в самом файле** — там часто всё расписано.

## 5. Аутентификация пользователей

По умолчанию — **внутренняя база** (Mnesia/SQLite/PostgreSQL в зависимости от сборки). Регистрация:

```bash
sudo ejabberdctl register alice example.ru СложныйПароль
```

Отключите **публичную регистрацию** через клиент (`mod_register`), если не хотите спама — это отдельная политика в секции `modules`.

## 6. Администратор

В ACL задают, кто админ:

```yaml
acl:
  admin:
    user:
      - "admin@example.ru"
```

Создайте пользователя `admin` и пропишите его JID. Доступ к **Web Admin** (если включён на 5280) тогда по HTTPS/TLS с учётом настроек.

## 7. Модули (`modules`)

Типичный набор:

- `mod_mam` — архив сообщений на сервере (если нужен);
- `mod_offline` — офлайн-сообщения;
- `mod_pubsub` — узлы публикации;
- `mod_vcard` — визитки;
- `mod_http_upload` — обмен файлами (нужен отдельный HTTPS endpoint и настройка).

Включайте постепенно: каждый модуль — поверхность для настройки и отладки.

## 8. Ограничение регистрации

Для личного сервера часто отключают анонимную регистрацию и создают пользователей вручную через `ejabberdctl register` или через защищённый сценарий.

## 9. Проверка конфигурации

```bash
sudo ejabberdctl check_config
```

(если команда доступна в вашей версии) или просмотр логов после `reload`.

Дальше — [Глава 8: DNS и firewall](08-dns-firewall.md).
