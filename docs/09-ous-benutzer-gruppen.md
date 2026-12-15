# Tag 9: OUs, Benutzer und Gruppen

## Ziel

In der Domäne lab.local wird eine einfache Organisationsstruktur angelegt: eine OU-Struktur, drei Test-Benutzer und zwei Sicherheitsgruppen. Alles wird per PowerShell auf DC01 erstellt und anschließend in Active Directory Users and Computers (dsa.msc) geprüft.

## 1. OU-Struktur

Ausgangszustand: In der Domäne lab.local sind nur die Standardeinträge vorhanden.

![Ausgangszustand in ADUC](../09-aduc-vorher.png)

Die OU Lab-Firma enthält die Unter-OUs Benutzer, Gruppen und Computer.

```
New-ADOrganizationalUnit -Name "Lab-Firma" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Benutzer" -Path "OU=Lab-Firma,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Gruppen" -Path "OU=Lab-Firma,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computer" -Path "OU=Lab-Firma,DC=lab,DC=local"
```

Die Befehle liefen ohne Fehlermeldung. In dsa.msc ist die Struktur sichtbar:

![OU-Struktur in ADUC](../09-aduc-ous.png)

## 2. Benutzer

Es werden drei Test-Benutzer in der OU Benutzer angelegt. Das Passwort und der Pfad werden vorher in Variablen gespeichert, damit die Befehle kurz bleiben. Das Passwort steht aus Sicherheitsgründen nicht im Repo.

```
$p = ConvertTo-SecureString "<Passwort>" -AsPlainText -Force
$o = "OU=Benutzer,OU=Lab-Firma,DC=lab,DC=local"
New-ADUser -Name abecker -Path $o -AccountPassword $p -Enabled $true
New-ADUser -Name myilmaz -Path $o -AccountPassword $p -Enabled $true
New-ADUser -Name lschmidt -Path $o -AccountPassword $p -Enabled $true
```

Die Konten sind aktiviert und erscheinen in der OU Benutzer:

![Benutzer in der OU Benutzer](../09-aduc-benutzer.png.png)

## 3. Gruppen

Es werden zwei globale Sicherheitsgruppen in der OU Gruppen angelegt. Danach werden die Benutzer als Mitglieder hinzugefügt.

```
$g = "OU=Gruppen,OU=Lab-Firma,DC=lab,DC=local"
New-ADGroup -Name GG-IT -GroupScope Global -Path $g
New-ADGroup -Name GG-Verwaltung -GroupScope Global -Path $g
Add-ADGroupMember -Identity GG-IT -Members abecker,myilmaz
Add-ADGroupMember -Identity GG-Verwaltung -Members lschmidt
```

Die Gruppen sind in der OU Gruppen sichtbar. Die Mitglieder wurden über die Eigenschaften der Gruppen (Reiter Members) geprüft.

![Gruppen in der OU Gruppen](../09-aduc-gruppen.png)

## Ergebnis

| Gruppe | Mitglieder |
|---|---|
| GG-IT | abecker, myilmaz |
| GG-Verwaltung | lschmidt |
