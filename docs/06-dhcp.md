# Tag 6: DHCP (Dynamic Host Configuration Protocol)

## Ziel
Die DHCP-Rolle auf DC01 installieren, den Server in Active Directory autorisieren und einen Adressbereich (Scope) mit DNS-Optionen für die späteren Clients einrichten.

## Umgebung
- Server: DC01 (Windows Server 2022), Domäne: `lab.local`
- IP-Adresse von DC01: `192.168.10.10`
- Virtualisierung: VirtualBox

## Durchgeführte Schritte

### 1. DHCP-Rolle installieren
Die Rolle wurde per PowerShell installiert:

`Install-WindowsFeature DHCP -IncludeManagementTools`

Ergebnis: `Success: True`, kein Neustart nötig, installiert wurden DHCP Server und DHCP Server Tools.

### 2. DHCP-Server in Active Directory autorisieren
In einer Domäne darf ein DHCP-Server erst Adressen vergeben, wenn er in Active Directory autorisiert wurde. Dafür wurden diese Befehle ausgeführt:

`Add-DhcpServerSecurityGroup` (erstellt die Gruppen DHCP Administrators und DHCP Users)

`Restart-Service dhcpserver` (startet den Dienst neu, damit die Gruppen wirksam werden)

`Add-DhcpServerInDC -DnsName "dc01.lab.local" -IPAddress 192.168.10.10` (autorisiert DC01)

Kontrolle mit `Get-DhcpServerInDC`: DC01 (`192.168.10.10`, `dc01.lab.local`) ist als autorisierter DHCP-Server eingetragen.

### 3. Scope erstellen
Der Adressbereich liegt bewusst außerhalb der festen Adressen (DC01 `192.168.10.10`, test01 `192.168.10.50`):

`Add-DhcpServerv4Scope -Name "Homelab-Scope" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -State Active`

- Bereich: `192.168.10.100` bis `192.168.10.200`
- Subnetzmaske: `255.255.255.0`
- Lease-Dauer: 8 Tage (Standardwert)

### 4. Scope-Optionen setzen
Damit Clients später die Domäne finden, bekommen sie zusammen mit der IP-Adresse auch den DNS-Server und den DNS-Domänennamen:

`Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.10 -DnsDomain lab.local`

Ein Standardgateway wird nicht vergeben, weil es im internen Netzwerk keinen Router gibt.

## Testergebnisse

| Befehl | Ergebnis |
|---|---|
| `Get-DhcpServerInDC` | `192.168.10.10`, `dc01.lab.local` |
| `Get-DhcpServerv4Scope` | `Homelab-Scope`, Active, `192.168.10.100` bis `192.168.10.200`, 8 Tage |
| `Get-DhcpServerv4OptionValue -ScopeId 192.168.10.0` | DNS-Server `192.168.10.10`, DNS-Domäne `lab.local`, Lease 691200 Sekunden |

Kontrolle der DHCP-Konfiguration auf DC01:

![DHCP-Konfiguration auf DC01](../06-dhcp-scope.png)

## Gelerntes
- DHCP vergibt IP-Adressen und weitere Netzwerkeinstellungen automatisch an Clients.
- In einer Active-Directory-Domäne muss ein DHCP-Server autorisiert werden, sonst vergibt er keine Adressen.
- Der Scope muss außerhalb der festen Adressen liegen, damit es keine Konflikte gibt.
- Über die Scope-Optionen erhalten Clients DNS-Server und Domänennamen, ohne dass man sie manuell eintragen muss.
