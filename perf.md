# Modul perf

Das Modul enthält Routinen für Untersuchung der Performance-Probleme und Auswertung der Trace-Daten

|Routine|Typ|Ab Rel.|Zweck|Parameter|
|-|-|-|-|-|
|<Sub>usp_index_show_disabled</Sub>|SP|0.6|<Sub>Zeigt die DISABLED-Indizes in einer DB.</Sub>|<Sub>**@DBName**</Sub>|
|<Sub>usp_index_show_missing</Sub>|SP|0.6|<Sub>Zeigt die Empfehlungen des SQL Servers, welche Indizes ggf. erstellt werden müssen, und was für Performance-Gewinn würde das bringen.</Sub>|<Sub>**@DBNamePattern** = '%'<br/>**@TopRows** = 10</Sub>|
|<Sub>usp_index_show_usage</Sub>|SP|0.994|<Sub>Zeigt die tatsächliche Nutzung der Indizes einer Tabelle.</Sub>|<Sub>**@DBName**<br/>**@SchemaName**<br/>**@TableName**</Sub>|
|<Sub>usp_mdw_active_user_requests</Sub>|SP|0.99|<Sub>Zeigt die Snapshot-Auflistung der Prozesse, die zu dem gewählten Zeitpunkt liefen. Hierfür muss der [MDW-Custom-Collector "MSSQL*Maintrenance Activity Trace"](Traces) installiert sein. Es wird versucht, der am nächsten zum **@When**-Zeitpunkt liegenden Snapshot anzuzeigen. Wenn **@When**=null, dann wird der aktuelle Zeitpunkt (also "getdate()") genommen. Wenn **@InstanceName**=null, dann wird der Name der aktuellen Instanz (also "@@servername") genommen.</Sub>|<Sub>**@When** = null<br/>**@InstanceName** = null<br/>**@MDWDBName** = 'MDW'</Sub>|
