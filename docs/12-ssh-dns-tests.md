# Tag 12: SSH- und DNS-Tests

## Ziel
Fernzugriff per SSH von CLIENT01 auf UBUNTU01 testen und die Namensauflösung von UBUNTU01 prüfen.

## 1. SSH-Dienst prüfen
`ssh.service` war inaktiv, `ssh.socket` war aktiv und lauschte auf Port 22. Der Dienst wird erst bei einer Verbindung gestartet.

![SSH-Status](../12-ubuntu-ssh-status.png.png) 
![SSH-Socket](../12-ubuntu-ssh-socket.png)

## 2. SSH-Verbindung von CLIENT01
Auf CLIENT01 (angemeldet als LAB\abecker):

```
ssh labadmin@192.168.10.101
```

Die Anmeldung war erfolgreich. `hostname` zeigt ubuntu01, `whoami` zeigt labadmin.

![Verbindung 1](../12-ssh-verbindung-1.png)
![Verbindung 2](../12-ssh-verbindung-2.png)

## 3. DNS-Test und Fehlersuche
UBUNTU01 nutzt 192.168.10.10 als DNS-Server.

![DNS-Status](../12-ubuntu-dns-status.png)

Problem 1: `dc01.lab.local` wurde erst aufgelöst, nachdem die Suchdomäne vorübergehend gesetzt war (`sudo resolvectl domain enp0s3 lab.local`).

Problem 2: Neben 192.168.10.10 wurden auch die NAT-Adresse 10.0.3.15 und eine IPv6-Adresse zurückgegeben.

![DNS-Test vorher](../12-ubuntu-dns-test.png)

## 4. Lösung
Auf DC01 wurden die falschen Einträge gelöscht. Sie kamen zurück, weil der DNS-Server auf allen Adaptern lauschte.

![Einträge vorher](../12-dc01-dnsrecords-vorher.png)
![Einträge nachher](../12-dc01-dnsrecords-nachher.png)

Der DNS-Server lauscht jetzt nur auf der internen Adresse:

```
dnscmd /ResetListenAddresses 192.168.10.10
Restart-Service DNS
```

![Listening-Adresse](../12-dc01-dns-listening.png)

Auf UBUNTU01 wurde die Suchdomäne für enp0s3 dauerhaft in `/etc/netplan/00-installer-config.yaml` eingetragen:

```
nameservers:
  search: [lab.local]
```

Danach: `sudo netplan apply`

## Ergebnis
Die SSH-Verbindung von CLIENT01 zu UBUNTU01 funktioniert. `resolvectl query dc01.lab.local` liefert nur noch 192.168.10.10.

![DNS-Test nachher](../12-ubuntu-dns-test-nachher.png)
