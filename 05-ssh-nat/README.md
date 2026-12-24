# Работа 5. SSH и NAT

[← Работа 4. iBGP и eBGP](../04-bgp-ibgp-ebgp/README.md) · [Все работы](../README.md) · [Сборка образа](../image/README.md) · [Работа 6. ACL и изоляция VLAN →](../06-acl-vlan-isolation/README.md)

## Задание

1. Настроить SSH на каждом сетевом устройстве таким образом, чтобы с устройства SSH-Client можно было подключиться по SSH к любому устройству в рамках всех лабораторных работ.

> Коммутаторы, которые представлены в лаборатории EVE-NG, имеют прошивку, не поддерживающую SSH. Как решение - можно воспользоваться протоколом telnet или заменить образ cisco_L2 на поддерживающий SSH.

2. Настроить технологию NAT на роутерах C-RIP-10 и C-OSPF-5.

> В случае, если не включается сетевое устройство cisco - заменить данное устройство на микротик и настроить его.

## Отчёт

1. Настроить SSH на каждом сетевом устройстве таким образом, чтобы с устройства SSH-Client можно было подключиться по SSH к любому устройству в рамках всех лабораторных работ.

Подключение по TELNET с SSH-Client’а к коммутатору Switch-3:

![image.png](images/01.png)

Подключение по SSH с SSH-Client’а к роутеру Main-Router:

![image.png](images/02.png)

Подключение по SSH с SSH-Client’а к роутеру C-RIP-10:

![image.png](images/03.png)

Подключение по SSH с SSH-Client’а к роутеру C-OSPF-5:

![image.png](images/04.png)

Подключение по SSH с SSH-Client’а к роутеру C-iBGP-101:

![image.png](images/05.png)

2. Настроить технологию NAT на роутерах C-RIP-10 и C-OSPF-5.

Пинг 8.8.8.8 с коммутатора Switch-1:

![image.png](images/06.png)

Пинг 8.8.8.8 с роутера C-R-2-2:

![image.png](images/07.png)

Пинг 8.8.8.8 с роутера C-RIP-2:

![image.png](images/08.png)

Пинг 8.8.8.8 с роутера M-OSPF-2:

![image.png](images/09.png)

Пинг 8.8.8.8 с роутера C-iBGP-33:

![image.png](images/10.png)




---

[← Работа 4. iBGP и eBGP](../04-bgp-ibgp-ebgp/README.md) · [Все работы](../README.md) · [Работа 6. ACL и изоляция VLAN →](../06-acl-vlan-isolation/README.md)
