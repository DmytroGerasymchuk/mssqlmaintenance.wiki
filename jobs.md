<div class="wikidoc">
<h1>Modul jobs</h1>
<p>In diesem Modul sind Routinen gesammelt, welche der Erleichterung der Arbeit mit SQL Agent-Jobs dienen.<br>
<br>
</p>
<table>
<tbody>
<tr>
<th>Routine</th>
<th>Typ</th>
<th>Ab Rel.</th>
<th>Zweck</th>
<th>Parameter</th>
</tr>
<tr>
<td>udf_is_system_job</td>
<td>UDF</td>
<td>0.5</td>
<td>Gibt BIT zur&uuml;ck, ob der Job ein System- oder User-Job ist, anhand der LIKE-Patterns in der Tabelle
<strong>jobs.tblSysjobNamePattern</strong></td>
<td><strong>@JobName</strong></td>
</tr>
<tr>
<td>
<p>udf_standard_log_name</p>
</td>
<td>UDF</td>
<td>0.5</td>
<td>Gibt standardisierten Disk-Namen, der f&uuml;r die Ausgabe der Schritte der User-Jobs verwendet werden sollte. In Format
<strong>&lt;pfad&gt;\[job-name].[step-name].txt</strong>.</td>
<td><strong>@JobName<br>
@StepName</strong></td>
</tr>
<tr>
<td>
<p>usp_check_log_names</p>
</td>
<td>SP</td>
<td>0.5</td>
<td>Pr&uuml;ft die Steps der User-Jobs, ob die Namens-Konvention f&uuml;r Ausgabe-Dateien eingehalten wurde. Als RETURN-Wert wird die Anzahl der gefundenen Unstimmigkeiten zur&uuml;ck gegeben. Bei Wunsch kann automatische Korrektur durchgef&uuml;hrt werden.</td>
<td><strong>@AutoFix</strong> = 0<strong><br>
@Silent</strong> = 0</td>
</tr>
<tr>
<td>
<p>usp_get_current_job_state&nbsp;</p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p>Pr&uuml;ft den aktuellen Laufstatus eines Jobs. Als RETURN-Wert wird zur&uuml;ck gegeben: (-1) = bei Pr&uuml;fung ist ein Fehler aufgetreten, (0) = Job l&auml;uft nicht, (<strong>x</strong>) = Job l&auml;uft gerade im
<strong>x</strong>ten Schritt.</p>
</td>
<td><strong>@JobName</strong></td>
</tr>
<tr>
<td>
<p>udf_get_step_id_by_name</p>
</td>
<td>UDF</td>
<td>0.5</td>
<td>
<p>Gibt <strong>step_id</strong> des entsprechenden Job-Steps zur&uuml;ck.</p>
</td>
<td style="width:200px">
<p><strong>@JobName<br>
@StepName</strong></p>
</td>
</tr>
<tr>
<td>
<p>usp_analyze_run_history</p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p>Zeigt Laufzeiten des Jobs und des gew&auml;hlten Steps (per ID oder Name). Es werden Abweichungen (Deviations) zu dem laufenden Durchschnitt der letzten 60 Messungen berechnet und angezeigt. Ferner wird eine Art Diagramm f&uuml;r jede Ausf&uuml;hrung angezeigt,
 um schnell visuell die &quot;Ausrei&szlig;er&quot; zu finden und Trends zu bestimmen. <strong>
Steht nur ab SQL Server 2012 und h&ouml;her zur Verf&uuml;gung!</strong></p>
</td>
<td style="width:200px">
<p><strong>@JobName<br>
@StepId</strong> = null<strong><br>
@StepName</strong> = null<strong><br>
@MinimalDeviation&nbsp;</strong> = 0.0<strong><br>
@IncludeFailed</strong> = 1<strong><br>
@DiagStepMinutes float</strong> = 10.0</p>
</td>
</tr>
<tr>
<td>
<p>usp_add_step</p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p>Erstellt einen neuen Job-Step in existierendem Job auf der gew&uuml;nschten Position (@Position = null bedeutet &quot;am Ende hinzuf&uuml;gen&quot;). Hierbei wird der Name des Log-Files f&uuml;r den neuen Step auf Standard-Wert mittels
<strong>udf_standard_log_name</strong> gesetzt. Wenn Job-Step bereits existiert, wird nur Hinweis angezeigt, man kann aber die Generierung eines Fehlers erzwingen.</p>
</td>
<td style="width:200px">
<p><strong>@JobName<br>
@StepName</strong><strong><br>
@Command<br>
@Subsystem</strong> = 'T-SQL'<strong><br>
@DatabaseName </strong>= null<strong><br>
@DatabaseUserName </strong>= null<strong><br>
@ProxyName</strong> = null<strong><br>
@ErrorIfStepAlreadyExists</strong> = 0<strong><br>
@Position</strong> = null<strong><br>
</strong><br>
Die Liste der m&ouml;glichen Werte f&uuml;r Parameter <strong>@Subsystem</strong> s. in der Doku der System-Routine sp_add_jobstep. Dies sind u. A.: ACTIVESCRIPTING, CMDEXEC, PowerShell usw.</p>
</td>
</tr>
</tbody>
</table>
</div><div class="ClearBoth"></div>