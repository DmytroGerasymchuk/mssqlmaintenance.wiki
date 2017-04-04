# Modul pol

## Inhalte
* [Ursprungsideen](#Ideas)
* [Prüfung der Policies](#Checks)
* [Definition der Policies](#Defs)
* [Konfiguration](#Config)

## Ursprungsideen <a id="Ideas"/>

Viele der Richtlinien und Best Practices, insbesondere für Installation und anschließende Wartung, wurden zuerst in dem Buch [SQL Server Architekturskizzen: Best Practices aus der Praxis](https://www.amazon.de/dp/B00NMEEFDY) beschrieben, und dann  "physisch" als Software in Rahmen dieses Projektes umgesetzt.

## Prüfung der Policies <a id="Checks"/>

Die Prüfung der Policies erolgt im Paket-Modus durch folgende Routine:

|Routine|Typ|Parameter|
|-|-|-|
|usp_check|SP|<strong>@SendMail</strong> = 1<br/><strong>@PolicyFilter</strong> = null<br/><strong>@PolicyFilterInvertMatch</strong> = 0<br/>|

Die Routine wird täglich automatisch durch einen [SQL Agent-Job](SQLAgentJobs) aufgerufen.

Standardmäßig werden alle aktiven Policies geprüft. Man kann aber durch Angabe der Policy-Nummern in einem Komma-separierten String im Parameter <strong>@PolicyFilter</strong> die Prüfung nur erwünschten Policies erzwingen.

Sollte hingegen erwünscht sein, **alle** Policies mit **Ausnahme von einigen** zu prüfen, so gibt man die **nicht** erwünschten Policy-Nummern in **@PolicyFilter** an und setzt zudem **@PolicyFilterInvertMatch** auf **1**.

## Definition der Policies <a id="Defs"/>

Jede einzelne Policy wird durch folgende Attribute definiert:
* Eindeutige Policy-Number
* Desktiptiver Name
* Processing-Order (Reihenfolge der Prüfung)
* Server- oder Datenbank-Level (Server-Level wird einmalig geprüft, Datenbank-Level für jede Datenbank)
* Prüfung nur für Online-Datenbanken durchführen? (gilt für Datenbank-Level-Policies)
* Aktiv? (in Prüfung einbeziehen?)
* Name des Moduls (einer gespeicherten Prozedur), welches die eigentliche Prüfung durchführt
* Exclusions-Liste (gilt für Datenbank-Level-Policies: welche Datenbanken nach Name oder LIKE-Pattern sollen aus der Prüfung ausgeschlossen werden?)

Die registrierten Policies sind in der Tabelle **pol.tblRegistry** eingetragen. Die Exclusions sind in der Tabelle **pol.tblProcessingExclusion** zu finden.

Dezeit werden in Rahmen von <strong>MSSQL*Maintenance</strong> folgende Policies erstellt und geprüft:

|Number|Name|Begründung|Level|Exclusions|
|-|-|-|-|-|
|<Sub>1</Sub>|<Sub>Autogrowth must be not in %</Sub>|<Sub>Autogrowth der Daten- und Log-Dateien muss immer in absoluten Werten (MB) angegeben werden, um vorhersagbares Verhalten zu gewährleisten.</Sub>|<Sub>DB</Sub>|<Sub>master</Sub>|
|<Sub>2</Sub>|<Sub>Autogrowth must be 100 MB</Sub>|<Sub>Autogrowth-Wert muss auf 100 MB gesetzt werden. Der Wert ist passend für die meisten DBs – nicht zu groß und nicht zu klein. Wenn zu groß: Timeouts bei Wachstum; wenn zu klein: logische Fragmentierung des Mediums.</Sub>|<Sub>DB</Sub>|<Sub>master, msdb, <strong>MaintDB</strong>, ReportServer, ReportServerTempDB</Sub>|
|<Sub>3</Sub>|<Sub>DB collation must be = server collation</Sub>|<Sub>I. d. R. muss jede Datenbank die gleiche Collation-Einstellung haben wie der Server, ansonsten sind z. B. Probleme mit den temporären Objekten, welche in TEMPDB abgelegt werden, möglich. Abweichung: bei SharePoint-Installationen haben die Datenbanken fast alle immer die Collation "Latin1_General_CI_AS_KS_WS"!</Sub>|<Sub>DB</Sub>|<Sub>ReportServer, ReportServerTempDB</Sub>|
|<Sub>4</Sub>|<Sub>DB compat. level must be = server Level</Sub>|<Sub>Um alle Features des SQL Servers zu nutzen, sollten Datenbanken die gleiche Versionseinstellung wie der Server haben, ansonsten ist in den betroffenen DBs nur die Nutzung älterer Features gem. Einstellung möglich.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>5</Sub>|<Sub>Last backup may not be too old</Sub>|<Sub>Weder letzter Full Backup noch (wenn anwendbar) letzter Log Backup dürfen älter als 2 Tage sein. Falls Full Backup doch zu alt ist, muss geprüft werden, ob stattdessen Differential Backup stattfand – dieser darf dann aber auch nicht älter als 2 Tage sein.</Sub>|<Sub>DB</Sub>|<Sub>tempdb</Sub>|
|<Sub>6</Sub>|<Sub>AutoClose must be turned off</Sub>|<Sub>Diese Einstellung führt dazu, dass eine Datenbank ständig heruntergefahren wird, wenn keine Verbindungen mit ihr bestehen, und wieder hoch, wenn eine Benutzersitzung damit arbeiten will. Das führt in der Praxis zum sinnlosen Mehraufwand und war nur für die Verwendung mit SQL Server Express-Engine auf sehr kleinen Rechnern gedacht.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>7</Sub>|<Sub>AutoShrink must be turned off</Sub>|<Sub>Die AutoShrink-Ereignisse entstehen unkontrolliert zu beliebigen Zeiten, z. B. gerade während hoher Datenbankaktivität, was ggf. zur zusätzlichen Verzögerungen führen kann. Daher rät Microsoft von der Verwendung dieser Option ab.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>8</Sub>|<Sub>Recovery model may not be SIMPLE</Sub>|<Sub>Um sowohl Point-In-Time-Restore zu ermöglichen als auch Datenverluste zu minimieren, sollten alle produktiven Datenbanken FULL oder BULK_LOGGED – Wiederherstellungsmodell nutzen.</Sub>|<Sub>DB</Sub>|<Sub>master, msdb, tempdb, ReportServerTempDB</Sub>|
|<Sub>9</Sub>|<Sub>All databases should be ONLINE</Sub>|<Sub>Die Datenbanken sollten nur in Ausnahmefällen, z. B. für eine kurze Wartung, auf „OFFLINE“ gesetzt werden.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>10</Sub>|<Sub>Services startup</Sub>|<Sub>SQL Server und SQL Server Agent-Dienste sollten auf einem Standalone-Server immer Startup Type = "Automatic" und in einem Cluster = "Manual" haben.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>11</Sub>|<Sub>Services accounts</Sub>|<Sub>SQL Server und SQL Server Agent-Dienste sollten immer unter einem Named-Account laufen (nicht LocalSystem, nicht LocalService, nicht NetworkService!). Grund hierfür sind Sicherheitsbedenken und eventuelle Netzwerk-Kommunikationsprobleme.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>12</Sub>|<Sub>Priority boost</Sub>|<Sub>Die Option „Boost SQL Server priority“ dürfte normalerweise nicht gesetzt werden, denn dies führt zu Steigerung der Ausführungspriorität des SQL Server-Prozesses und kann CPU-Zeit den anderen Prozessen entreißen, wie einige Windows-Kernprozesse oder Disk-Treiber, was zum Stillstand bzw. Absturz des Systems führen kann.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>13</Sub>|<Sub>Instance Name</Sub>|<Sub>Jede Instanz des SQL Servers muss über einen korrekt registrierten Namen verfügen (@@servername darf nicht NULL sein!). Zusätzlich muss der registrierte Name jeder Instanz  mit dem Namen der jeweiligen Hostmaschine anfangen.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>14</Sub>|<Sub>User databases check job</Sub>|<Sub>Job "MaintDB: Check Database (User DBs)" muss existieren und aktiv sein.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>15</Sub>|<Sub><strong>Unbelegt.</strong></Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>16</Sub>|<Sub>max degree of parallelism</Sub>|<Sub>Der Wert der Server-Option "Max Degree of Parallelism" muss einer konfigurierten Vorgabe entsprechen.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>17</Sub>|<Sub>SA account</Sub>|<Sub>"SA"-Account darf nicht deaktiviert sein. Zudem dürfen die Optionen "Enforce password policy" und "Enforce password expiration" für den "SA"-Account nicht gesetzt werden.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>18</Sub>|<Sub>Number of Virtual Log Files</Sub>|<Sub>Empfehlung von Microsoft: aus Performance-Gründen darf die Anzahl der Fragmente (Virtual Log Files) des Transaktionsprotokolls die Zahl 50 nicht überschreiten. Prüfung: für jede betroffene Datenbank "dbcc loginfo('DATENBANKNAME')" ausführen und die Anzahl der zurück gegebenen Zeilen prüfen.</Sub>|<Sub>DB</Sub>|<Sub>master, tempdb, model, msdb, <strong>MaintDB</strong></Sub>|
|<Sub>19</Sub>|<Sub>Housekeeping: orphaned exclusions</Sub>|<Sub>Es wird geprüft, ob Eintragungen in der Tabelle <strong>pol.tblProcessingExclusion</strong> oder in der Tabelle <strong>pol.tblIndividualBackupSetting</strong> existieren, aber die entspechenden Datenbanken in der Instanz in Wirklichkeit gar nicht vorhanden sind.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>20</Sub>|<Sub>Housekeeping: unneeded exclusions</Sub>|<Sub>Die Richtlinie 3 definiert, dass "DB collation must be = server collation". Wenn es vorab konfiguriert wurde, dass die Instanz einige SharePoint-Datenbanken enthält, so sind die Ausschlüsse für Richtlinie 3 für die Datenbanken mit der Collation-Einstellung "Latin1_General_CI_AS_KS_WS" nicht mehr erforderlich.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>21</Sub>|<Sub>Fatal Errors</Sub>|<Sub>Bestimmte Ereignisse sind unzulässig. Hierfür muss ERRORLOG-Protokoll des SQL Servers (aktives und ggf. letztes inaktives) analysiert werden (bspw. durch Aufrug von „xp_readerrorlog“). Es muss zumindest nach folgenden Pattern gesucht werden:<br/>%DBCC database corruption%<br/>%Stack Dump%SQLDump%<br/></Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>22</Sub>|<Sub>Job step log names</Sub>|<Sub>Die Namen der Protokoll-Dateien der Job-Steps, falls angegeben, müssen bestimmten Namenskonvention entsprechen. Vgl. UDF "udf_standard_log_name" im Modul [Jobs](Jobs).</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>23</Sub>|<Sub>Job category</Sub>|<Sub>Alle SQL Agent-Jobs müssen einer Kategorie zugeordnet sein.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>24</Sub>|<Sub>Job notification</Sub>|<Sub>Jeder SQL Agent-Job muss "On Failure" oder "On Completion" per Mail eine Benachrichtigung verschicken.</Sub>|<Sub>Server</Sub>|<Sub></Sub>|
|<Sub>25</Sub>|<Sub>Performance issues</Sub>|<Sub>Das Vorhandensein der Patterns "<strong>FlushCache: % for db %:%</strong>" oder "<strong>% I/O requests taking longer than 15 seconds</strong>" im ERRORLOG des SQL Servers deutet auf Storage-bezogene Performance-Probleme hin, weil Checkpoints zu lange in Anspruch nehmen oder Disk-I/Os unmittelbar zu langsam sind.</Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>26</Sub>|<Sub>Arithmetic Abort</Sub>|<Sub>Option „Arithmetic Abort“ sollte lt. [Microsoft](https://msdn.microsoft.com/en-us/library/ms190306(v=sql.110).aspx) immer gesetzt werden, ansonsten führt das zu Performance-Schwankungen durch falsche Ausführungspläne. Durch das Setzen der Option auf Datenbank-Ebene ist es sicher gestellt, dass auch für die Sessions, welche dies nicht explizit setzen, die Option aktiv ist.</Sub>|<Sub>Server</Sub>|<Sub>master, tempdb, model, msdb, <strong>MaintDB</strong>, ReportServer, ReportServerTempDB</Sub>|
|<Sub>27</Sub>|<Sub>Mirroring: DB must be mirrored</Sub>|<Sub>Jede Datenbank muss gespiegelt sein. <strong>Die Richtlinie ist per Default nicht aktiv!</strong></Sub>|<Sub>DB</Sub>|<Sub>master, tempdb, model, msdb, <strong>MaintDB</strong></Sub>|
|<Sub>28</Sub>|<Sub>Mirroring: Must be up and running</Sub>|<Sub>Wenn eine Datenbank gespiegelt ist, dann sollte sie sich nur in Zuständen "Synchronizing" oder "Synchronized" befinden. <strong>Die Richtlinie ist per Default nicht aktiv!</strong></Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>29</Sub>|<Sub>Mirroring: Configuration</Sub>|<Sub>Wenn eine Datenbank gespiegelt ist, dann sollten die Einstellungen "Safety Level", "Connection Timeout" und "Partner Name" den vorab konfigurierten Vorgaben entsprechen. <strong>Die Richtlinie ist per Default nicht aktiv!</strong></Sub>|<Sub>DB</Sub>|<Sub></Sub>|

## Konfiguration <a id="Config"/>

Policies werden durch einige Konfigurations-Einträge in der Tabelle **base.tblConfigValue** gesteuert:

|Eintrag|Bedeutung|Default-Wert|
|-|-|-|
|<Sub>pol.required_maxdop</Sub>|<Sub>Erwarteter Wert von "max degree of parallelism" für Policy 16.</Sub>|<Sub>0</Sub>|
|<Sub>pol.allowed_max_vlf</Sub>|<Sub>Maximale Anzahl der erlaubten Virtual Log Files für Policy 18.</Sub>|<Sub>50</Sub>|
|<Sub>pol.allow_sharepoint</Sub>|<Sub>Sind die SharePoint-Datenbanken im Server zu erwarten und darf somit DB-Collation "Latin1_General_CI_AS_KS_WS" vorkommen? Für Policies 3 und 20.</Sub>|<Sub>0</Sub>|
|<Sub>pol.mirr_safety_level</Sub>|<Sub>Erlaubter "Safety Level" bei DB-Mirroring für Policy 29 (1=asynchronous, 2=synchronous).</Sub>|<Sub>1</Sub>|
|<Sub>pol.mirr_conn_timeout</Sub>|<Sub>Erlaubter "Connection Timeout" bei DB-Mirroring für Policy 29.</Sub>|<Sub>240</Sub>|
|<Sub>pol.mirr_partner_name</Sub>|<Sub>Erlaubter "Partner Name" bei DB-Mirroring für Policy 29.</Sub>|<Sub>TCP://$$$NOTSET$$$:PORTNUMBER</Sub>|