# Inhalte

* [MDW-Kollektoren](#mdw)
* [Extended-Events-Trace](#xe)
* [PerfMon-Traces](#perfmon)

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

Durch Ausführung des Skriptes **mssql_maintenance_xe_trace.sql** (für SQL Server 2014 und höher) bzw. **mssql_maintenance_xe_trace_SQL2012.sql** (für SQL Server 2012) wird ein Extended-Events-Trace **MSSQL*Maintenance** mit sinnvollen Speichereinstellungen angelegt. Im Trace werden die Ereignisse folgender Art protokolliert:
* **blocked_process_report**: Blocking-Graph für Prozesse, welche länger als 15 Sekunden blockiert wurden
* **wait_info**: Information darüber, dass ein Prozess länger als 15 Sekunden auf irgend etwas tatenlos warten musste
* **xml_deadlock_report**: Deadlock-Graph über eine aufgetretene Deadlock-Situation

# PerfMon-Traces <a id="perfmon"/>

## Allgemeines

Es werden mittels zur Verfügung gestellten Mitteln zwei gebündelte Traces erstellt, für System- und SQL Server-Counters. Es werden die nach Best-Practices relevante Counters gesammelt.

## Installation

Die Installations-Dateien befinden sich in dem Verzeichnis **traces\perfmon**. Sie müssen dieses Verzeichnis lokal auf die betroffene Maschine kopieren und dann die Datei **install_perfmon.cmd** starten. Sie werden gefragt, in welches Root-Verzeichnis die Traces geschrieben werden sollen, und auch für welche SQL Server-Instanz der Trace erstellt werden soll.

Anschließend wird die PerfMon-Vorlage mit Ihren Angaben "personalisiert" und ins System eingelesen.

## Betrieb

Man kann den Zustand der Traces in PerfMon einsehen. Dafür PerfMon starten, dann auf "Data Collector Sets" gehen, dann "User Defined". Darunter kann man "MSSQL Maintenance"-Set sehen mit zwei Traces: "System" und "SQLServer".

**Man sollte den Collector-Set manuell weder stoppen noch starten.** Der Collector-Set hat einen Schedule, der die Sammlung der Werte täglich um 00:00 in ein neues Tagesverzeichnis startet, und die Sammlung geht dann jede Minute bis 23:59. Durch Einstellungen des Data-Managers für diesen Collector-Set ist sicher gestellt, dass nur die letzten 14 Tagesverzeichnisse auf der Platte im Root-Verzeichnis liegen bleiben. Somit haben Sie eine Historie der Performance-Messungen für die letzten 14 Tage.

**Es kann vorkommen, dass der Data-Manager von PerfMon nicht richtig funktioniert.** Dies kann der Fall sein, wenn das System bspw. mitten am Tag gebootet wurde o. Ä. Dann kann der Data-Manager die älteren Verzeichnisse nicht aufräumen, verhindert aber gleichzeitig, dass neue Tagesverzeichnisse erstellt werden. In diesem Fall werden neue Messungen nicht gestartet. Um das zu beheben, löschen Sie manuell einige der ältesten Tagesverzeichnisse.

## Auswertung

In jedem Tagesverzeichnis mit abgeschlossenen Messungen können Sie sowohl eine HTML-Berichts-Datei mit Zusammenfassung der Messungen sehen als auch die Dateien "System.blg" und "SQLServer.blg". Mit Doppelklick auf HTML-Datei können Sie diese im Internet-Browser betrachten. Mit Doppelklick auf der jeweiligen BLG-Datei wird diese im PerfMon für die Betrachtung der historisierten Werden eröffnet.

Sie können die BLG-Dateien auch in SQL-Server-Profiler bei Auswertung der SQL-Traces mit einbinden (über "File" / "Import Performance Data" und dann ggf. über "View" / "Performance Monitor Graph" ein- und ausblenden).

Für die genaue Auswertung konsultieren Sie bitte die entsprechende Literatur bzw. Kurs-Unterlagen von Microsoft.