# Сети в Linux

		Настройка сети в Linux на виртуальных машинах.

## Оглавление

1. [Инстурмент Ipcalc](#part-1-инструмент-ipcalc)
2. [Статическая маршрутизация между двумя машинами](#part-2-статическая-маршутизация-между-двумя-машинами)
3. [Утилита iperf3](#part-3)
4. [Сетевой экран](#part-4)
5. [Статическая маршрутизация сети](#part-5)
6. [Динамическая настройка IP с помощью DHCP](#part-6)
7. [NAT](#part-7)
8. [Дополнительно. Знакомство с SSH Tunnels](#part-8)

## Отчет

`Прежде всего мы уставливаем ipcalc`

![p1.1](screenshots/1.1.png)


## Part 1. Инструмент Ipcalc
#### 1.1 Сети и маски
1. ![part1.1.1](screenshots/1.1.1.png)

`адрес сети: 192.167.38.54, 192.160.0.0`

2. ![part2](screenshots/1.1.2.png)

`перевод маски 255.255.255.0 в двоичную и префиксную запись`
- CIDR: /24
- Mask: 255.255.255.0
- binary mask: 11111111.11111111.11111111.00000000

![part21](screenshots/1.1.2s.png)
- CIDR: /15
- Mask: 255.254.0.0
- binary mask: 11111111.11111110.00000000.00000000

![part22](screenshots/1.1.2c.png)
- binary mask: 11111111.11111111.11111111.11110000

![part23](screenshots/1.1.3.png)
- max host 12.255.255.254
- min host 12.0.0.1

![part24](screenshots/1.1.3s.png)
- max host 12.167.38.254
- min host 12.167.38.1

![part24](screenshots/1.1.3x.png)
- max host 12.167.39.254
- min host 12.167.38.1

#### 1.2 localhost

![part31](screenshots/1.2.1.lO.png)

`вышеперечисленные, являются localhost`

![part32](screenshots/1.2.Not-loopback.png)

`не являются localhost, потому что не loopback`

![part41](screenshots/1.3.1.Private-IP.png)
`приватные IP`

![part42](screenshots/1.3.1.Publ-IP2.png)
![part43](screenshots/1.3.1Publ-IP.png)
`публчиные IP`

![part1.3](screenshots/1.3.2.Host-Min-Max.png)

- 10.10.0.2
- 10.10.10.10
- 10.10.1.255

## Part 2. Статическая маршрутизация между двумя машинами

![part2.1](screenshots/2.0.2.png)

![part2.1](screenshots/2.0.3.net1.png) ![part2.1](screenshots/2.0.3.net2.png)

> sudo cat /etc/netplan/..
![part2.1](screenshots/2.0.3.netpla1.png)
![part2.1](screenshots/2.0.3.netpla2.png)
> sudo netplan apply

![part2.1](screenshots/2.0.4%20netapply1.png)
![part2.1](screenshots/2.0.4%20netapply2.png)

![part2.1](screenshots/2.0.4%20ip-a1.png)
![part2.1](screenshots/2.0.4%20ip-a2.png)

#### 2.1 Добавление статического маршрута вручную

> ipp r add и пингуем.
![part2.1](screenshots/2.1.ip-r1.png)
![part2.1](screenshots/2.1.ip-r2.png)

#### 2.2 Добавление статического маршрута с сохранением
> чтобы сохранилось соединение между двумя машинами, мы делаем
![part2.1](screenshots/2.2.1.png) ![part2.1](screenshots/2.2.2.png)
> sudo netplan apply

> проверяем ping -c 3 ...
![part2.2](screenshots/2.2.ping1.png)
![part2.2](screenshots/2.2.ping2.png)

## Part 3. Утилита iperf3
#### 3.1. Скорость соединения
`Перевести и записать в отчёт: 8 Mbps в MB/s, 100 MB/s в Kbps, 1 Gbps в Mbps`

`8 Mbps = 1 MB/s`
`100 MB/s = 819200 Kbps`
`1 Gbps = 1024 Mbps`

#### 3.2 Утилита iperf3
Измерить скорость соединения между ws1 и ws2
![part3.2](screenshots/3.2.ws1.png) ![part3.2](screenshots/3.2.ws2.png)

## Part 4. Сетевой экран

#### 4.1. Утилита iptables

![part4.1](screenshots/4.1.1.ws1.png)
![part4.1](screenshots/4.1.1.ws2.png)
![part4.1](screenshots/4.1.2firewall1.png)
![part4.1](screenshots/4.1.2.firewall2.png)

`Правила выполняться сверху-вниз, следовательно, если правило запрета находиться выше оно срабатывает, а правило разрешения находящиеся ниже нет.`

#### 4.2. Утилита nmap

![part4.2](screenshots/4.2.1.nmap1.png)
![part4.2](screenshots/4.2.1.nmap2.png)
![part4.2](screenshots/4.2.1.nmapws1.png)

`сохраняем дампы машин`
![part4.2](screenshots/4.2.2.dump1.png)
![part4.2](screenshots/4.2.2.dump2.png)

## Part 5. Статическая маршрутизация сети

#### 5.1. Настройка адресов машин

> Настраиваем адаптеры для всех машин.
![part5.1](screenshots/5.1.1.png)
![part5.1](screenshots/5.1.2.png)
![part5.1](screenshots/5.1.1.ws11.png)

> netplan всех машин.
![part5.1](screenshots/5.1.r1.png)
![part5.1](screenshots/5.1.ws11.png)
![part5.1](screenshots/5.1.ws21.png)
![part5.1](screenshots/5.1.ws22.png)
![part5.1](screenshots/5.1.r2.png)
> sudo netplan apply

> Перезапуск сервиса сети и проверка адреса машин (ip -4 a):
![part5.1](screenshots/5.1.2.ws11.png)
![part5.1](screenshots/5.1.2.ws21.png)
![part5.1](screenshots/5.1.2.ws22.png)
![part5.1](screenshots/5.1.2.r1.png)
![part5.1](screenshots/5.1.2.r2.png)

> Пропингуем ws22 с ws21:
![part5.1](screenshots/5.1.2.ws22>ws21.png)

> Пропингуем r1 с ws11:
![part5.1](screenshots/5.1.2.r1>ws11.png)

#### 5.2. Включение переадресации IP-адресов

`Включение переадресации IP на роутерах с помощью команды sysctl -w net.ipv4.ip_forward=1:`
![part5.2](screenshots/5.2.1.r1.png)
![part5.2](screenshots/5.2.1.r2.png)

`Файл /etc/sysctl.conf с добавленной строкой net.ipv4.ip_forward = 1:`
![part5.2](screenshots/5.2.2.r1.png)
![part5.2](screenshots/5.2.2.r2.png)

#### 5.3. Установка маршрута по умолчанию

`Настраиваем маршрут по-умолчанию (шлюз) для рабочих станций. Для этого добавляем gateway4: ip роутера в файле конфигураций etc/netplan/00-installer-config.yaml`
![part5.2](screenshots/5.3.1.ws11.png)
![part5.2](screenshots/5.3.1.ws21.png)
![part5.2](screenshots/5.3.1.ws22.png)
> sudo netplan apply

`Вызовем ip r, чтобы показать, что маршрут добавился в таблицу маршрутизации`
![part5.2](screenshots/5.3.2.ws2.png)
![part5.2](screenshots/5.3.2.ws1.png)
![part5.2](screenshots/5.3.2.ws3.png)

`Пропингуем с ws11 роутер r2, пинг не пройдёт, т.к. роутер "не знает" куда вернуть ответ, при этом передача пакетов с машины осуществляется.`
![part5.3](screenshots/5.3.3.ws11.png)
![part5.3](screenshots/5.3.3.r2.tcpdump.png)

#### 5.4. Добавление статических маршрутов


`Добавить в роутеры r1 и r2 статические маршруты в файле конфигураций.`
> sudo vi /etc/netplan/00-installer-config.yaml

![part5.4](screenshots/5.4.1.r1.png)
![part5.4](screenshots/5.4.1.r2.png)
> sudo netplan apply

`С помощью ip r проверяем настройки на роутерах`
![part5.4](screenshots/5.4.2.r1.png)
![part5.4](screenshots/5.4.2.r2.png)

- Запустить команды на ws11

>ip r list 10.10.0.0/18 (не попадает под маршрут по-умолчанию)

>ip r list 0.0.0.0/0 (по-умолчанию)
![part5.4](screenshots/5.4.3.ws11.png)

#### 5.5 Построение списка маршрутизаторов

`Для установки утилиты на ws11 используем команду`

> sudo apt install traceroute

`Запустим на r1 команду дампа`

> tcpdump -tnv -i enp0s8

![part5.5](screenshots/5.5.1.r1.png)

`При помощи утилиты *traceroute* построим список маршрутизаторов на пути от ws11 до ws21.`
![part5.5](screenshots/5.5.1.ws11.png)

#### 5.6. Использование протокола ICMP при маршрутизации

`Запустим на r1 перехват сетевого трафика, проходящего через enp0s8 с помощью команды`
![part5.6](screenshots/5.6.1.r1.png)
`Пропингуем с ws11 несуществующий IP (например, 10.30.0.111) с помощью команды`
![part5.6](screenshots/5.6.1.ws11.png)

`Сохраняем дампы образов виртуальных машин`

![part5](screenshots/5.6.2.dump.png)

## Part 6. Динамическая настройка IP  с помощью DHCP

#### 6.1 Настройка службы DHCP на r2

> sudo apt-get install isc-dhcp-server

![part6](screenshots/6.1.install-dhcp.png)

`можем настроить в файле /etc/dhcp/dhcpd.conf конфигурацию службы DHCP`
> sudo vi /etc/dhcp/dhcpd.conf
![part6](screenshots/6.1-conf.png)

`Прописываем nameserver 8.8.8.8 в файл resolv.conf`
> sudo vi /etc/resolv.conf

![part6](screenshots/6.1.resolv.png)

- Перезагрузим службу DHCP

> systemctl restart isc-dhcp-server

![part6](screenshots/6.1.rstrt-dhcp.png)

- Проверяем статус службы

> sudo systemctl status isc-dhcp-server

![part6](screenshots/6.2.1.r1-status-dhcp.png)

`Изменим настройки машин ws21 и ws22 в файле конфигурации, чтобы сделать протокол DHCP активным. На каждой машине введём`

> sudo vi /etc/netplan/00-installer-config.yaml

![part6](screenshots/6.1.3.ws21.png)
![part6](screenshots/6.1.3.ws22.png)

> sudo netplan apply

> sudo systectl reboot 
- Проверяем адрес машин

![part6](screenshots/6.1.3.ws21-ip-a.png)
![part6](screenshots/6.1.3.ws22-ip-a.png)

`проверяем соединение ws22 > ws21`

![part6](screenshots/6.1.3.ws22>ws21-ping.png)

#### 6.2 Указать MAC-адреса

`Чтобы указать MAC-адрес у ws11, в файл etc/netplan/00-installer-config.yaml надо добавить строки: macaddress: 10:10:10:10:10:BA, dhcp4: true`

> sudo vi /etc/netplan/00-installer-config.yaml

![part6](screenshots/6.2.1.ws11.png)

> sudo netplan apply

- Выключаем машину

`настраиваем mac-address в VB`

![part6](screenshots/6.2.1.macaddress.png)

`Для второго роутера настраиваем dhcp также, но с жесткой привязкой к mac-адресу машины ws11`

> sudo apt-get install isc-dhcp-server

> sudo vi /etc/dhcp/dhcpd.conf

![part6](screenshots/6.2.1.r1-dhcp-conf.png)

> sudo vi /etc/resolv.conf

![part6](screenshots/6.2.1.r1-resolv.png)

![part6](screenshots/6.2.1.r1-dhcp-restart.png)

`перезапускаем dhcp утилиту`

![part6](screenshots/6.2.1.r1-status-dhcp.png)

`проверяем статус`

Смотрим какой адрес назначен для машины ws11

![part6](screenshots/6.2.1.ws11-ip-a.png)

`пропингуем соединение ws22 > ws11`

![part6](screenshots/6.2.1.ws22>ws11-ping.png)

#### 6.3 Обновление ip адреса с помощью команды sudo dhclient.

Проверяем IP до обновления

![part6](screenshots/6.3.1.ws11-ip-a.png)

Запросим с ws21 обновление ip адреса с помощью команды

> sudo dhclient -v

- -v - будет выведена дополнительная информация.

![part6](screenshots/6.3.2.dhclient-v.png)

![part6](screenshots/6.3.3.ip-a.dhclient-v.png)

> sudo dhclient -r

![part6](screenshots/6.3.4.ip-a.dhclient-r.png)

## Part 7. NAT

#### 7.1 В файле /etc/apache2/ports.conf на ws22 и r1 измени строку Listen 80 на Listen 0.0.0.0:80, то есть сделай сервер Apache2 общедоступным.

![part7](screenshots/7.1.ports-r2.png)

![part7](screenshots/7.1.ports-ws22.png)

#### Запусти веб-сервер Apache командой service apache2 start на ws22 и r1.

![part7](screenshots/7.1.apache2strt.png)

![part7](screenshots/7.1.apache2strt2.png)

#### 7.2 Добавь в фаервол, созданный по аналогии с фаерволом из Части 4, на r2 следующие правила:

- Удаление правил в таблице filter — iptables -F;
- Удаление правил в таблице «NAT» — iptables -F -t nat;
- Отбрасывать все маршрутизируемые пакеты — iptables --policy FORWARD DROP.`

![part7](screenshots/7.2.iptables1.png)

> sudo chmod +x /etc/firewall.sh

![part7](screenshots/7.2.chmod>bash1.png)

![part7](screenshots/7.2.ping-r1<ws22.png)

![part7](screenshots/7.2.ping-r1>ws22.png)

![part7](screenshots/7.2.4.firewall.png)

![part7](screenshots/7.2.5.ping-r1>ws22.png)

![part7](screenshots/7.2.5.ping-r1<ws22.png)

Добавляем в файл ещё два правила:

- Включаем SNAT, а именно маскирование всех локальных ip из локальной сети, находящейся за r2 (по обозначениям из Части 5 - сеть 10.20.0.0)

- Включаем DNAT на 8080 порт машины r2 и добавим к веб-серверу Apache, запущенному на ws22, доступ извне сети

![part7](screenshots/7.2.6.firewall.png)

![part7](screenshots/7.2.6.bash-firewall.png)

Проверяем соединение по TCP для SNAT, для этого с ws22 подключаемся к серверу Apache на r1 командой telnet [адрес] [порт]

![part7](screenshots/7.2.7.telnet.png)

Проверить подмену IP-адреса можно с помощью команды tcpdump - пингуем с машины ws22 роутер r1, в выводе tcpdump будет отображаться с какого адреса идет запрос - IP-адрес r2

![part7](screenshots/7.2.7.tcpdumpr1.png)

Проверяем соединение по TCP для DNAT, для этого с r1 подключаемся к серверу Apache на ws22 (обращаться по адресу r2 и порту 8080)

![part7](screenshots/7.2.7.telnetr1.png)

![part7](screenshots/7.dump.png)

## Part 8. Знакомство с SSH Tunnels

- Запуск веб-сервера Apache на ws22 только на localhost:

![part8](screenshots/8.1.ports-ws22.png)

- Воспользоваться Local TCP forwarding с ws21 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws21:

![part8](screenshots/8.1.ssh-L-telnet.png)

- Воспользоваться Remote TCP forwarding c ws11 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws11:

![part8](screenshots/8.2.ssh-R-telnet-ws11.png)
