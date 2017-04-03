# **usp_backup**: detaillierte Beschreibung

## Inhalte
* [Konfiguration](#Konfiguration)
* [Funktionsweise](#Funktionsweise)

## Konfiguration <a id="Konfiguration"/>
Die Routine für Datenbank-Sicherung wird sowohl durch übergebene Parameter als auch über einige Einträge in einigen zentralen Konfigurations-Tabellen gesteuert.

Parameter:

|Parameter|Bedeutung|Default-Wert|Werte-Bereich|
|-|-|-|-|
|@DBNamePattern|Was soll gesichert werden?| |S. [DB Name Patterns](DB-Name-Patterns)|
|@BackupMode|Art der Sicherung|**F**|F=Full, D=Diff, T=TX-Log|
|@Verify|Backup-Medium nach der Sicherung prüfen|**1**|1=Ja, 0=Nein|

Konfigurations-Einträge in der Tabelle **base.tblConfigValue**:

|Eintrag|Bedeutung|Default-Wert|Kommentar|
|-|-|-|-|
|<Sub>maint.backup_path</Sub>|<Sub>Root-Verzeichnis für alle Verzeichnisse für Sicherungen der einzelnen Datenbanken</Sub>|<Sub>**$$$NOTSET$$$**</Sub>|<Sub>Setzen Sie auf den gewünschten Wert unmittelbar nach der Installation!</Sub>|
|<Sub>maint.backup_retention_days</Sub>|<Sub>Vorhaltezeitraum, Tage, für Sicherungsmedien auf der Platte</Sub>|<Sub>**4**</Sub>| |
|<Sub>maint.notify_operator</Sub>|<Sub>Operator, der über alle Probleme und Unregelmäßigkeiten während des Backups informiert werden soll.</Sub>|<Sub>**MaintDB-DBA**</Sub>| |
|<Sub>maint.backup_temp_path</Sub>|<Sub>Temp-Verzeichnis zum Zwischenspeichern der Backups</Sub>| |<Sub>Dieser Wert ist standardmäßig nicht eingetragen. Sie können diesen Eintrag erstellen, um bspw. Sicherungen erst Mal lokal auszuführen und ggf. Medium zu prüfen, und erst dann auf als Freigabe im Netz vorhandenen **maint.backup_path** zu verschieben. Dadurch kann die Anzahl der Netzwerk-Operationen reduziert werden.</Sub>|

Konfigurations-Einträge in der Tabelle **base.tblIndividualBackupSetting**:

Die globalen Server-weiten Einstellungen für Vorhaltezeitraum der Sicherungsmedien auf der Platte werden durch den oben erwähnten Eintrag **maint.backup_retention_days** der Tabelle **base.tblConfigValue** gesteuert. Manchmal besteht Bedarf, für einzelne Datenbanken individuelle Vorhaltezeiträume zu verwenden: bspw. für sehr kleine DBs kann man mehr, für sehr große - weniger Tage vorhalten. In diesem Fall kann man einen Eintrag mit dem Namen der Datenbank und dem gewünschten Vorhaltezeitraum in der Tabelle **base.tblIndividualBackupSetting** erstellen.

## Funktionsweise <a id="Funktionsweise"/>

Die Backup-Routine führ für jede durch Pattern angegebene Datenbank die folgenden drei Phasen durch:

### (1) Prüf-Phase

Es wird geprüft, ob Voraussetzungen erfüllt sind: alle Parameter sind korrekt angegeben, Root-Ziel-Verzeichnis existiert, und Unterverzeichnis für die konkrete Datenbank auch existiert. Falls nicht, wird ein Unterverzeichnis mit dem Name = **Name der zu sichernden Datenbank** erstellt.

Ferner, wenn TX-Log-Backup angefordert wird, und die betroffene Datenbank sich in SIMPLE-Recovery-Model befindet, so wir nur ein Hinweis angezeigt, es findet kein Abbruch mit Fehler statt.

### (2) Sicherungs-Phase

Es wird eine Sicherung durchgeführt gemäß Anforderung.

Falls dies eine TX-Log-Sicherung ist und ein Fehler auftritt, so wird zuerst geschaut: kann es sein, dass es noch keine Vollsicherungen für diese Datenbank auf diesem System gab (dies ist nämlich die Voraussetzung für eine TX-Log-Sicherung)? Wenn ja, so wird Sicherungs-Art automatisch zu Vollsicherung konvertiert.

Das Sicherungs-Medium wird direkt ins Ziel geschrieben oder, falls Parameter **maint.backup_temp_path** gesetzt ist, in ein Zwischenverzeichnis. Der Name des Sicherungs-Mediums hat Präfix **dbname_JJJJMMTT_SSMMss** und Suffix und Endung **_full.bak** für Vollsicherung, **_diff.bak** für differentielle Sicherung und **_tran.trn** für TX-Log-Sicherung.

Nun wird, falls **@Validate = 1**, noch ein RESTORE VERIFYONLY ausgeführt.

Anschließend, falls Sicherung in ein Zwischenverzeichnis geschrieben wurde, wird das Sicherungsmedium ins endgültige Ziel-Verzeichnis verschoben.

### (3) Bereinigungs-Phase

Zuerst wird Cut-Off-Zeitstempel errechnet. Alles, was **vor** diesem Datum liegt, wird im Zielverzeichnis gelöscht. Berechnung ist: AktuellesDatum - EffektiverVorhaltezeitraumInTagen, wobei der effektive Vorhaltezeitraum entweder aus der Einstellung **maint.backup_retention_days** genommen oder durch einen Eintrag in **base.tblIndividualBackupSetting** überschrieben wird.

Bei **Vorhaltezeitraum 1 Tag** heißt also, dass noch **Dateien, die 1 Tag alt sind** (also noch von gestern 00:00) behalten werden, usw.

Nun wird geprüft, ob im Zielverzeichnis die differentiellen oder TX-Log-Sicherungen liegen. Falls ja, muss eine **Korrektur des Cut-Off-Zeitstempels** stattfinden. Grund: wenn wir Diff- oder TX-Log-Sicherungen von einem bestimmten Tag behalten wollen, dann können sie für die eventuelle Wiederherstellung nur zusammen mit der dazugehörigen Vollsicherung verwendet werden. Somit muss auch die letzte Vollsicherung vor Cut-Off-Zeitpunkt aus der Löschung ausgeschlossen werden. In einem adaptiven Verfahren wird nun die letzte relevante Vollsicherung gesucht und Cut-Off-Zeitstempel um 2 Minuten vor dieser Sicherung gesetzt.

Anschließend werden aus dem Zielverzeichnis alle Dateien gelöscht, welche Zeitstempel im Namen haben, der kleiner ist als Cut-Off-Zeitstempel.