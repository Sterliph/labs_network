# Работа 4. iBGP и eBGP

[← Работа 3. RIP и OSPF](../03-rip-ospf-redistribution/README.md) · [Все работы](../README.md) · [Сборка образа](../image/README.md) · [Работа 5. SSH и NAT →](../05-ssh-nat/README.md)

## Задание

1. В зоне iBGP необходимо назначить на интерфейсы маршрутизаторов IP-адреса из сетей на **/24**.

2. Настроить Internal BGP в зоне iBGP.

3. Настроить External BGP между роутерами C-iBGP-102, Router, M-OSPF-10 и C-RIP-1.

> В случае, если не включается сетевое устройство cisco - заменить данное устройство на микротик и настроить его.

## Отчёт

1. В зоне iBGP необходимо назначить на интерфейсы маршрутизаторов IP-адреса из сетей на **/24**.

Интерфейсы на роутере C-iBGP-102:

![image.png](images/01.png)

Интерфейсы на роутере C-iBGP-15:

![image.png](images/02.png)

Интерфейсы на роутере C-iBGP-23:

![image.png](images/03.png)

Интерфейсы на роутере C-iBGP-33:

![image.png](images/04.png)

Интерфейсы на роутере C-iBGP-28:

![image.png](images/05.png)

Интерфейсы на роутере C-iBGP-101:

![image.png](images/06.png)

2. Настроить Internal BGP в зоне iBGP.

Трассировка от роутера C-iBGP-102 до роутера C-iBGP-23:

![image.png](images/07.png)

Трассировка от роутера C-iBGP-33 до роутера C-iBGP-102:

![image.png](images/08.png)

3. Настроить External BGP между роутерами C-iBGP-102, Router, M-OSPF-10 и C-RIP-1.

Трассировка от роутера C-iBGP-15 до роутера C-RIP-10:

![image.png](images/09.png)

Трассировка от роутера C-iBGP-28 до роутера C-OSPF-5:

![image.png](images/10.png)

Трассировка от роутера C-iBGP-101 до роутера C-R-2-3:

![image.png](images/11.png)

Трассировка от роутера С-iBGP-102 до компьютера PC19:

![image.png](images/12.png)


---

[← Работа 3. RIP и OSPF](../03-rip-ospf-redistribution/README.md) · [Все работы](../README.md) · [Работа 5. SSH и NAT →](../05-ssh-nat/README.md)
