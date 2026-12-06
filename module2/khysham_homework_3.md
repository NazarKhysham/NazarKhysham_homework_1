# Домашнє завдання №3 — Веб-протоколи та прикладний рівень

**Виконавець:** Назар Khysham  
**Дата виконання:** 06.12.2026  
**Середовище:** Ubuntu 24.04 у Docker, curl, OpenSSL, Python 3.12, Flask.

## Завдання 1. Аналіз HTTP-заголовків та статус-кодів

```bash
curl -I http://github.com
```

Результат:

```http
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://github.com/
```

Статус `301 Moved Permanently` означає постійне перенаправлення. Заголовок `Location` вказує на HTTPS-адресу GitHub. Перенаправлення забезпечує перехід до захищеного з'єднання. Версія протоколу початкової відповіді — HTTP/1.1.

Додаткова перевірка:

```bash
curl -I https://github.com
```

Фрагмент відповіді:

```http
HTTP/2 200
content-type: text/html; charset=utf-8
strict-transport-security: max-age=31536000; includeSubdomains; preload
server: github.com
```

Статус `200 OK` означає успішну обробку запиту. Заголовок Location відсутній, оскільки додаткового перенаправлення немає. Через HTTPS узгоджено HTTP/2.

## Завдання 2. Робота з методами HTTP

Для перевірки розгорнуто власне локальне API на Flask у Docker. Ресурси зберігаються в оперативній пам'яті сервера.

Команди встановлення та запуску:

```bash
apt install -y python3-flask
python3 -c 'from flask import Flask, request; app = Flask(__name__); items = []; app.add_url_rule("/items", "get", lambda: items, methods=["GET"]); app.add_url_rule("/items", "post", lambda: (items.append(request.get_json()) or items[-1], 201), methods=["POST"]); app.run(port=8000)' &
```

### Початковий GET

```bash
curl -i http://127.0.0.1:8000/items
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[]
```

### Створення ресурсу через POST

```bash
curl -i -X POST http://127.0.0.1:8000/items -H 'Content-Type: application/json' -d '{"title":"Homework 3"}'
```

```http
HTTP/1.1 201 CREATED
Content-Type: application/json

{"title":"Homework 3"}
```

Статус `201 Created` підтверджує успішне створення ресурсу.

### Повторний GET

```bash
curl -i http://127.0.0.1:8000/items
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"title":"Homework 3"}]
```

Повторний GET підтвердив, що ресурс дійсно збережено.

| Характеристика | GET | POST |
|---|---|---|
| Призначення | Отримання даних | Надсилання даних, зокрема створення ресурсу |
| Передача параметрів | Зазвичай у URL | Зазвичай у тілі запиту |
| Кешування | Відповіді можуть кешуватися відповідно до HTTP-заголовків | Зазвичай не кешуються; можливе за явно визначених умов кешування |
| Зміна стану | Не повинен змінювати стан ресурсу | Може змінювати стан ресурсу |
| Ідемпотентність | Так | Не гарантується |

## Завдання 3. Перевірка TLS-сертифіката

```bash
openssl s_client -connect github.com:443 -servername github.com </dev/null
```

Фрагмент фактичного результату:

```text
subject=CN = github.com
issuer=C = GB, O = Sectigo Limited, CN = Sectigo Public Server Authentication CA DV E36
Verification: OK
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Verify return code: 0 (ok)
```

- **Issuer:** Sectigo Public Server Authentication CA DV E36 (Sectigo Limited, GB).
- **Протокол:** TLSv1.3.
- **Cipher Suite:** TLS_AES_128_GCM_SHA256.
- **Термін дії сертифіката:** 30.10.2026–27.01.2027.

TLS 1.3 забезпечує захист даних під час передавання. Узгоджений набір шифрів використовує AES-128-GCM для автентифікованого шифрування та SHA-256 для функції виведення ключів. Код перевірки 0 підтверджує успішну перевірку ланцюжка сертифікатів OpenSSL.

## Завдання 4. Аналіз безпеки Cookies

Для аналізу використано заголовки Set-Cookie, отримані командою:

```bash
curl -I https://github.com
```

Фрагменти відповіді (значення Cookies приховано з міркувань безпеки):

```http
set-cookie: _gh_sess=[REDACTED]; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=[REDACTED]; expires=Mon, 06 Dec 2027 19:06:48 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Mon, 06 Dec 2027 19:06:48 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
```

| Cookie ID (назва) | HttpOnly | Secure | SameSite |
|---|---|---|---|
| `_gh_sess` | Так | Так | Lax |
| `_octo` | Ні | Так | Lax |
| `logged_in` | Так | Так | Lax |

**HttpOnly:** забороняє доступ до Cookie через JavaScript (`document.cookie`). Зменшує ризик викрадення сесійного Cookie під час XSS-атаки. Не усуває саму XSS-вразливість і не забороняє шкідливому скрипту виконувати запити від імені користувача.

**Secure:** обмежує передавання Cookie захищеним HTTPS-з'єднанням, зменшуючи ризик перехоплення через незашифрований HTTP.

**SameSite=Lax:** обмежує надсилання Cookie в міжсайтових запитах, зменшуючи ризик CSRF. Водночас допускає надсилання Cookie за певних переходів верхнього рівня з безпечними HTTP-методами.

## Завдання 5. Архітектурне моделювання онлайн-біржі

### Сценарій А — оновлення графіків цін у браузері

**Вибір: WebSocket (WSS).**

WebSocket підтримує постійне двостороннє з'єднання між браузером і сервером. Сервер може надсилати оновлення цін одразу після їх зміни, без повторних HTTP-запитів від клієнта. Це зменшує накладні витрати та затримку порівняно з регулярним опитуванням сервера. Браузер також може надсилати команди підписки на потрібні акції. WSS забезпечує захист з'єднання через TLS.

```text
Браузер <--- WebSocket (WSS) ---> Сервер біржі
```

### Сценарій Б — взаємодія внутрішніх мікросервісів

**Вибір: gRPC.**

gRPC використовує HTTP/2 та зазвичай Protocol Buffers для компактної бінарної серіалізації. HTTP/2 підтримує мультиплексування запитів через одне з'єднання, а gRPC — потокову передачу та строго типізовані контракти API. Це сприяє зменшенню накладних витрат і затримки між сервісами білінгу та обліку акцій. Для захисту внутрішнього обміну доцільно використовувати TLS або mTLS.

```text
Білінг <--- gRPC / HTTP/2 ---> Облік акцій
```

## Загальний висновок

Практично перевірено HTTP-заголовки, перенаправлення, методи GET і POST, TLS-сертифікат та атрибути Cookies. Для архітектури онлайн-біржі обґрунтовано використання WebSocket для оновлення цін у браузері та gRPC для внутрішньої взаємодії мікросервісів.
