# Tag 13: Dateifreigabe

## Ziel
Auf DC01 einen Netzwerkordner für die IT-Abteilung bereitstellen. Benutzer außerhalb der Gruppe GG-IT sollen keinen Zugriff haben.

## Umsetzung
Ordner: C:\Freigaben\IT
Freigabename: IT

Die Rechte sind an Gruppen vergeben, nicht an einzelne Benutzer. Neue Mitarbeiter müssen so nur in die passende Gruppe aufgenommen werden.

## Freigabeberechtigungen
Domain Admins: Vollzugriff
GG-IT: Ändern

![Freigabe](../13-dc01-freigabe.png)

## NTFS-Berechtigungen
Mit icacls hat GG-IT das Recht "Ändern" erhalten. Beim Zugriff über das Netzwerk gelten Freigabe- und NTFS-Rechte zusammen, die strengere Einschränkung zählt.

![NTFS](../13-dc01-ntfs.png)

## Tests auf CLIENT01
abecker (Mitglied von GG-IT): Zugriff auf \\DC01\IT möglich, Datei angelegt.

![Zugriff abecker](../13-client-abecker-zugriff.png)

lschmidt (nicht in GG-IT): Zugriff verweigert.

![Zugriff verweigert](../13-client-lschmidt-verweigert.png)

## Ergebnis
Die Zugriffssteuerung über Gruppen funktioniert wie geplant.
