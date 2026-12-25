# Tag 15: Abschluss und Zusammenfassung

## Was ich aufgebaut habe
Ein kleines Firmennetzwerk in VirtualBox mit drei virtuellen Maschinen:

- DC01: Windows Server 2022 mit Active Directory, DNS, DHCP und Dateifreigabe
- CLIENT01: Windows 11, Mitglied der Domäne lab.local
- UBUNTU01: Ubuntu Server mit SSH

## Was ich gelernt habe
- virtuelle Maschinen und Netzwerke in VirtualBox einrichten
- eine Domäne mit OUs, Benutzern und Gruppen verwalten
- DNS und DHCP konfigurieren und testen
- Gruppenrichtlinien und Berechtigungen einsetzen
- Fehler schrittweise suchen und beheben

## Was am schwierigsten war
Am schwierigsten war für mich die Fehlersuche beim DNS: Der Server hatte zusätzlich die NAT-Adresse eingetragen. Ich habe den DNS-Server auf die interne Adresse beschränkt und die falschen Einträge gelöscht.

## Nächste Schritte
Ich möchte Netzwerkgrundlagen vertiefen und PowerShell weiter üben.
