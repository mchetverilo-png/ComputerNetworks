# Домашнє завдання 4. Інфраструктура та мережі в DevOps

Виконав: Четверило Максим Олександрович

Виконував у Linux (Alpine 3.24, Docker Engine 29.10) з увімкненим VPN. Довгі ID і MAC-адресу контейнера скоротив

## Завдання 1. Таблиця маршрутизації

```bash
ip route
```

```
default via 192.168.77.1 dev eth0
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
192.168.77.0/24 dev eth0 proto kernel scope link src 192.168.77.14
```

Default route: `default via 192.168.77.1 dev eth0`  
Мережевий інтерфейс: `eth0`

Запис `default via 192.168.77.1` значить, що пакети, для яких немає окремого маршруту, відправляються на шлюз `192.168.77.1`, а він уже передає їх далі.

Система завжди бере найточніший маршрут. Наприклад, пакет на `172.17.0.5` піде в `docker0`, на `192.168.77.40` напряму через `eth0`, а для `8.8.8.8` нічого точнішого немає, тому він іде на шлюз

## Завдання 2. Ланцюги Firewall

```bash
sudo iptables -L -n
```

```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination
DOCKER-USER  all  --  0.0.0.0/0            0.0.0.0/0
DOCKER-FORWARD  all  --  0.0.0.0/0            0.0.0.0/0

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

Chain DOCKER (1 references)
target     prot opt source               destination
DROP       all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-BRIDGE (1 references)
target     prot opt source               destination
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-CT (1 references)
target     prot opt source               destination
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED

Chain DOCKER-FORWARD (1 references)
target     prot opt source               destination
DOCKER-CT  all  --  0.0.0.0/0            0.0.0.0/0
DOCKER-INTERNAL  all  --  0.0.0.0/0            0.0.0.0/0
DOCKER-BRIDGE  all  --  0.0.0.0/0            0.0.0.0/0
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-INTERNAL (1 references)
target     prot opt source               destination

Chain DOCKER-USER (1 references)
target     prot opt source               destination
```

Три основні ланцюги: INPUT, FORWARD і OUTPUT. Решту (`DOCKER`, `DOCKER-USER` і т.д.) додав Docker.

Default Policy для INPUT: ACCEPT, тобто все що не заборонено, пропускається.

Різниця в тому, кому призначений пакет. INPUT обробляє пакети до самої машини, наприклад коли хтось підключається до Docker API на 2376. FORWARD обробляє пакети, які йдуть через машину далі, наприклад до контейнера.

Хоч у FORWARD теж стоїть ACCEPT, до контейнерів просто так не потрапити. У ланцюзі `DOCKER` є правило DROP, і проходить тільки те, що відкрили через `-p`

## Завдання 3. Мережева ізоляція в Docker

```bash
docker run -d --name test-net nginx
docker inspect test-net
```

Секція NetworkSettings:

```json
"NetworkSettings": {
    "SandboxID": "2edc5ab02dcc...",
    "SandboxKey": "/var/run/docker/netns/2edc5ab02dcc",
    "Ports": {
        "80/tcp": null
    },
    "Networks": {
        "bridge": {
            "IPAMConfig": null,
            "Links": null,
            "Aliases": null,
            "DriverOpts": null,
            "GwPriority": 0,
            "NetworkID": "730dcb1973e5...",
            "EndpointID": "20cd335886e8...",
            "Gateway": "172.17.0.1",
            "IPAddress": "172.17.0.2",
            "MacAddress": "0e:3a:c5:xx:xx:xx",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "DNSNames": null
        }
    }
},
```

IPAddress: `172.17.0.2`  
Docker network: `bridge`

З інтернету цей IP недоступний, бо він приватний та існує тільки всередині хоста, роутери про нього не знають. Крім того, у контейнера свій network namespace, і порт 80 назовні не відкритий, це видно по `"80/tcp": null`. Сам контейнер в інтернет виходити може, через NAT хоста

## Завдання 4. Port Mapping та NAT

```bash
docker run -d -p 8080:80 --name web-server nginx
curl -I localhost:8080
```

```
HTTP/1.1 200 OK
Server: nginx/1.31.10
Date: Thu, 26 Nov 2026 23:03:14 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Thu, 19 Nov 2026 16:56:13 GMT
Connection: keep-alive
ETag: "6aff2a2d-380"
Accept-Ranges: bytes
```

Результат curl: 200 OK, відповів nginx з контейнера

```bash
sudo iptables -t nat -L -n
```

```
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
DOCKER_OUTPUT  all  --  0.0.0.0/0            127.0.0.11
DOCKER     all  --  0.0.0.0/0           !127.0.0.0/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
MASQUERADE  all  --  172.17.0.0/16        0.0.0.0/0
DOCKER_POSTROUTING  all  --  0.0.0.0/0            127.0.0.11

Chain DOCKER (2 references)
target     prot opt source               destination
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.17.0.3:80

Chain DOCKER_OUTPUT (1 references)
target     prot opt source               destination
DNAT       tcp  --  0.0.0.0/0            127.0.0.11           tcp dpt:53 to:127.0.0.11:45843
DNAT       udp  --  0.0.0.0/0            127.0.0.11           udp dpt:53 to:127.0.0.11:56499

Chain DOCKER_POSTROUTING (1 references)
target     prot opt source               destination
SNAT       tcp  --  127.0.0.11           0.0.0.0/0            tcp spt:45843 to::53
SNAT       udp  --  127.0.0.11           0.0.0.0/0            udp spt:56499 to::53
```

Результат iptables: `DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp dpt:8080 to:172.17.0.3:80`

Адреса закінчується на 3, бо `172.17.0.2` вже зайняв `test-net` з попереднього завдання.

Логіка така. Клієнт звертається на порт 8080 хоста. Правило DNAT міняє адресу призначення на `172.17.0.3:80`, і пакет іде через `docker0` в контейнер. Коли контейнер відповідає, система підставляє назад адресу хоста, тому клієнт думає що спілкувався з ним. Відкритий тільки один порт, до решти контейнера доступу немає.

Правило MASQUERADE працює в інший бік, коли контейнер сам виходить в інтернет. А `DOCKER_OUTPUT` це той самий DNS докера з портами 45843 і 56499, який був у домашньому завданні 2

## Завдання 5. Pod vs Service

1. Усі контейнери одного Pod мають спільний network namespace, тобто один IP і один `localhost`. Для мережі вони виглядають як кілька програм на одному комп'ютері. Через це два контейнери в Pod не можуть зайняти однаковий порт

2. IP у Pod тимчасовий, після перезапуску він буде інший. Ще Pod-ів зазвичай кілька, і незрозуміло до якого звертатись. Service дає одну постійну адресу та DNS-ім'я, а потрібні Pod-и знаходить сам по мітках

3. kube-proxy працює на кожній ноді і стежить, які Pod-и зараз є у сервісу. За цим списком він налаштовує правила iptables або IPVS, які перенаправляють запит з ClusterIP на один із Pod-ів. Це схоже на DNAT із завдання 4, тільки адрес кілька і вони оновлюються автоматично
