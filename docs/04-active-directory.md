# Tag 4: Active Directory einrichten

Datum: 06.12.2026

## Ziel
DC01 als Domänencontroller für die neue Domäne lab.local einrichten.

## Durchgeführte Schritte
1. Server in DC01 umbenannt und neu gestartet
2. Statische IP-Adresse auf dem Lab-Adapter (internes Netzwerk homelab-net) vergeben: 192.168.10.10/24, DNS 192.168.10.10, kein Gateway. Der zweite Adapter (NAT) bleibt auf DHCP und dient nur dem Internetzugang.
3. Rolle "Active Directory Domain Services" über den Server Manager installiert
4. DSRM-Kennwort (Wiederherstellungsmodus) festgelegt und sicher notiert (hier bewusst nicht dokumentiert)
5. Neue Gesamtstruktur (Forest) per PowerShell erstellt:
   Install-ADDSForest -DomainName lab.local -DomainNetbiosName LAB -InstallDns
6. Server startete automatisch neu, Anmeldung danach als lab\administrator

## Überprüfung
- whoami: lab\administrator
- Get-ADDomain | Select-Object DNSRoot,NetBIOSName,DomainMode,PDCEmulator
- Ergebnis: DNSRoot lab.local, NetBIOSName LAB, DomainMode Windows2016Domain, PDCEmulator DC01.lab.local
- ![Get-ADDomain Ergebnis](../04-get-addomain.png)

## Probleme und Lösungen
- Maus in der VM reagierte nicht: VM komplett heruntergefahren und neu gestartet (Pointing Device war bereits USB Tablet), danach funktionierte die Maus.
- Der Assistent zur Heraufstufung ließ sich nicht öffnen: Domäne stattdessen per PowerShell mit Install-ADDSForest erstellt.

## Gelernt
- Ein Domänencontroller braucht eine statische IP, weil andere Rechner ihn immer unter derselben Adresse finden müssen.
- AD DS verwaltet Benutzer, Computer und Berechtigungen zentral, DNS übersetzt Namen in IP-Adressen.
