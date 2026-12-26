# Домашнє завдання 2. Транспортний рівень та служби мережі

Виконав: Четверило Максим Олександрович

Команди запускав у Linux (Alpine 3.24) з увімкненим VPN

## Завдання 1. Аналіз відкритих портів

```bash
ss -tuln
```

```
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port
udp   UNCONN 0      0         127.0.0.11:56499      0.0.0.0:*
tcp   LISTEN 0      4096      127.0.0.11:45843      0.0.0.0:*
tcp   LISTEN 0      4096               *:2376             *:*
```

Знайшов три порти:

- TCP 2376, стан LISTEN. Це Docker Engine API, доступний з усіх адрес
- TCP 45843, стан LISTEN. Це вбудований DNS докера, слухає тільки `127.0.0.11`
- UDP 56499, стан UNCONN. Той самий DNS, але по UDP

Список короткий, бо система мінімальна і в ній немає навіть SSH. Стан LISTEN є тільки в TCP, сокет чекає на підключення. В UDP підключень немає, тому там UNCONN, порт просто відкритий і приймає пакети.

Порти 45843 і 56499 випадкові. Програми звертаються на звичайний 53, а iptables перекидає запити на ці порти

## Завдання 2. Процеси, що слухають порти

```bash
sudo ss -tulpn
```

```
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
udp   UNCONN 0      0         127.0.0.11:56499      0.0.0.0:*
tcp   LISTEN 0      4096      127.0.0.11:45843      0.0.0.0:*
tcp   LISTEN 0      4096               *:2376             *:*    users:(("dockerd",pid=54,fd=4))
```

Процес: dockerd  
PID: 54  
Порт: 2376

Для портів 45843 і 56499 процес не показаний навіть із sudo. Їх теж відкрив Docker для свого DNS, але в просторі імен мережі контейнера, тому `ss` не може прив'язати їх до PID

## Завдання 3. Перевірка TCP-з'єднання

```bash
nc -vz google.com 80
```

```
Connection to google.com (192.178.24.110) 80 port [tcp/http] succeeded!
```

Тип з'єднання: TCP  
Порт: 80  
Результат: з'єднання встановлено

Спочатку `nc` дізнався адресу google.com через DNS, а потім пройшов handshake з портом 80. Ключ `-z` значить що дані не надсилаються, тільки перевіряється порт, а `-v` виводить результат на екран

## Завдання 4. TCP vs UDP

```bash
nc -vz 8.8.8.8 53
```

```
Connection to 8.8.8.8 53 port [tcp/domain] succeeded!
```

```bash
nc -u -vz 8.8.8.8 53
```

```
Connection to 8.8.8.8 53 port [udp/domain] succeeded!
```

На вигляд результат однаковий, але значить він різне. У TCP `succeeded` показує, що сервер відповів і з'єднання справді встановлено. В UDP немає handshake, `nc` просто відправив пакет і не отримав помилки, що порт закритий. Чи дійшов пакет, звідси невідомо.

Тобто TCP встановлює сесію і гарантує доставку, а UDP ні, зате він швидший. DNS тому переважно й працює по UDP: запит маленький і заради нього не варто робити handshake. На TCP він переходить, коли відповідь велика

## Завдання 5. DNS резолвінг

```bash
nslookup github.com
```

```
Server:		127.0.0.11
Address:	127.0.0.11#53

Non-authoritative answer:
Name:	github.com
Address: 140.82.121.4
```

```bash
dig github.com
```

```
; <<>> DiG 9.20.30 <<>> github.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24596
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;github.com.			IN	A

;; ANSWER SECTION:
github.com.		6	IN	A	140.82.121.4

;; Query time: 4 msec
;; SERVER: 127.0.0.11#53(127.0.0.11) (UDP)
;; WHEN: Thu Nov 26 23:02:40 UTC 2026
;; MSG SIZE  rcvd: 44
```

Домен: github.com  
IP: 140.82.121.4  
DNS сервер: 127.0.0.11

Сервер `127.0.0.11` це DNS докера, він передає запит далі. Через це у відповіді написано Non-authoritative answer: відповів не той сервер, який відповідає за домен, а проміжний. TTL 6 секунд, стільки ще відповідь буде в кеші. Статус NOERROR, тобто помилок немає
