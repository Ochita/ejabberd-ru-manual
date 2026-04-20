# Глава 5. Установка ejabberd

Инструкции ниже ориентированы на **Ubuntu/Debian** с официальным репозиторием **ProcessOne** или пакетами дистрибутива. Версии пакетов в репозитории дистрибутива могут отставать; для новых фич смотрите [документацию ejabberd](https://docs.ejabberd.im/).

## Вариант A: Пакет из репозитория ProcessOne (актуальные версии)

Актуальные команды (URL репозитория, имя файла с ключом, кодовое имя дистрибутива) **меняются**. Откройте раздел **Installation → Linux** в официальной документации:

- [https://docs.ejabberd.im/admin/installation/](https://docs.ejabberd.im/admin/installation/)

Типичная последовательность:

1. Установить `curl`, `gnupg` (или `gnupg2`).
2. Импортировать GPG-ключ ProcessOne и добавить строку `deb [signed-by=…] https://…` в `/etc/apt/sources.list.d/ejabberd.list` для **вашей** версии Ubuntu/Debian.
3. Выполнить:

```bash
sudo apt update
sudo apt install -y ejabberd
```

Не копируйте из старых статей в интернете — используйте только страницу установки выше или репозиторий [processone/ejabberd](https://github.com/processone/ejabberd).

## Вариант B: Пакет из репозитория дистрибутива

Проще, но версия может быть старее:

```bash
sudo apt update
sudo apt install -y ejabberd
```

## Сервис systemd

Проверка статуса:

```bash
sudo systemctl status ejabberd
sudo systemctl enable ejabberd
```

Логи:

```bash
sudo journalctl -u ejabberd -f
```

## Где лежат файлы (типично)

| Путь | Назначение |
|------|------------|
| `/etc/ejabberd/ejabberd.yml` | Основной конфиг (YAML). |
| `/var/log/ejabberd/` | Логи. |
| `/usr/sbin/ejabberdctl` | Утилита управления. |

После правок конфига:

```bash
sudo ejabberdctl reload
# или при серьёзных изменениях:
sudo systemctl restart ejabberd
```

## Первый запуск и админ

По умолчанию может быть задан пользователь администратора в конфиге или через `ejabberdctl register`. Это настраивается в [Главе 7](07-konfiguracija-ejabberd.md).

## Брандмауэр (напоминание)

Пока не настроен firewall — не оставляйте сервер без нужных правил надолго. Полный список портов — [Глава 8](08-dns-firewall.md).

Дальше — [Глава 6: TLS-сертификаты](06-tls-sertifikaty.md).
