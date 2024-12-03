<div class="wikidoc">
<h1>Modul tools</h1>
<p>In diesem Modul sind die kleinen Routinen enthalten,&nbsp;die helfen, viele nicht kategorisierte Aufgaben im Alltag zu bew&auml;ltigen.</p>
<table>
<tbody>
<tr>
<th>Routine</th>
<th>Typ</th>
<th>Ab&nbsp;Rel.</th>
<th>Zweck</th>
<th>Parameter</th>
</tr>

<tr>
<td><Sub>usp_db_info</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.4</p>
</td>
<td><Sub>Zeigt die wichtigsten Informationen aller Datenbanken in tabellarischer Form oder detaillierte Speicherverteilung einer einzelnen Datenbank.</Sub></td>
<td>
<p><Sub><strong>@DBName</strong> = null<br>
<br>
Ggf. Name der Datenbank, f&uuml;r welche die detaillierten Infos angezeigt werden sollen.</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_db_object_storage_info</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.994</p>
</td>
<td><Sub>Zeigt diverse Speicheroptionen der Tabellen und Indizes (Heaps, Clustered- und Non-Clustered-Indizes), wie Verteilung auf Partitionen, Filegroups, sowie Einstellung für Data-Compression.</Sub></td>
<td>
<p><Sub><strong>@DBName</strong><br>
<br>
Name der Datenbank, f&uuml;r welche die Infos angezeigt werden sollen.</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_who3</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.4</p>
</td>
<td><Sub>Als Nachfolger der Standard-SQL Server-Routinen sp_who und sp_who2 zeigt diese Prozedur die detaillierten Informationen &uuml;ber die vorhandenen Sitzungen und laufende Abfragen.</Sub></td>
<td>
<p><Sub><strong>@ActiveOnly</strong> = 0<strong><br>
@ProgramNamePattern</strong> = '%'<br>
<strong>@DBNamePattern</strong> = '%'<br>
<strong>@LoginNamePattern</strong> = '%'<br>
<strong>@HostNamePattern</strong> = '%'<br>
<br>
ActiveOnly hilft, nur die aktiven&nbsp;Sitzungen (mit laufenden Abfragen) auszufiltern.<br>
<br>
Die restlichen Patterns-Argumente filtern Sitzungen &uuml;ber LIKE nach entsprechenden Attributen.</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_get_vlf_number</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.4</p>
</td>
<td><Sub>Gibt als numerischen Return-Result die Anzahl der VLF (Virtual Log Files) im Transaktionsprotokoll der angegebenen Datenbank.</Sub></td>
<td>
<p><Sub><strong>@DBName</strong></Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_html_from_query</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.4</p>
</td>
<td><Sub>F&uuml;hrt eine SELECT-Abfrage aus und formatiert das Ergebnis in einen String als HTML-Tabelle. Oder formatiert auf dieselbe Art und Weise bereits als XML vorliegenden Ergebnisse. In diesem Fall muss SELECT vorher mit
<strong>for xml raw, type, elements xsinil</strong> ausgef&uuml;hrt werden.</Sub></td>
<td>
<p><Sub><strong>@Query<br>
@HTML</strong> output<br>
<strong>@QueryIsXmlResult</strong> = 0</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_disk_space_check</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.4</p>
</td>
<td><Sub>Importiert die XML-Ausgabe einer externen WMI-Abfrage &uuml;ber Disk-Volume-Belegung und pr&uuml;ft sie auf das &Uuml;berschreiten der zul&auml;ssigen Grenzen. Verschickt einen Alert-Bericht per Mail, falls erforderlich. Diese Routine ist als 2. Schritt
 des entsprechenden&nbsp;<a href="./SQLAgentJobs">SQL Agent-Jobs</a> zu betrachten.</Sub></td>
<td>
<p><Sub><strong>@SendMail</strong> = 1</Sub></p>
</td>
</tr>

<tr>
<td><Sub>udf_real_win_service_name</Sub></td>
<td>
<p>UDF</p>
</td>
<td>
<p>0.5</p>
</td>
<td><Sub>Gibt den tats&auml;chlichen Namen des Windows-Services zur&uuml;ck, ggf. mit Pr&auml;fix und &quot;$&quot;-Zeichen. Wird intern verwendet.</Sub></td>
<td>
<p><Sub><strong>@FullNameIfDefaultInstance<br>
@PrefixIfNamedInstance</strong></Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_service_info</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.5</p>
</td>
<td><Sub>Gibt die Informationen &uuml;ber einen SQL Server-/SQL-Agent-Windows-Service zur&uuml;ck wie Real-Name, Auto-Start, Startup-Account. Wird intern verwendet (aus dem
<a href="./pol">pol</a>-Modul).</Sub></td>
<td>
<p><Sub><strong>@FullNameIfDefaultInstance<br>
@PrefixIfNamedInstance<br>
<br>
@real_service_name </strong>output<strong><br>
@auto_start </strong>output<strong><br>
@Startup_account </strong>Output</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_mirroring</Sub></td>
<td>
<p>SP</p>
</td>
<td>
<p>0.994</p>
</td>
<td><Sub>Zeigt den Status der gespiegelten Datenbanken. Nach Wunsch pausiert oder setzt fort das Mirroring für alle Datenbanken (Wert <strong>suspend</strong> bzw. <strong>resume</strong> für <strong>@Operation</strong>-Parameter.</Sub></td>
<td>
<p><Sub>
<strong>@Operation</strong> = 'show'
</Sub></p>
</td>
</tr>

<tr>
<td><Sub>usp_perm_info</Sub></td>
<td>SP</td>
<td>0.994</td>
<td><Sub>Listet Berechtigungen eines Datenbank-Principals auf, welche sowohl auf die Datenbank selbst als auch auf die Objekte vergeben sind. Detaillierte Beschreibung s.
<a href="./UspPermInfoDescription">hier</a>.</Sub></td>
<td>
<p><Sub>
<strong>@DBName</strong><br>
<strong>@PrincipalName</strong><br>
<strong>@SchemaNamePattern</strong> = '%'<br>
<strong>@ObjectNamePattern</strong> = '%'<br>
<strong>@ObjectTypePattern</strong> = '%'<br>
<strong>@PermissionNamePattern</strong> = '%'<br>
<strong>@PermissionStatePattern</strong> = '%'<br>
<strong>@SuppressConnectPermission</strong> = 0<br>
<strong>@SuppressToClauseInPermissionSql</strong> = 0<br>
</Sub></p>
</td>
</tr>

</tbody>
</table>
</div><div class="ClearBoth"></div>