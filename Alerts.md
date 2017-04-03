# Alerts

Es werden standardmäßig die nachfolgend aufgelistete wichtige Alerts angelegt. Die Namen der Alerts beginnen mit $(MaintDBName), d. h. standardmäßig heißen die Alerts **MaintDB-AlertSuffix**. In der nachfolgenden Tabelle sind nur die Alerts-Suffixe aufgeführt.


|Alert Suffix|Für Error-Code?|Für Severity?|
|-|-|-|
|Filegroup Overflow|1105|-|
|TX Log Full|9002|-|
|No Catalog Entry Found|608|-|
|Severity 21 Errors|-|21|

Alle Alerts sind standardmäßig konfiguriert für:
* @delay_between_responses=3600 (also frühestens alle 60 Minuten erneut alarmieren)
* @include_event_description_in=1