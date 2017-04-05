# Inhalte

* [MDW-Kollektoren](#mdw)
* [Extended-Events-Trace](#xe)

# MDW-Kollektoren <a id="mdw"/>

Die Skripte für das Anlegen der MDW-Kollektoren befinden sich in dem Verzeichnis **traces\mdw**.

## Zusätzliche Kollektoren

Es können folgende Kollektoren angelegt werden:

|Name|Zweck|Skript-Datei|Kommentar|
|-|-|-|-|
|<Sub>MSSQL*Maintenance Activity Trace</Sub>|<Sub>Logging der Aktivitäten</Sub>|<Sub>collector_activity.sql</Sub>|<Sub>Sammelt den Snapshot der aktiven User-Abfragen alle 5 Minuten (Zieltabelle: active_user_requests). Die Daten werden alle 15 Minuten in MDW hoch geladen.|
|<Sub>MSSQL*Maintenance Config Trace</Sub>|<Sub>Logging der Konfigurations-Einstellungen</Sub>|<Sub>collector_config.sql</Sub>|<Sub>Sammelt ein Mal täglich den Snapshot der System-Tabellen aus MSDB (Zieltabellen: msdb_dbo_sysjobs, msdb_dbo_sysjobsteps).|

## Wartungs-Skripte

MDW muss regelmäßig gewartet werden. Es muss sowohl eine einmalige Wartung durchgeführt als auch eine tägliche Wartung eingerichtet werden. Hierfür dienen die Muster-Skripte **mdw_maintenance_once.sql** und **mdw_maintenance_daily.sql**.

## Auswertung

Für eine einfachere Auswertung der geloggten Informationen können die entsprechenden Routinen im Modul [perf](perf), welche ab Release 0.99 enthalten sind, verwendet werden.

# Extended-Events-Trace <a id="xe"/>

Das Skript für das Anlegen des XE-Traces befindet sich in dem Verzeichnis **traces\extended_events**.

Durch Ausführung des Skriptes **mssql_maintenance_xe_trace.sql** wird ein Extended-Events-Trace **MSSQL*Maintenance** mit sinnvollen Speichereinstellungen angelegt. Im Trace werden die Ereignisse folgender Art protokolliert:
* **blocked_process_report**: Blocking-Graph für Prozesse, welche länger als 15 Sekunden blockiert wurden
* **wait_info**: Information darüber, dass ein Prozess länger als 15 Sekunden auf irgend etwas tatenlos warten musste
* **xml_deadlock_report**: Deadlock-Graph über eine aufgetretene Deadlock-Situation
