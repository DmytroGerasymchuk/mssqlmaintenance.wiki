# DB Name Patterns

Wenn eine Routine einen Parameter mit dem Namen **@DBNamePattern** erwartet, so wird dieser wie folgt angegeben bzw. zusammen gesetzt:

* <strong>*</strong> = alle im System vorhandene Datenbanken
* **system** = die System-Datenbanken master, model, msdb
* **user** = alle Benutzer-Datenbanken (* - *system - tempdb)
* **list(dbname1,dbname2,…)**: die explizit aufgelisteten Datenbanken, getrennt durch Komma
* **list($usefedinition)**: die Komma-getrennte Liste der Datenbank-Namen soll aus der Tabelle base.tblConfigValue gelesen werden, Wert-Name „base.database_list“
* **konkretername**: eine explizit namentlich erwähnte Datenbank
Zuerst wird vor der Ausführung der entsprechenden Routine die Liste der betroffenen Datenbanken zusammen gestellt.

Danach werden:
* In jedem Fall die Datenbanken aus der Liste entfernt, die nicht ONLINE sind.
* In manchen Fällen, falls zutrifft - bspw. wenn eine schreibende Operation wie "Update Statistics" angefordert wird - werden auch die READ_ONLY-Datenbanken aus der Liste entfernt.
Entsprechende Meldungen werden in der Ausgabe der Routine angezeigt.