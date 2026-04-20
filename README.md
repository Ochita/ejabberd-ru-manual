# Руководство: свой XMPP-сервер на ejabberd (VPS + домен)

Этот репозиторий — пошаговая инструкция для начинающих: от базовых понятий (домены, DNS, IP) до развёртывания **ejabberd** на VPS с собственным доменом, TLS и проверкой работы клиентов.

> **Важно:** в названии часто путают **ejabberd** (с буквой **d** на конце) и «ejabbered». Везде ниже речь о сервере **[ejabberd](https://www.ejabberd.im/)** — популярном XMPP-сервере на Erlang.

## Для кого это руководство

- Вы хотите **свой чат-сервер** по протоколу XMPP (Jabber), а не зависеть только от чужих облаков.
- Готовы **купить домен** и **арендовать VPS**, настроить DNS и SSH.
- Готовы читать длинные объяснения: сначала теория, потом практика.

## Оглавление

| № | Глава | О чём |
|---|--------|--------|
| 0 | [Введение и словарь](chapters/00-vvedenie-i-slovar.md) | Зачем XMPP, что такое ejabberd, термины |
| 1 | [Доменные имена и DNS](chapters/01-domeny-i-dns.md) | Домен, зона, записи A/AAAA/SRV/TXT, делегирование |
| 2 | [IP-стек и как устроен интернет](chapters/02-ip-stek-i-internet.md) | IPv4/IPv6, TCP/UDP, порты, NAT, брандмауэр |
| 3 | [VPS и домен в России](chapters/03-vps-i-domen-v-rossii.md) | Примеры: REG.RU, VK Cloud, Timeweb и др. |
| 4 | [Подготовка сервера: SSH и обновления](chapters/04-podgotovka-servera-ssh.md) | Первый вход, пользователь, обновления ОС |
| 5 | [Установка ejabberd](chapters/05-ustanovka-ejabberd.md) | Пакеты, сервис, каталоги конфигурации |
| 6 | [TLS-сертификаты (Let's Encrypt)](chapters/06-tls-sertifikaty.md) | Certbot, пути к ключам, автообновление |
| 7 | [Конфигурация ejabberd](chapters/07-konfiguracija-ejabberd.md) | `ejabberd.yml`, виртуальный хост, модули, админ |
| 8 | [DNS-записи для XMPP и firewall](chapters/08-dns-firewall.md) | SRV, приоритеты, открытие портов |
| 9 | [Клиенты и проверка](chapters/09-klienty-i-proverka.md) | Gajim, Conversations, тесты |
| 10 | [Решение проблем](chapters/10-troubleshooting.md) | Логи, типичные ошибки |
| Прим. A | [Сквозной пример: REG.RU + VK Cloud](chapters/appendix-polnyj-primer-primer-ru.md) | Пошагово на вымышленном `primer.ru` |
| Прим. B | [Docker вместо пакетов](chapters/appendix-docker-alternativa.md) | Официальный образ, порты |

## Быстрый маршрут «уже всё знаю»

1. VPS с публичным IPv4 (желательно и IPv6).
2. Домен, DNS у регистратора или облака (REG.RU, VK Cloud и т.д.).
3. Записи **A/AAAA** на `xmpp.example.com` (или ваш поддомен) → IP сервера.
4. Установка **ejabberd**, настройка **TLS** (Let's Encrypt).
5. Записи **SRV** для клиентов (опционально, но правильно).
6. Открыть порты **5222** (c2s), **5269** (s2s), при необходимости **5280** (BOSH/WebSocket).

Подробности — в главах выше.

## Лицензия текста

Текст руководства распространяется под [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — можно копировать и изменять с указанием источника и на тех же условиях.
