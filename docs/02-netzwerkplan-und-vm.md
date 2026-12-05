# Tag 2: Netzwerkplan und virtuelle Maschine

Heute habe ich den Netzwerkplan für mein Home Lab erstellt und die virtuelle Maschine für den Server angelegt.

## Netzwerkplan

Ich habe das Netzwerk 192.168.10.0/24 gewählt, damit es sich nicht mit meinem WLAN zu Hause überschneidet. Die Domäne heißt lab.local.

| Gerät | Geplante Rolle | IP-Adresse |
|---|---|---|
| DC01 | Windows Server 2022 (AD DS, DNS, DHCP) | 192.168.10.10 |
| CLIENT01 | Windows 11 Client | DHCP (192.168.10.100 bis 192.168.10.150) |
| UBUNTU01 | Ubuntu Server | 192.168.10.20 |

Die Rollen installiere ich in den nächsten Tagen.

## Virtuelle Maschine DC01

Ich habe die VM DC01 in VirtualBox angelegt:

- 4 GB RAM und 2 CPUs (mein Laptop hat 32 GB RAM, das reicht gut aus)
- 50 GB Festplatte
- Adapter 1: internes Netzwerk (homelab-net), damit die VMs im Lab miteinander kommunizieren können
- Adapter 2: NAT, damit der Server später Updates aus dem Internet laden kann

Die VM ist noch nicht gestartet. Die Installation von Windows Server folgt an Tag 3.

![DC01 VM-Einstellungen](../02-dc01-vm.png)

## Was ich gelernt habe

- Warum man vor der Installation einen Netzwerkplan macht
- Was /24 bedeutet: Die ersten drei Zahlen der IP-Adresse bilden das Netzwerk, die letzte Zahl ist das Gerät
- Der Unterschied zwischen internem Netzwerk und NAT in VirtualBoxss
