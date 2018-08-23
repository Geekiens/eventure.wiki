Schritt 1 - MySQL-Installer:

Download: https://dev.mysql.com/downloads/windows/installer/5.7.html
Custom Setup => folgende Produkte installieren:
MySQL Server
MySQL Workbench

Schritt 2 - MySQL Server:

- Bei der Installation darauf achten einen Benutzer anzulegen:
Aktuell: username: root / password: root
- Der Port wird per default auf 3306 gelegt. Bitte beibehalten.
- Ich habe den Autostart an, könnt ihr handhaben wie ihr wollt, müsst natürlich dann bei jedem Neustart den SQL Server auch mit starten

Schritt 3 - MySQL Workbench:

- Neue Connection anlegen
- Hostname: 127.0.0.1 Port: 3306 Username: root
- Verbinden und Passwort eingeben (root)
- Unter dem Tab Server-Status müsstet ihr sehen dass euer Server läuft
- Unter Startup / Shutdown könnt ihr den Server beenden
- Links weiter unten ist der Überpunkt SCHEMAS
- Rechtsklick in den leeren Bereich → Create New Schema
- Name: assessment (wichtig)
Apply drücken und den SQL Befehl ausführen
