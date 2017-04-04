# Modul pol

Vorhanden erst ab Basis-Release 0.5. Dokumentation wird noch erstellt.

Viele der Richtlinien und Best Practices, insbesondere für Installation und anschließende Wartung, wurden zuerst in dem Buch [SQL Server Architekturskizzen: Best Practices aus der Praxis](https://www.amazon.de/dp/B00NMEEFDY) beschrieben, und dann  "physisch" als Software in Rahmen dieses Projektes umgesetzt.

Die Prüfung der Policies erolgt im Paket-Modus durch folgende Routine:

|Routine|Typ|Parameter|
|-|-|-|
|usp_check|SP|<strong>TBD!</strong>|

Jede einzelne Policy wird durch folgende Attribute definiert:
* Eindeutige Policy-Number
* Desktiptiver Name
* Processing-Order (Reihenfolge der Prüfung)
* Server- oder Datenbank-Level (Server-Level wird einmalig geprüft, Datenbank-Level für jede Datenbank)
* Prüfung nur für Online-Datenbanken durchführen? (gilt für Datenbank-Level-Policies)
* Aktiv? (in Prüfung einbeziehen?)
* Name des Moduls (einer gespeicherten Prozedur), welches die eigentliche Prüfung durchführt
* Exclusions-Liste (gilt für Datenbank-Level-Policies: welche Datenbanken nach Name oder LIKE-Pattern sollen aus der Prüfung ausgeschlossen werden?)

Dezeit werden in Rahmen von MSSQL*Maintenance folgende Policies erstellt und geprüft:

|Number|Name|Begründung|Exclusions|
|-|-|-|-|
|1|Autogrowth must be not in %| | |
|2|Autogrowth must be 100 MB| | |
|3|DB collation must be = server collation| | |
|4|DB compat. level must be = server Level| | |
|5|Last backup may not be too old| | |