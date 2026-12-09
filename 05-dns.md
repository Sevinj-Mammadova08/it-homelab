# Tag 5: DNS (Domain Name System)

## Ziel
DNS für Active Directory prüfen und konfigurieren, eine Reverse-Lookup-Zone anlegen und die Namensauflösung in beide Richtungen testen.

## Umgebung
- Server: DC01 (Windows Server), Domäne: `lab.local`
- IP-Adresse von DC01: `192.168.10.10`
- Virtualisierung: VirtualBox

## Durchgeführte Schritte

### 1. Vorhandene Zonen prüfen
Im DNS-Manager wurden die Zonen `lab.local` und `_msdcs.lab.local` kontrolliert. Beide wurden bei der Installation von Active Directory automatisch angelegt.

### 2. Problem erkannt: falscher IP-Eintrag
In der Zone `lab.local` gab es für DC01 zwei verschiedene A-Records: `192.168.10.10` und `10.0.3.15`. Die zweite Adresse gehörte zum NAT-Netzwerkadapter von DC01. Da die Clients später nicht in diesem Netzwerk sein werden, hätte dieser Eintrag beim Domänenbeitritt Probleme verursachen können.

### 3. Problem behoben
Die DNS-Registrierung des NAT-Adapters wurde mit diesem Befehl deaktiviert:

`Set-DnsClient -InterfaceAlias "Ethernet 2" -RegisterThisConnectionsAddress $false`

Anschließend wurden die beiden A-Records mit `10.0.3.15` manuell im DNS-Manager gelöscht. Danach lieferte `nslookup dc01.lab.local` nur noch `192.168.10.10`.

### 4. Reverse-Lookup-Zone
Für das Netz `192.168.10` wurde eine IPv4-Reverse-Lookup-Zone erstellt (`10.168.192.in-addr.arpa`):
- Zonentyp: Primary Zone, in Active Directory gespeichert
- Replikation: auf alle DNS-Server der Domäne
- Dynamische Updates: nur sichere Updates

Danach wurde mit `ipconfig /registerdns` der PTR-Record von DC01 erzeugt.

### 5. A- und PTR-Record manuell anlegen
Zum Test wurde der Eintrag `test01.lab.local` → `192.168.10.50` erstellt, inklusive PTR-Record.

## Testergebnisse

| Befehl | Ergebnis |
|---|---|
| `nslookup dc01.lab.local` | `192.168.10.10` (nur noch die richtige Adresse) |
| `nslookup 192.168.10.10` | `DC01.lab.local` |
| `nslookup test01.lab.local` | `192.168.10.50` |
| `nslookup 192.168.10.50` | `test01.lab.local` |

Test der Namensauflösung in beide Richtungen (Forward und Reverse):

![nslookup-Test für test01.lab.local und 192.168.10.50](images/05-dns-nslookup.jpg)

## Gelerntes
- DNS übersetzt zwischen Namen und IP-Adressen. Active Directory funktioniert ohne DNS nicht.
- Die Forward-Zone löst Namen in IP-Adressen auf, die Reverse-Zone IP-Adressen in Namen.
- Server mit mehreren Netzwerkadaptern können unerwünschte Adressen in DNS eintragen. Das ist in realen Umgebungen ein häufiges Problem.
- Ein A-Record verbindet einen Namen mit einer IPv4-Adresse, ein PTR-Record verbindet eine IP-Adresse mit ihrem Namen.
