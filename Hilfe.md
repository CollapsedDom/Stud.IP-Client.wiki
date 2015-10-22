1. [Installationshinweise](#1-installationshinweis)   
2. [Benutzerhandbuch](#2-benutzerhandbuch)   
2.1 [Anmeldung](#21-anmeldung)   
2.2 [Allgemeine Einstellungen](#22-allgemeine-einstellungen)   
2.3 [Plugins](#23-plugins)   
3. [FAQ](#3-faq)   

# 1. Installationshinweis
Für die Installation des Stud.IP Clients werden für die gängisten Betriebssysteme Installer angeboten. Diese werden im folgenden Abschnitt genauer erläutert. Der StudIP Client kann auch [manuell](#manuelle-installation) installiert werden.

### Windows
Der StudIP Client Installer unterstützt Windows 7 oder neuer. Zur Installation einfach die [neuste Version](http://studip-client.danner-web.de/dispatcher.php?site=download#) des Clients herunterladen und starten.

### Linux
Für Linux Betriebssystem bieten wir ein einfaches install script an. Dazu einfach die [neuste Version](http://studip-client.danner-web.de/dispatcher.php?site=download#) des Clients herunterladen und das Shell script `install.sh` aufrufen.

### Mac OS
In Arbeit

### Manuelle Installation
Die neuste Version des StudIP Clients ohne Installer finden Sie [hier](http://studip-client.danner-web.de/dispatcher.php?site=download#).

Nach dem Download muss das Archiv in den gewünschten Speicherort entpackt werden. Im Zielverzeichnis befinden sich nun folgende Dateien und Ordner.

TODO Bild Datein und Ordner

Mit dem Konsolenbefehl `java -jar updater.jar` wird der StudIP Client gestartet.

# 2. Benutzerhandbuch
TODO

## 2.1 Plugins
Im Reiter Plugins kann man Client Plugins aktivieren/deaktivieren, Einstellungen eines Plugins bearbeiten, neue Plugins hinzufügen oder löschen. Außerdem hat man die Möglichkeit alle Plugins vorübergehen zu stoppen, wenn man z.B. via Hotspot Internet Zugang hat.

Plugins, die mit 'verifiziert' gekennzeichnet sind, sind Teil des StudIP Clients.

### Aktivierung von Plugins
Bei der Aktivierung eines Plugins wird zuerst ein Auswahlfenster mit allen zulässigen Universitäten/StudIP Servern angezeigt. 

Wählt man den entsprechenden StudIP Server aus, öffnet sich der Browser des Betriebssystems und zeigt die Login Seite des StudIP Servers an. Nach dem Anmelden wird man auf eine Bestätigungsseite weitergeleitet. War man bereits angemeldet, wird diese Seite direkt angezeigt. Mit dem Drücken auf den Knopf bestätigen, erlaubt man dem StudIP Client die nötigen Informationen vom StudIP Server zu holen. (An dieser Stelle wird beim StudIP Client kein Passwort des User gespeichert, sondern ein speziell generiertes Zugangstoken.)

Zurück in der Anwendung kann man mit Klick auf 'OK' die Aktivierung abschließen.

TODO Screenshots

### Das Ankündigungens Plugin
TODO

### Das Dokumenten Downloader Plugin
TODO

## 2.2 Einstellungen
TODO Screenshots

Im Reiter für die Einstellungen kann man folgende Anpassungen fornehmen:

- **Allgemeine Einstellungen**: Einstellung des automatischen Starts bei Systemstart, automatische Suche nach Updates, Minimierter Start der Anwendung in der Taskleiste und die Sprache der Anwendung
- **Benachrichtigungs Einstellungen**: Einstellung für das Benachrichtigungsfenster. Aktivierung von Pop-up Nachrichten, Anzeigedauer, maximale Anzahl und Erscheinungsort.
- **Account Einstellungen**: Möglichkeit zum Löschen aller bisherigen Einstellungen.

# 3. FAQ
TODO
