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
<td><Sub>udf_is_system_job</Sub></td>
<td>UDF</td>
<td>0.5</td>
<td><Sub>Gibt BIT zur&uuml;ck, ob der Job ein System- oder User-Job ist, anhand der LIKE-Patterns in der Tabelle
<strong>jobs.tblSysjobNamePattern</strong></Sub></td>
<td><Sub><strong>@JobName</strong></Sub></td>
</tr>

<tr>
<td>
<p><Sub>udf_standard_log_name</Sub></p>
</td>
<td>UDF</td>
<td>0.5</td>
<td><Sub>Gibt standardisierten Disk-Namen, der f&uuml;r die Ausgabe der Schritte der User-Jobs verwendet werden sollte. In Format
<strong>&lt;pfad&gt;\[job-name].[step-name].txt</strong>.</Sub></td>
<td><Sub><strong>@JobName<br>
@StepName</strong></Sub></td>
</tr>

<tr>
<td>
<p><Sub>usp_check_log_names</Sub></p>
</td>
<td>SP</td>
<td>0.5</td>
<td><Sub>Pr&uuml;ft die Steps der User-Jobs, ob die Namens-Konvention f&uuml;r Ausgabe-Dateien eingehalten wurde. Als RETURN-Wert wird die Anzahl der gefundenen Unstimmigkeiten zur&uuml;ck gegeben. Bei Wunsch kann automatische Korrektur durchgef&uuml;hrt werden.</Sub></td>
<td><Sub><strong>@AutoFix</strong> = 0<strong><br>
@Silent</strong> = 0</Sub></td>
</tr>

<tr>
<td>
<p><Sub>usp_get_current_job_state</Sub></p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p><Sub>Pr&uuml;ft den aktuellen Laufstatus eines Jobs. Als RETURN-Wert wird zur&uuml;ck gegeben: (-1) = bei Pr&uuml;fung ist ein Fehler aufgetreten, (0) = Job l&auml;uft nicht, (<strong>x</strong>) = Job l&auml;uft gerade im
<strong>x</strong>ten Schritt.</Sub></p>
</td>
<td><Sub><strong>@JobName</strong></Sub></td>
</tr>

<tr>
<td>
<p><Sub>udf_get_step_id_by_name</Sub></p>
</td>
<td>UDF</td>
<td>0.5</td>
<td>
<p><Sub>Gibt <strong>step_id</strong> des entsprechenden Job-Steps zur&uuml;ck.</Sub></p>
</td>
<td>
<p><Sub><strong>@JobName<br>
@StepName</strong></Sub></p>
</td>
</tr>

<tr>
<td>
<p><Sub>usp_analyze_run_history</Sub></p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p><Sub>Zeigt Laufzeiten des Jobs und des gew&auml;hlten Steps (per ID oder Name). Es werden Abweichungen (Deviations) zu dem laufenden Durchschnitt der letzten 60 Messungen berechnet und angezeigt. Ferner wird eine Art Diagramm f&uuml;r jede Ausf&uuml;hrung angezeigt,
 um schnell visuell die &quot;Ausrei&szlig;er&quot; zu finden und Trends zu bestimmen. <strong>
Steht nur ab SQL Server 2012 und h&ouml;her zur Verf&uuml;gung!</strong></Sub></p>
</td>
<td>
<p><Sub><strong>@JobName<br>
@StepId</strong> = null<strong><br>
@StepName</strong> = null<strong><br>
@MinimalDeviation&nbsp;</strong> = 0.0<strong><br>
@IncludeFailed</strong> = 1<strong><br>
@DiagStepMinutes float</strong> = 10.0</Sub></p>
</td>
</tr>

<tr>
<td>
<p><Sub>usp_add_step</Sub></p>
</td>
<td>SP</td>
<td>0.5</td>
<td>
<p><Sub>Erstellt einen neuen Job-Step in existierendem Job auf der gew&uuml;nschten Position (@Position = null bedeutet &quot;am Ende hinzuf&uuml;gen&quot;). Hierbei wird der Name des Log-Files f&uuml;r den neuen Step auf Standard-Wert mittels
<strong>udf_standard_log_name</strong> gesetzt. Wenn Job-Step bereits existiert, wird nur Hinweis angezeigt, man kann aber die Generierung eines Fehlers erzwingen.</Sub></p>
</td>
<td>
<p><Sub><strong>@JobName<br>
@StepName</strong><strong><br>
@Command<br>
@Subsystem</strong> = 'T-SQL'<strong><br>
@DatabaseName </strong>= null<strong><br>
@DatabaseUserName </strong>= null<strong><br>
@ProxyName</strong> = null<strong><br>
@ErrorIfStepAlreadyExists</strong> = 0<strong><br>
@Position</strong> = null<strong><br>
</strong><br>
Die Liste der m&ouml;glichen Werte f&uuml;r Parameter <strong>@Subsystem</strong> s. in der Doku der System-Routine sp_add_jobstep. Dies sind u. A.: ACTIVESCRIPTING, CMDEXEC, PowerShell usw.</Sub></p>
</td>
</tr>

<tr>
<td>
<p><Sub>usp_wait_for_completion</Sub></p>
</td>
<td>SP</td>
<td>0.994</td>
<td>
<p><Sub>Wartet, bis alle Jobs, deren Namen dem angegebenen LIKE-Pattern entsprechen, beendet sind. Die Wartezeit wird durch Timeout-Angabe begrenzt; ist diese Zeit überschritten, wird ein Fehler generiert.<br />
<br />
Sollte diese Routine aus einem SQL Agent-Job-Schritt aufgerufen werden, so kann man als <strong>@SelfId</strong> die ID des aufrufenden Jobs übergeben - bspw. mittels $(ESCAPE_NONE(JOBID)) - damit bei Pattern-Matching durch <strong>@JobNameLikePattern</strong> keine Deadlock-Situation entsteht, wenn der Job auf sich selbst wartet.
</Sub></p>
</td>
<td>
<p>
<Sub>
<strong>@JobNameLikePattern</strong><br>
<strong>@MaximumWaitTimeMinutes</strong>
<strong>@SelfId</strong> = null
</Sub>
</p>
</td>
</tr>

</tbody>
</table>
</div><div class="ClearBoth"></div>