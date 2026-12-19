# Tag 10: Gruppenrichtlinien (GPO)

## 1. Ziel

An Tag 10 habe ich zwei Gruppenrichtlinien (GPOs) erstellt und getestet:

- Der Zugriff auf die Systemsteuerung wird für Benutzer gesperrt.
- Beim Anmelden am Computer erscheint ein Hinweistext.

## 2. Vorbereitung

Der Domänen-Client CLIENT01 wurde per PowerShell in die OU Computer (unter Lab-Firma) verschoben. Dadurch gilt eine GPO, die mit dieser OU verknüpft ist, für CLIENT01.

## 3. GPO 1: Systemsteuerung sperren

- Name: GPO-Systemsteuerung-sperren
- Verknüpft mit: OU Benutzer (Lab-Firma)
- Einstellung: User Configuration > Policies > Administrative Templates > Control Panel > "Prohibit access to Control Panel and PC settings" = Enabled

![GPO Systemsteuerung sperren](../10-gpo-systemsteuerung.png)

## 4. GPO 2: Anmeldehinweis

- Name: GPO-Anmeldehinweis
- Verknüpft mit: OU Computer (Lab-Firma)
- Einstellung: Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options
  - "Interactive logon: Message title for users attempting to log on" = Hinweis
  - "Interactive logon: Message text for users attempting to log on" = Zugriff nur mit Berechtigung

![GPO Anmeldehinweis](../10-gpo-anmeldehinweis.png)

## 5. Überprüfung

### 5.1 Verknüpfung der GPOs

Auf DC01 habe ich in der PowerShell geprüft, ob die GPOs mit den richtigen OUs verknüpft sind:

```
Get-GPInheritance -Target "OU=Computer,OU=Lab-Firma,DC=lab,DC=local"
Get-GPInheritance -Target "OU=Benutzer,OU=Lab-Firma,DC=lab,DC=local"
```

Ergebnis:

- OU Computer: GpoLinks = GPO-Anmeldehinweis
- OU Benutzer: GpoLinks = GPO-Systemsteuerung-sperren
- Bei beiden OUs ist GpoInheritanceBlocked = No. Die Default Domain Policy wird zusätzlich von der Domäne geerbt.

### 5.2 Test der Systemsteuerung

Auf CLIENT01 habe ich mich mit dem Domänenbenutzer LAB\abecker angemeldet. Mit Win + R und dem Befehl "control" habe ich versucht, die Systemsteuerung zu öffnen. Sie öffnet sich nicht. Stattdessen erscheint die Meldung "This operation has been cancelled due to restrictions in effect on this computer."

![Test Systemsteuerung](../10-test-systemsteuerung.png)

### 5.3 Test des Anmeldehinweises

Nach dem Abmelden erscheint auf CLIENT01 vor der erneuten Anmeldung das Fenster "Hinweis" mit dem Text "Zugriff nur mit Berechtigung".

![Test Anmeldehinweis](../10-test-anmeldehinweis.png)

## 6. Ergebnis

Beide GPOs sind mit der richtigen OU verknüpft und funktionieren auf CLIENT01. Die Systemsteuerung ist für den Benutzer abecker gesperrt, und der Anmeldehinweis wird angezeigt.--
