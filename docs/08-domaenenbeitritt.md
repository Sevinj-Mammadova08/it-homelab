# Tag 8: Domänenbeitritt von CLIENT01

## Ziel

CLIENT01 (Windows 11) soll der Domäne lab.local beitreten. Danach prüfe ich auf DC01, ob das Computerkonto in Active Directory angelegt wurde.

## Ausgangslage

DC01 läuft mit Active Directory, DNS und DHCP. CLIENT01 hängt im internen Netzwerk homelab-net.

## 1. Netzwerk auf CLIENT01 prüfen

Ich habe in der PowerShell geprüft, welche Netzwerkdaten CLIENT01 bekommt:

```text
ipconfig /all
```

CLIENT01 hat per DHCP die Adresse 192.168.10.100 bekommen. DHCP-Server und DNS-Server sind beide 192.168.10.10 (DC01), das DNS-Suffix ist lab.local. Der DNS-Server muss DC01 sein, sonst findet der Client die Domäne nicht.

![ipconfig Teil 1](../08-client-ipconfig-1.png)
![ipconfig Teil 2](../08-client-ipconfig-2.png)

## 2. DNS testen

Ich habe geprüft, ob CLIENT01 die Domäne über DC01 auflösen kann:

```text
nslookup lab.local
```

Die Antwort kommt von DC01.lab.local, lab.local wird zu 192.168.10.10 aufgelöst.

![nslookup](../08-client-nslookup.png)

## 3. Domäne beitreten

Mit diesem Befehl trete ich der Domäne bei und gebe dem Rechner gleichzeitig den Namen CLIENT01:

```text
Add-Computer -DomainName lab.local -NewName CLIENT01 -Credential LAB\Administrator
```

Der erste Versuch scheiterte mit "Access is denied", weil die PowerShell nicht mit Administratorrechten lief. Ich habe Terminal (Admin) geöffnet und den Befehl wiederholt. Im Anmeldefenster habe ich LAB\Administrator und das Passwort eingegeben.

Der Beitritt hat funktioniert. Das Umbenennen in CLIENT01 ist mit der Meldung "The directory service is busy" fehlgeschlagen. Den Namen habe ich deshalb nach dem Neustart separat geändert (Schritt 5).

![Domänenbeitritt](../08-client-domain-join.png)

## 4. Anmeldung mit dem Domänenkonto

Nach dem Neustart habe ich mich über "Other user" mit LAB\Administrator angemeldet. Mit whoami habe ich geprüft, unter welchem Konto ich angemeldet bin:

```text
whoami
```

Ausgabe: lab\administrator

![whoami](../08-client-whoami.png)

## 5. Rechner umbenennen

```text
Rename-Computer -NewName CLIENT01
```

Nach einem weiteren Neustart habe ich Name und Domäne geprüft:

```text
hostname
(Get-CimInstance Win32_ComputerSystem).Domain
```

Ausgabe: CLIENT01 und lab.local

![hostname und Domäne](../08-client-hostname-domain.png)

## 6. Kontrolle auf DC01

Auf DC01 habe ich die Computerkonten in Active Directory aufgelistet:

```text
Get-ADComputer -Filter * | Select-Object Name, DNSHostName
```

Es gibt zwei Einträge: DC01 (DC01.lab.local) und CLIENT01 (CLIENT01.lab.local).

![Computerkonten in AD](../08-dc01-ad-computers.png)

## Ergebnis

CLIENT01 ist Mitglied der Domäne lab.local. Die Anmeldung mit einem Domänenkonto funktioniert, und das Computerkonto ist in Active Directory vorhanden.

## Probleme und Lösungen

- "Access is denied" beim Beitritt: PowerShell bzw. Terminal als Administrator starten.
- "The directory service is busy" beim Umbenennen: Beitritt ohne Namensänderung abschließen, nach dem Neustart mit Rename-Computer umbenennen.
