# Работа 1. VLAN, VTP и DHCP

[Все работы](../README.md) · [Сборка образа](../image/README.md) · [Работа 2. IP-адресация и статическая маршрутизация →](../02-ip-addressing-static-routing/README.md)

## Задание

1. На любом из коммутаторов создать 7 виртуальных сетей (VLAN-10, VLAN-20, VLAN-30, VLAN-40, VLAN-50, VLAN-60, VLAN-70). 

  VLAN-70 это Management vlan. Компьютер в виде SSH-client необходимо добавить в этот VLAN. На самом компьютере назначить ip адрес из данного VLAN.
**Default login : root | password : eve@123**

2. На каждом коммутаторе необходимо выставить режимы портов и задать VLAN (access и trunk) порты в соответствии с предоставленной схемой.

3. Настроить обмен виртуальными сетями с помощью протокола VTP ver.3 (Primary server) на каждом из коммутаторов.

4. Между Switch и роутером (Router) настроить порты и переключить их в режим TRUNK.

5. На роутере Router, на интерфейсе, подключенном к коммутатору - создать subinterface, соответствующие созданным VLAN, назначить ip address для каждого subinterface - в виде 10.y.х.254, где х-номер VLAN, y- номер вашего варианта ip адреса

  Не забудьте после настройки включить созданные интерфейсы.

6. Настроить DHCP сервер для каждого VLAN c диапазоном адресов с 10 по 100 в соответствии с ip адресацией каждого VLAN.

7. На каждом коммутаторе назначить статические IP-адреса для VLAN-70 (используется сеть 70го VLAN), прописать Default GW.

## Отчёт

1. На любом из коммутаторов создать 7 виртуальных сетей (VLAN-10, VLAN-20, VLAN-30, VLAN-40, VLAN-50, VLAN-60, VLAN-70).

VLAN на коммутаторе Switch-1:

![image.png](images/01.png)

2. На каждом коммутаторе необходимо выставить режимы портов и задать VLAN (access и trunk) порты в соответствии с предоставленной схемой. Между Switch и роутером (Router) настроить порты и переключить их в режим TRUNK.

Интерфейсы коммутатора Switch-1:

![image.png](images/02.png)

Интерфейсы коммутатора Switch-2:

![image.png](images/03.png)

Интерфейсы коммутатора Switch-3:

![image.png](images/04.png)

Интерфейсы коммутатора Switch-4:

![image.png](images/05.png)

Интерфейсы коммутатора Switch-5:

![image.png](images/06.png)

3. Настроить обмен виртуальными сетями с помощью протокола VTP ver.3 (Primary server) на каждом из коммутаторов.

VTP на коммутаторе Switch-1:

![image.png](images/07.png)

VLAN на коммутаторе Switch-2:

![image.png](images/08.png)

VLAN на коммутаторе Switch-3:

![image.png](images/09.png)

VLAN на коммутаторе Switch-4:

![image.png](images/10.png)

VLAN на коммутаторе Switch-5:

![image.png](images/11.png)

4. На роутере Router, на интерфейсе, подключенном к коммутатору - создать subinterface, соответствующие созданным VLAN, назначить ip address для каждого subinterface - в виде 10.0.х.254, где х-номер VLAN. 

Сабинтерфейсы на Main-Router:



5. Настроить DHCP сервер для каждого VLAN c диапазоном адресов с 1 по 200 в соответствии с ip адресацией каждого VLAN.

Настройки адресов и DHCP-пулов на Main-Router:

![image.png](images/12.png)

![image.png](images/13.png)

Получение IP-адреса устройством из VLAN-10:

![image.png](images/14.png)

Получение IP-адреса устройством из VLAN-20:

![image.png](images/15.png)

Получение IP-адреса устройством из VLAN-30:

![image.png](images/16.png)

Получение IP-адреса устройством из VLAN-40:

![image.png](images/17.png)

Получение IP-адреса устройством из VLAN-50:

![image.png](images/18.png)

Получение IP-адреса устройством из VLAN-60:

![image.png](images/19.png)

6. На каждом коммутаторе назначить статические IP-адреса для VLAN-70 (используется сеть 70го VLAN), прописать Default GW.

Интерфейс 70 VLAN’а и дефолтный gateway на коммутаторе Switch-1:

![image.png](images/20.png)

Интерфейс 70 VLAN’а и дефолтный gateway на коммутаторе Switch-2:

![image.png](images/21.png)

Интерфейс 70 VLAN’а и дефолтный gateway на коммутаторе Switch-3:

![image.png](images/22.png)

Интерфейс 70 VLAN’а и дефолтный gateway на коммутаторе Switch-4:

![image.png](images/23.png)

Интерфейс 70 VLAN’а и дефолтный gateway на коммутаторе Switch-5:

![image.png](images/24.png)


---

[Все работы](../README.md) · [Работа 2. IP-адресация и статическая маршрутизация →](../02-ip-addressing-static-routing/README.md)
