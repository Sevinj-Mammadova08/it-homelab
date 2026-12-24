# Tag 14: Snapshots, Tests und Troubleshooting

## Snapshots
Vor den Tests habe ich alle drei VMs (DC01, CLIENT01, UBUNTU01) heruntergefahren und jeweils den Snapshot "Tag14-vor-Tests" erstellt.

![Snapshots](../14-snapshots.png.png) 

## Test 1: Dienste auf DC01
Befehl: Get-Service NTDS,DNS,DHCPServer

Ergebnis: Alle drei Dienste laufen.

![Dienste auf DC01](../14-dc01-dienste.png)

## Test 2: Netzwerk auf CLIENT01
Befehle: ipconfig, nslookup dc01.lab.local

Ergebnis: CLIENT01 hat per DHCP die Adresse 192.168.10.100 erhalten. Die Namensauflösung liefert 192.168.10.10.

![Netzwerk CLIENT01](../14-client-netzwerk.png)

## Test 3: DNS auf UBUNTU01
Befehl: resolvectl query dc01.lab.local

Ergebnis: Nach dem Neustart wird nur 192.168.10.10 zurückgegeben. Die Netplan-Einstellung ist dauerhaft.

![DNS UBUNTU01](../14-ubuntu-dns.png)

## Troubleshooting im Projekt

### DNS lieferte die NAT-Adresse
Problem: Für dc01.lab.local wurde zusätzlich 10.0.3.15 angezeigt.

Ursache: Der DNS-Server lauschte auf allen Netzwerkadaptern, auch auf dem NAT-Adapter.

Lösung: Ich habe den DNS-Server so eingestellt, dass er nur auf 192.168.10.10 lauscht (dnscmd /ResetListenAddresses 192.168.10.10), den DNS-Dienst neu gestartet und die Einträge überprüft.
