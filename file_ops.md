# file_ops

In dem Schema **file_ops** in der Wartungsdatenbank sind einige Routinen enthalten, die in einer CLR-Assembly mit C# realisiert wurden und vom einigen Wartungs-Routinen verwendet werden, um bspw. die Sicherungs-Dateien zu verwalten.

Es stehen folgende Routinen zur Verfügung, genannt in Anlehnung an entsprechende UNIX-Kommandos:

* Table-Valued Funktion **file_ops.ls**: Dateien in einem Verzeichnis nach Pattern auflisten
* Prozedur **file_ops.mv**: Datei verschieben
* Prozedur **file_ops.ren**: Datei umbenennen
* Prozedur **file_ops.rm**: Datei löschen
