# SQL Agent Jobs

## Inhalte
* [Jobs](#Jobs)
* [Ablauf auf der Zeitachse](#Ablauf-auf-der-Zeitachse)

## Jobs <a id="Jobs"/>
Alle Jobs haben im Namen als Präfix den Namen der Wartungsdatenbank, also standardmäßig **MaintDB:**.

Bei der Installation werden standardmäßig folgende Jobs eingerichtet (hier sind die "Netto"-Namen ohne Präfix angegeben):

|Job-Name|Ab Rel.|Aktiv per Default?|Funktion|Ruft auf|Standard-Schedules|
|-|-|-|-|-|-|
|<Sub>Backup: System DBs: Full</Sub>|0.4|Nein|<Sub>Vollsicherung der System-Datenbanken</Sub>|[maint](maint).usp_backup|<Sub>Täglich 21:00</Sub>|
|<Sub>Backup: User DBs: Full</Sub>|0.4|Nein|<Sub>Vollsicherung aller Benutzer-Datenbanken</Sub>|[maint](maint).usp_backup|<Sub>Täglich 22:00</Sub>|
|<Sub>Backup: User DBs: Log</Sub>|0.4|Nein|<Sub>TX-Log-Sicherung, falls zutrifft, aller Benutzer-Datenbanken</Sub>|[maint](maint).usp_backup|<Sub>Täglich zwischen 01:00 und 21:30, alle 30 Minuten</Sub>|
|<Sub>Check Database (User DBs)</Sub>|0.4|Nein|<Sub>Prüfung der Konsistenz aller Benutzer-Datenbanken</Sub>|[maint](maint).usp_db_check|<Sub>Samstags 18:00</Sub>|
|<Sub>Check Policies</Sub>|0.5|Ja|<Sub>Prüfung der Best-Practices- und Betriebs-Richtlinien</Sub>|[pol](pol).usp_check|<Sub>Täglich 00:05</Sub>|
|<Sub>Cycle Error Log</Sub>|0.5|Ja|<Sub>Tägliches Rotieren des SQL Server-Logs|sp_cycle_errorlog</Sub>|<Sub>Täglich 00:00</Sub>|
|<Sub>Disk Space Check</Sub>|0.3|**Ja**|<Sub>Prüft verfügbaren Festplattenplatz</Sub>|WMIC.EXE und [tools](tools).usp_disk_space_check|<Sub>alle 4 Stunden</Sub>|
|<Sub>History Cleanup</Sub>|0.4|**Ja**|<Sub>Bereinigt diverse System-Historie-Einträge</Sub>|[maint](maint).usp_history_cleanup|<Sub>Täglich 23:00</Sub>|
|<Sub>Index Maintenance (User DBs)</Sub>|0.4|Nein|<Sub>Führt Index-Wartung für alle Benutzer-Datenbanken durch.</Sub>|[maint](maint).usp_index_maint|<Sub>Täglich 20:00</Sub>|
|<Sub>Update Stats (User DBs)</Sub>|0.3|**Ja**|<Sub>Aktualisiert Statistiken aller Benutzer-Datenbanken</Sub>|[maint](maint).usp_updatestats|<Sub>**Day Start**: um 07:00 _und_ **Day End**: um 19:00</Sub>|

## Ablauf auf der Zeitachse <a id="Ablauf-auf-der-Zeitachse"/>
|Uhrzeit|Täglich Wied. (1)|Täglich Wied. (2)|Täglich|Samstags|
|-|-|-|-|-|
|00:00| |Disk Space Check|Cycle Error Log| |
|00:30| | |Check Policies (um 00:05)| |
|01:00|Backup: User DBs: Log| | | |
|01:30|Backup: User DBs: Log| | | |
|02:00|Backup: User DBs: Log| | | |
|02:30|Backup: User DBs: Log| | | |
|03:00|Backup: User DBs: Log| | | |
|03:30|Backup: User DBs: Log| | | |
|04:00|Backup: User DBs: Log|Disk Space Check| | |
|04:30|Backup: User DBs: Log| | | |
|05:00|Backup: User DBs: Log| | | |
|05:30|Backup: User DBs: Log| | | |
|06:00|Backup: User DBs: Log| | | |
|06:30|Backup: User DBs: Log| | | |
|07:00|Backup: User DBs: Log| |Update Stats (User DBs)| |
|07:30|Backup: User DBs: Log| | | |
|08:00|Backup: User DBs: Log|Disk Space Check| | |
|08:30|Backup: User DBs: Log| | | |
|09:00|Backup: User DBs: Log| | | |
|09:30|Backup: User DBs: Log| | | |
|10:00|Backup: User DBs: Log| | | |
|10:30|Backup: User DBs: Log| | | |
|11:00|Backup: User DBs: Log| | | |
|11:30|Backup: User DBs: Log| | | |
|12:00|Backup: User DBs: Log|Disk Space Check| | |
|12:30|Backup: User DBs: Log| | | |
|13:00|Backup: User DBs: Log| | | |
|13:30|Backup: User DBs: Log| | | |
|14:00|Backup: User DBs: Log| | | |
|14:30|Backup: User DBs: Log| | | |
|15:00|Backup: User DBs: Log| | | |
|15:30|Backup: User DBs: Log| | | |
|16:00|Backup: User DBs: Log|Disk Space Check| | |
|16:30|Backup: User DBs: Log| | | |
|17:00|Backup: User DBs: Log| | | |
|17:30|Backup: User DBs: Log| | | |
|18:00|Backup: User DBs: Log| | |Check Databases (User DBs)|
|18:30|Backup: User DBs: Log| | | |
|19:00|Backup: User DBs: Log| |Update Stats (User DBs)| |
|19:30|Backup: User DBs: Log| | | |
|20:00|Backup: User DBs: Log|Disk Space Check|Index Maintenance (User DBs)| |
|20:30|Backup: User DBs: Log| | | |
|21:00|Backup: User DBs: Log| |Backup: System DBs: Full| |
|21:30|Backup: User DBs: Log| | | |
|22:00| | |Backup: User DBs: Full| |
|22:30| | | | |
|23:00| | |History Cleanup| |
|23:30| | | | |
