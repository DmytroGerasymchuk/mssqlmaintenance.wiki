# Assessment
Es ist erforderlich, zuerst die wichtigsten Parameter eines Servers (im Sinne von Plattform bzw. Windows-Server) und ggf. einer darauf laufenden SQL Server-Instanz zu verstehen, bevor man Aussagen über die Richtigkeit der Konfiguration und/oder erforderlichen Anpassungen treffen kann.

Um die Daten für einfachere Auswertung in eine Datei zu sammeln, wurden die Skripte entwickelt, welche im Projekt unter "assessment" liegen:
* **sys_info.cmd** - gibt Auskunft über einen [Windows-Server](#sysinfo)
	* Skript auf das Zielsystem kopieren (egal wohin, geht auch auf Desktop).
	* Skript mit ausreichenden Berechtigungen starten (per Maus-Doppelklick).
	* Nach der Ausführung bleibt das Fenster bis zum Drücken einer beliebigen Taste offen. Es sollten im Fenster keine Fehlermeldungen vorhanden sein.
	* In demselben Verzeichnis, wo die CMD-Datei liegt, ist jetzt nun die Ausgabe-Datei sys_info_**COMPUTERNAME**.txt erstellt worden.
* **server_info.sql** - gibt Auskunft über eine [SQL Server-Instanz](#serverinfo)
	* Eine Verbindung mit dem Ziel-SQL-Server herstellen mit einem Login, der zu SYSADMIN-Rolle gehört, bspw. öffnen Sie ein neues Abfragefenster in SSMS mit "SA"-Login.
	* Ausgabe in Text umleiten (Ctrl-T) und Skript ausführen.
	* Die textuelle Ausgabe in eine Datei speichern.

<a id="sysinfo"/>Folgende Daten werden derzeit über einen Windows-Server gesammelt:
1. Name des Servers
1. OS-Version, Edition, Bits (32/64); Lizenz-Information (ist Windows aktiviert?)
1. Hardware-Hersteller, Modell, RAM, CPU-Kerne
1. Physische Disks (Bezeichnung, Kapazität)
1. Logische Volumes (Sektorgröße, Kapazität, Dateisystem, Buchstabe/Name/Mount-Point)
1. Pagefile-Einstellungen
1. SET-Variablen
1. Services
1. Liste der laufenden Prozesse

<a id="serverinfo"/>Folgende Daten werden derzeit über eine SQL Server-Instanz gesammelt:
1. Name, Version, Edition, SP und Build der Instanz
1. Startup-Konten und -Arten
1. Wichtigste Server-Eigenschaften (Language, Collation, Security Mode, ...)
1. Kurze Auflistung der Datenbanken mit wichtigsten Eigenschaften
1. Auflistung der SQL Agent-Jobs exkl. Replikations-Jobs
1. Auflistung der physischen Datenbank-Medien samt Autogrowth-Einstellungen
1. Einige Best Practices-relevante Einstellungen ("**ibp**xxx", wo "ibp" für "Initial Best Practice" steht)