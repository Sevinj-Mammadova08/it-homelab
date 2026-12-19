# Tag 11: Ubuntu Server

## 1. Ziel

An Tag 11 habe ich einen Linux-Server (Ubuntu Server) als virtuelle Maschine installiert und in das Netzwerk des Home Labs eingebunden. Danach habe ich geprüft, ob der Server eine IP-Adresse vom DHCP-Server DC01 bekommt und DC01 erreicht.

## 2. Vorbereitung

Auf ubuntu.com habe ich das ISO-Image von Ubuntu Server 26.04.1 LTS heruntergeladen und im Ordner Homelab\ISO gespeichert.

## 3. Virtuelle Maschine UBUNTU01

In VirtualBox habe ich die VM UBUNTU01 mit diesen Einstellungen angelegt:

- Typ: Linux, Ubuntu (64-bit)
- Arbeitsspeicher: 2048 MB
- Prozessoren: 2 CPUs
- Festplatte: 25 GB (VDI)
- Adapter 1: Internes Netzwerk homelab-net (gleiches Netz wie DC01 und CLIENT01)
- Adapter 2: NAT (Internetzugang für Updates)

Die automatische Installation von VirtualBox (Unattended Installation) habe ich ausgeschaltet, damit ich die Installation selbst durchführen kann.

![VM UBUNTU01 in VirtualBox](../11-ubuntu-vm.png.png)

## 4. Installation

Die Installation habe ich im Text-Installer von Ubuntu Server durchgeführt:

- Sprache: English, Tastatur: English (US)
- Installationstyp: Ubuntu Server
- Netzwerk: Beide Adapter haben per DHCP eine Adresse erhalten (internes Netz 192.168.10.x, NAT 10.0.3.15)
- Partitionierung: ganze Festplatte, Standard-Layout mit LVM, ohne Verschlüsselung
- Servername: ubuntu01, Benutzer: labadmin
- Ubuntu Pro: übersprungen
- OpenSSH-Server: installiert (wird an Tag 12 für SSH genutzt)
- Zusätzliche Server-Snaps: keine

Nach der Installation habe ich das ISO-Image aus dem virtuellen Laufwerk entfernt, damit die VM von der Festplatte startet.

## 5. Überprüfung

### 5.1 IP-Adressen

Nach der Anmeldung als labadmin habe ich die Netzwerkadressen angezeigt:

```
ip -br a
```

Ergebnis:

- enp0s3 (internes Netzwerk): 192.168.10.102/24, per DHCP von DC01 vergeben
- enp0s8 (NAT): 10.0.3.15/24

Hinweis: Der Installer zeigte für enp0s3 zuerst 192.168.10.101. Nach dem Neustart hat der DHCP-Server die Adresse 192.168.10.102 aus dem Scope vergeben. Eine Änderung der Adresse ist bei DHCP normal.

![IP-Adressen von UBUNTU01](../11-ubuntu-ip-a.png)

### 5.2 Verbindung zu DC01

Mit ping habe ich geprüft, ob UBUNTU01 den Domänencontroller erreicht:

```
ping -c 4 192.168.10.10
```

Ergebnis: 4 Pakete gesendet, 4 empfangen, 0 % Paketverlust.

![Ping von UBUNTU01 zu DC01](../11-ubuntu-ping-dc01.png)

### 5.3 Systeminformationen

```
hostnamectl
```

Ergebnis: Static hostname ubuntu01, Operating System Ubuntu 26.04.1 LTS, Kernel Linux 7.0.0-48-generic, Virtualization oracle.

![Systeminformationen von UBUNTU01](../11-ubuntu-hostnamectl.png)

## 6. Ergebnis

Ubuntu Server 26.04.1 LTS läuft als VM UBUNTU01 im Home Lab. Der Server bekommt seine Adresse im internen Netzwerk per DHCP von DC01 und erreicht DC01 per ping. OpenSSH ist installiert. An Tag 12 teste ich SSH und DNS.
