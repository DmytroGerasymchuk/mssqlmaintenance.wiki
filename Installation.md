# Installation
Die Installation erfolgt über das Starten der interaktiven Kommandozeilen-Datei **install_maintdb.cmd**.

## Vor dem Start
In der Datei **install_maintdb.ini** sind die bei der Installation zu verwendenden Werte definiert. Man kann bzw. soll die Werte von einigen davon anpassen.
* Man kann den Namen der Wartungsdatenbank anpassen. S. Wert "MaintDBName".
* Man sollte i. d. R. den Namen des Root-Verzeichnisses für MSSQL*Maintenance-Job-Protokolle etc. anpassen. S. Wert "MaintDBDiskRoot".
* Man sollte i. d. R. den Namen des Standard-Verzeichnisses für Protokolle der User-Jobs anpassen. S. Wert "UserJobLogDir".

Ferner verschickt das Wartungs-Framework diverse E-Mail-Benachrichtigungen. Deswegen muss vor der Installation ein funktionsfähiges Mail-Profil mit dem Namen **$(MaintDBName)-MailProfile** (standardmäßig also **MaintDB-MailProfile**) vorhanden sein. Sollte das Profil noch nicht eingerichtet sein, fahren Sie wie folgt vor:
* Verwenden Sie das Beispiel-Skript **sample_add_mail.sql**.
* Passen Sie im Skript die Einstellungen für Mail-Adresse und Mail-Server-Namen an. Kommentieren Sie ggf. am Ende des Skriptes die letzten Zeilen aus, welche die Mail-Einstellungen noch in SQL Server-Agenten vornehmen.
* Führen Sie das Skript in der betroffenen Instanz aus. Sie müssen eine Mail erfolgreich bekommen.
* Falls zutreffend: anschließend stoppen Sie und starten Sie erneut den SQL Server-Agenten der betroffenen Instanz, um Mail-Einstellungen für den Agenten zu aktivieren.

## System-Parameter-Änderungen während der Installation
Das Installations-Skript bietet an, das "preparation script for some initial best practices" auszuführen. Dies sollte man auch i. d. R. tun. In Rahmen der Skriptausführung werden dann folgende Werte angepasst:
* Configuration-Option "show advanced options" wird auf "1" gesetzt.
* Policy-Checking für "SA"-Konto wird deaktiviert.
* Anzahl der ERRORLOGs wird auf "15" gesetzt.
* Die SQL Server-Agent-Optionen jobhistory_max_rows und jobhistory_max_rows_per_job werden auf jeweils "2000" und "100" gesetzt.
* Die Autogrowth-Einstellungen und ggf. Initial-Medien-Größen werden für einige Datenbanken korrigiert:
	* **model**: Initial-Größe für alle Medien auf je 50 MB, Autogrowth für alle Medien auf je 100 MB.
	* **msdb**: Autogrowth für alle Medien auf je 50 MB.
	* **tempdb**: Autogrowth für alle Medien auf je 100 MB.

Bei der Einspielung der weiteren Skripte wird folgende Einstellung geändert, um in Rahmen der Wartungsprozesse eine User-Defined-Assembly verwenden zu können:
* Configuration-Option "clr enabled" wird auf "1" gesetzt.