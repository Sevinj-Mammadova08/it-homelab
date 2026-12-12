# Tag 7: Windows-11-Client (CLIENT01)

Datum: 11.12.-12.12.2026

## Ziel

Einen Windows-11-Client (CLIENT01) einrichten und prüfen, ob er von DC01 eine IP-Adresse per DHCP erhält und DC01 per DNS und Ping erreicht. Der Domänenbeitritt folgt an Tag 8.

## Umgebung

- DC01: Windows Server 2022, Domäne lab.local, DHCP und DNS
- CLIENT01: Windows 11 (64-bit), ISO win11-enterprise.iso (Microsoft Evaluation Center)
- 4096 MB RAM, 2 CPUs, virtuelle Festplatte 80 GB
- TPM 2.0, EFI und Secure Boot aktiviert
- Netzwerk: Adapter 1, internes Netzwerk homelab-net (kein NAT, kein Internet)

## Durchführung

### 1. VM CLIENT01 anlegen

In VirtualBox wurde die VM CLIENT01 mit den oben genannten Einstellungen angelegt und die Windows-11-ISO als optisches Laufwerk eingebunden.

### 2. Windows 11 installieren

Beim ersten Start konnte CLIENT01 nicht von der ISO booten, weil die Meldung "Press any key to boot from CD or DVD" verpasst wurde. Nach einem Reset und einem Tastendruck startete das Windows-Setup.

Einstellungen im Setup: Sprache English (United States), Tastatur US, Windows 11 Setup, Lizenzbedingungen akzeptiert. Als Ziel wurde "Disk 0 Unallocated Space" (80 GB) gewählt, die Partitionen legt das Setup selbst an.

![Windows Setup, Startbildschirm](../07-client-setup-start.png)

![Auswahl der Festplatte](../07-disk-selection.png)

Da CLIENT01 nur ein internes Netzwerk hat, gibt es keine Internetverbindung. Die Einrichtung wurde ohne Internet fortgesetzt und ein lokales Konto (labuser) angelegt. Danach erschien der Desktop.

![Desktop von CLIENT01](../07-client-desktop.png)

### 3. DC01 starten und IP-Adresse prüfen

DC01 wurde gestartet, weil dort der DHCP-Server läuft. Auf CLIENT01 in PowerShell: ipconfig /renew, danach ipconfig.

- IPv4-Adresse: 192.168.10.100
- Subnetzmaske: 255.255.255.0
- DNS-Suffix: lab.local
- Standardgateway: leer (im Netzwerkplan nicht vorgesehen)

Die Adresse liegt im DHCP-Bereich 192.168.10.100-200 aus Tag 6.

![ipconfig auf CLIENT01](../07-client-ipconfig.png)

### 4. DNS- und Ping-Test

- nslookup dc01.lab.local: Server DC01.lab.local, Address 192.168.10.10
- ping 192.168.10.10: 4 gesendet, 4 empfangen, 0 % Verlust

![ipconfig und nslookup](../07-client-nslookup.png)

![Ping zu DC01](../07-client-ping.png)

## Problem und Lösung

Problem: nslookup lieferte für dc01.lab.local neben 192.168.10.10 auch 10.0.3.15. Das ist die Adresse des NAT-Adapters von DC01. CLIENT01 hat keinen NAT-Adapter und kann sie nicht erreichen, das kann beim Domänenbeitritt Fehler verursachen. Der Eintrag war wieder vorhanden, obwohl er an Tag 5 gelöscht wurde.

Prüfung auf DC01 (PowerShell als Administrator):

Get-DnsServerResourceRecord -ZoneName lab.local -Name dc01 -RRType A

![A-Records von dc01 vor der Korrektur](../07-dc01-dnsrecords.png)

Es gab zwei A-Records (192.168.10.10 und 10.0.3.15). Der Eintrag mit 10.0.3.15 wurde gelöscht:

Remove-DnsServerResourceRecord -ZoneName lab.local -Name dc01 -RRType A -RecordData 10.0.3.15 -Force

Danach blieb nur 192.168.10.10 übrig.

![A-Record von dc01 nach der Korrektur](../07-dc01-dnsrecords-fixed.png)

Kontrolle auf CLIENT01: ipconfig /flushdns, danach nslookup dc01.lab.local. Es erscheint nur noch 192.168.10.10 (zusätzlich die IPv6-Adresse).

![nslookup nach der Korrektur](../07-client-nslookup-fixed.png)

## Ergebnis

- CLIENT01 mit Windows 11 ist installiert und startet
- CLIENT01 bekommt per DHCP die Adresse 192.168.10.100
- Die Namensauflösung von dc01.lab.local funktioniert
- Ping zu DC01 funktioniert
- Der störende A-Record 10.0.3.15 wurde entfernt

Nächster Schritt: Tag 8, Domänenbeitritt von CLIENT01 zu lab.local.
