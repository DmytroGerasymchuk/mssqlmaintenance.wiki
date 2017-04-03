# Upgrade

Die Kommandozeilen-Datei **install_maintdb.cmd** und die Skripte für Module, Jobs, usw. sind so umgesetzt, dass man jede Zeit den Installer von neuem Release starten kann: dabei werden nur neue Funktionalitäten hinzugefügt und bestehende Konfigurationseinträge, Jobs usw. werden nicht überschrieben.

Zu beachten ist, dass bei einer erneuten Installation die Einstellungen des Installers (maßgebend ist die Datei **install_maintdb.ini** und die interaktiven Antworten auf eventuelle Fragen des Kommandozeilen-Skripts) gleich sind wie bei der ursprünglichen Installation.