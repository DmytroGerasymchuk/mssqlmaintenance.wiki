<div class="wikidoc">
<h1>Modul maint</h1>
<p>In diesem Modul sind Routinen f&uuml;r eine standardisierte Erledigung diverser Wartungsaufgaben gesammelt.<br>
<br>
Im Falle der Verwendung der Datenbank-Namen-Patterns als Parameter einer Routine s.
<a href="./DB-Name-Patterns">DB Name Patterns</a> f&uuml;r mehr Informationen.<br>
<br>
</p>
<table>
<tbody>
<tr>
<th style="text-align:left">Routine</th>
<th style="text-align:left">Typ</th>
<th style="text-align:left">Ab Rel.&nbsp;</th>
<th style="text-align:left">Zweck</th>
<th style="text-align:left">Parameter</th>
</tr>

<tr>
<td>usp_updatestats</td>
<td>SP</td>
<td>0.3</td>
<td><Sub>Aktualisiert alle Statistiken der angegebenen Datenbanken mit Aufruf von sp_updatestats.</Sub></td>
<td><Sub><strong>@DBNamePattern</strong></Sub></td>
</tr>

<tr>
<td>usp_index_maint</td>
<td>SP</td>
<td>0.3</td>
<td><Sub>Analysiert die Fragmentierung der Indizes und&nbsp;f&uuml;hrt ggf. erforderliche Aktionen aus (REORGANIZE / REBUILD). Kommt mit partitionierten Objekten klar und bearbeitet einzelne Partitionen unabh&auml;ngig voneinander. Falls Datenbank in FULL-Recovery
 l&auml;uft, schaltet, falls m&ouml;glich, f&uuml;r die Zeit der Wartung auf BULK_LOGGED-Recovery um.</Sub></td>
<td>
<p><Sub><strong>@DBNamePattern<br>
@MinFragPrctToReorg</strong> = 10.0<strong><br>
@MinFragPrctToRebuild</strong> = 30.0<strong><br>
@DisableRecoveryModelSwitching </strong>= 0<strong><br>
@Verbose</strong> = 0</Sub></p>
</td>
</tr>

<tr>
<td>usp_db_check</td>
<td>SP</td>
<td>0.4</td>
<td><Sub>F&uuml;hrt DBCC CHECKDB WITH PHYSICAL_ONLY, NO_INFOMSGS aus.</Sub></td>
<td>
<p><Sub><strong>@DBNamePattern</strong></Sub></p>
</td>
</tr>

<tr>
<td>usp_db_shrink</td>
<td>SP</td>
<td>0.4</td>
<td><Sub>F&uuml;hrt DBCC SHRINKDATABASE (TRUNCATEONLY) aus, also gibt den nicht-benutzten Platz am Ende der Medien zur&uuml;ck.</Sub></td>
<td>
<p><Sub><strong>@DBNamePattern</strong></Sub></p>
</td>
</tr>

<tr>
<td>usp_log_shrink</td>
<td>SP</td>
<td>0.994</td>
<td><Sub>F&uuml;hrt DBCC SHRINKFILE zu der angegebenen Maximalgröße (in MB) für jede Transaktionsprotokoll-Datei der betroffenen Datenbanken aus.</Sub></td>
<td>
<p><Sub><strong>@DBNamePattern</strong><br/><strong>@MaxLogFileSize</strong></Sub></p>
</td>
</tr>

<tr>
<td>usp_log_shrink_force_one_db</td>
<td>SP</td>
<td>0.994</td>
<td><Sub>Versucht, die Verkleinerung zu der angegebenen Maximalgröße (in MB) für jede Transaktionsprotokoll-Datei der angegebenen Datenbank zu erzwingen. Zuerst wird DBCC SHRINKFILE ausgeführt, dann TX-Log-Sicherung, dann wieder DBCC SHRINKFILE. Damit wird sichergestellt, dass die Verkleinerung tatsächlick klappt, und nicht durch noch zu sichernde VLFs am Ende der TX-Log-Dateien verhindert wird.</Sub></td>
<td>
<p><Sub><strong>@DBName</strong><br/><strong>@MaxLogFileSize</strong></Sub></p>
</td>
</tr>

<tr>
<td>usp_history_cleanup</td>
<td>SP</td>
<td>0.4</td>
<td><Sub>Bereinigt diverse Log-Eintr&auml;ge im System (Maintenance Plan Logs, SQL Agent Job History, Backup History, DBMail-Logs und -SentItems).</Sub></td>
<td>
<p><Sub><strong>&nbsp;</strong></Sub></p>
</td>
</tr>

<tr>
<td>usp_backup</td>
<td>SP</td>
<td>0.4</td>
<td><Sub>F&uuml;hrt die angeforderte Sicherung aus (Full /&nbsp;Differential / TX-Log) auf Disk. Dabei erstellt alle notwendigen Verzeichnisse, pr&uuml;ft ggf. Backup-Medien, arbeitet - wenn erforderlich - mit einem Zwischenverzeichnis, und anschlie&szlig;end f&uuml;hrt
 intelligente Bereinigung der Backup-Dateien aus, ausgehend von gesetztem Vorhaltezeitraum. Detaillierte Beschreibung s.
<a href="./UspBackupDescription">hier</a>.</Sub></td>
<td>
<p><Sub><strong>@DBNamePattern<br>
@BackupMode</strong> = 'F'<strong><br>
</strong><strong>@Verify</strong> = 1&nbsp;</Sub></p>
</td>
</tr>

</tbody>
</table>
</div><div class="ClearBoth"></div>