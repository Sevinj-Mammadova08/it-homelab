# Tag 3: Installation von Windows Server 2022

Heute habe ich Windows Server 2022 auf meiner virtuellen Maschine DC01 installiert. Ich habe die Installation bewusst manuell gemacht, weil ich jeden Schritt selbst verstehen möchte.

## Edition

Ich habe "Windows Server 2022 Standard Evaluation (Desktop Experience)" gewählt. Die Desktop Experience hat eine grafische Oberfläche. So kann ich die Verwaltung zuerst mit Fenstern lernen. Die Evaluation-Version ist 180 Tage kostenlos und reicht für mein Lab.

## Schritte

1. VM DC01 gestartet und vom ISO-Image gebootet
2. Sprache English (United States), Tastaturlayout US
3. Edition "Standard Evaluation (Desktop Experience)" ausgewählt
4. Benutzerdefinierte Installation auf der leeren virtuellen Festplatte
5. Passwort für den lokalen Administrator festgelegt
6. Anmeldung: Ctrl-Alt-Del über das Menü Input > Keyboard > Insert Ctrl-Alt-Del gesendet

Nach der Anmeldung hat sich der Server Manager geöffnet.

![Server Manager Dashboard](../03-server-manager.png)

## Problem und Lösung

Nach der Installation hat die Maus in der virtuellen Maschine nicht richtig funktioniert. Ich habe das Problem im Menü Input von VirtualBox behoben (Mouse Integration). Danach hat die Maus normal funktioniert.

## Beobachtung

Im Server Manager war das Feld "Local Server" zuerst rot. Dort standen zwei Dienste (Downloaded Maps Manager und Clipboard User Service), die gestoppt waren. Beide Dienste haben den Starttyp "Automatic (Delayed Start)". Das heißt, sie starten erst kurz nach dem Boot. Es war also kein Fehler. Nach einigen Minuten war nur noch ein Dienst gestoppt.

## Was ich gelernt habe

- Der Unterschied zwischen Server Core und Desktop Experience
- Wie man Ctrl-Alt-Del in einer virtuellen Maschine sendet (über das Menü Input)
- Dass Dienste mit verzögertem Start nach dem ersten Start noch nicht laufen müssen
- Dass ein roter Hinweis im Server Manager nicht immer einen Fehler bedeutet

## Nächster Schritt

An Tag 4 installiere ich Active Directory Domain Services.
