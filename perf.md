# Modul perf

Das Modul enthält Routinen für Untersuchung der Performance-Probleme und Auswertung der Trace-Daten

|Routine|Typ|Ab Rel.|Zweck|Parameter|
|-|-|-|-|-|
|usp_index_show_disabled|SP|0.6|<Sub>Zeigt die DISABLED-Indizes in einer DB.</Sub>|<Sub>**@DBName**</Sub>|
|usp_index_show_missing|SP|0.6|<Sub>Zeigt die Empfehlungen des SQL Servers, welche Indizes ggf. erstellt werden müssen, und was für Performance-Gewinn würde das bringen.</Sub>|<Sub>**@DBNamePattern** = '%'<br/>**@TopRows** = 10</Sub>|