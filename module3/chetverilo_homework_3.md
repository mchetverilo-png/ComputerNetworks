# Домашнє завдання 3. Веб-протоколи та прикладний рівень

Виконав: Четверило Максим Олександрович

Запити робив з Linux через VPN. Значення сесійних cookie скоротив

## Завдання 1. HTTP-заголовки та статус-коди

```bash
curl -I http://example.com
```

```
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 23:02:40 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Thu, 26 Nov 2026 17:29:13 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 7
cf-cache-status: HIT
CF-RAY: a60c85a83accfac4-AMS
alt-svc: h3=":443"; ma=86400
```

Статус-код 200 OK, тобто сторінка віддана нормально. Заголовка Location немає, бо example.com працює і по звичайному HTTP та нікуди не перекидає. Протокол HTTP/1.1.

Ще видно що відповів не сам сайт, а кеш Cloudflare (`cf-cache-status: HIT`)

Щоб показати редирект, взяв ще github.com:

```bash
curl -I http://github.com
```

```
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://github.com/
```

Тут уже 301 Moved Permanently, це постійний редирект. Location веде на `https://github.com/`, бо сайт працює тільки по HTTPS. Протокол теж HTTP/1.1

## Завдання 2. Методи HTTP

Зробив невелике API для нотаток на Python, воно працює локально на порту 3000. Основна частина коду:

```python
notes = [{"id": 1, "text": "перша нотатка"}]

class NotesApi(BaseHTTPRequestHandler):
    def do_GET(self):
        self.reply(200, notes)

    def do_POST(self):
        size = int(self.headers.get("Content-Length", 0))
        note = json.loads(self.rfile.read(size))
        note["id"] = notes[-1]["id"] + 1
        notes.append(note)
        self.reply(201, note)
```

Створюю нотатку:

```bash
curl -i -X POST -H "Content-Type: application/json" \
  -d '{"text":"купити квитки","author":"maksym"}' \
  http://127.0.0.1:3000/notes
```

```
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.14.4
Date: Sat, 26 Dec 2026 22:19:38 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 66

{"text": "купити квитки", "author": "maksym", "id": 2}
```

Дивлюсь список:

```bash
curl -i http://127.0.0.1:3000/notes
```

```
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Sat, 26 Dec 2026 22:19:38 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 116

[{"id": 1, "text": "перша нотатка"}, {"text": "купити квитки", "author": "maksym", "id": 2}]
```

При створенні сервер повернув 201 Created і саму нотатку вже з id. У списку вона теж з'явилась, значить збереглася.

GET потрібен щоб отримати дані. Параметри передаються прямо в адресі, наприклад `/notes?author=maksym`, відповідь може кешуватись. Скільки разів його не повторюй, на сервері нічого не зміниться.

POST створює щось нове, дані йдуть у тілі запиту і зазвичай не кешуються. Якщо відправити його двічі, буде дві однакові нотатки

## Завдання 3. Перевірка TLS-сертифіката

```bash
openssl s_client -connect github.com:443 -servername github.com
```

З виводу залишив головне:

```
Connecting to 140.82.121.4
depth=2 C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication Root E46
depth=1 C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
depth=0 CN=github.com
subject=CN=github.com
issuer=C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
Peer signature type: ecdsa_secp256r1_sha256
Peer Temp Key: X25519, 253 bits
Verification: OK
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
Server public key is 256 bit
```

Issuer: Sectigo Public Server Authentication CA DV E36 (Sectigo Limited)  
Протокол: TLSv1.3  
Cipher Suite: TLS_AES_128_GCM_SHA256

Назва шифру читається по частинах. AES_128 це шифрування з ключем 128 біт, GCM це режим, який заодно перевіряє чи дані не змінили, SHA256 це хеш-функція. Verification: OK значить що сертифікат справжній і не прострочений

## Завдання 4. Безпека cookies

```bash
curl -I https://github.com
```

Потрібні рядки з відповіді:

```
HTTP/2 200
strict-transport-security: max-age=31536000; includeSubdomains; preload
x-frame-options: deny
server: github.com
set-cookie: _gh_sess=...; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1...; expires=Fri, 26 Nov 2027 12:12:57 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Fri, 26 Nov 2027 12:12:57 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
x-github-edge-region: fra
```

GitHub ставить три cookie:

- `_gh_sess`, це сесія. HttpOnly, Secure, SameSite=Lax
- `_octo`, для аналітики. Secure, SameSite=Lax, без HttpOnly
- `logged_in`, чи користувач увійшов. HttpOnly, Secure, SameSite=Lax

HttpOnly захищає від крадіжки cookie через XSS. Якщо на сторінку потрапить чужий скрипт, він не зможе прочитати таку cookie через `document.cookie`. У `_octo` цього атрибута немає, мабуть тому що її читає скрипт аналітики.

Secure дозволяє надсилати cookie тільки по HTTPS. Інакше її можна було б перехопити, наприклад у відкритому Wi-Fi

## Завдання 5. Архітектурне моделювання

Сценарій А, графіки цін у браузері: WebSocket

Ціни змінюються щосекунди, і про зміну першим знає сервер. З REST браузеру довелось би весь час питати, чи є щось нове, і більшість запитів були б зайві. WebSocket відкриває одне з'єднання, і сервер сам надсилає ціну, щойно вона змінилась. До того ж браузери його підтримують без додаткових бібліотек

Сценарій Б, білінг і облік: gRPC

Тут спілкуються два сервери, браузера немає. gRPC передає дані в бінарному форматі Protobuf, він менший за JSON і швидше обробляється. Працює поверх HTTP/2, тому багато запитів ідуть в одному з'єднанні. Ще є файл `.proto`, де описано всі поля, і якщо сервіси не збігаються по формату, це видно ще при збірці. REST теж працював би, але затримка була б більша
