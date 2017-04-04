# Modul pol

## Inhalte
* [Ursprungsideen](#Ideas)
* [Prüfung der Policies](#Checks)
* [Definition der Policies](#Defs)

## Ursprungsideen <a id="Ideas"/>

Viele der Richtlinien und Best Practices, insbesondere für Installation und anschließende Wartung, wurden zuerst in dem Buch [SQL Server Architekturskizzen: Best Practices aus der Praxis](https://www.amazon.de/dp/B00NMEEFDY) beschrieben, und dann  "physisch" als Software in Rahmen dieses Projektes umgesetzt.

## Prüfung der Policies <a id="Checks"/>

Die Prüfung der Policies erolgt im Paket-Modus durch folgende Routine:

|Routine|Typ|Parameter|
|-|-|-|
|usp_check|SP|<strong>TBD!</strong>|

Diese Routine wird täglich automatisch durch einen [SQL Agent-Job](SQLAgentJobs) aufgerufen.

## Definition der Policies <a id="Defs"/>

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

|Number|Name|Begründung|Level|Exclusions|
|-|-|-|-|-|
|<Sub>1</Sub>|<Sub>Autogrowth must be not in %</Sub>|<Sub>Autogrowth der Daten- und Log-Dateien muss immer in absoluten Werten (MB) angegeben werden, um vorhersagbares Verhalten zu gewährleisten.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>2</Sub>|<Sub>Autogrowth must be 100 MB</Sub>|<Sub>Autogrowth-Wert muss auf 100 MB gesetzt werden. Der Wert ist passend für die meisten DBs – nicht zu groß und nicht zu klein. Wenn zu groß: Timeouts bei Wachstum; wenn zu klein: logische Fragmentierung des Mediums.</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>3</Sub>|<Sub>DB collation must be = server collation</Sub>|<Sub>I. d. R. muss jede Datenbank die gleiche Collation-Einstellung haben wie der Server, ansonsten sind z. B. Probleme mit den temporären Objekten, welche in TEMPDB abgelegt werden, möglich. Abweichung: bei SharePoint-Installationen haben die Datenbanken fast alle immer die Collation „Latin1_General_CI_AS_KS_WS“!</Sub>|<Sub>DB</Sub>|<Sub></Sub>|
|<Sub>4</Sub>|<Sub>DB compat. level must be = server Level</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>5</Sub>|<Sub>Last backup may not be too old</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>6</Sub>|<Sub>AutoClose must be turned off</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>7</Sub>|<Sub>AutoShrink must be turned off</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>8</Sub>|<Sub>Recovery model may not be SIMPLE</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>9</Sub>|<Sub>All databases should be ONLINE</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>10</Sub>|<Sub>Services startup</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>11</Sub>|<Sub>Services accounts</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>12</Sub>|<Sub>Priority boost</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>13</Sub>|<Sub>Instance Name</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>14</Sub>|<Sub>User databases check Job</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>15</Sub>|<Sub><strong>Unbelegt.</strong></Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>16</Sub>|<Sub>max degree of parallelism</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>17</Sub>|<Sub>SA account</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>18</Sub>|<Sub>Number of Virtual Log Files</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>19</Sub>|<Sub>Housekeeping: orphaned exclusions</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>20</Sub>|<Sub>Housekeeping: unneeded exclusions</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>21</Sub>|<Sub>Fatal Errors</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>22</Sub>|<Sub>Job step log names</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>23</Sub>|<Sub>Job category</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>24</Sub>|<Sub>Job notification</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>25</Sub>|<Sub>Performance issues</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>26</Sub>|<Sub>Arithmetic Abort</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>27</Sub>|<Sub>Mirroring: DB must be mirrored</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>28</Sub>|<Sub>Mirroring: Must be up and running</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|
|<Sub>29</Sub>|<Sub>Mirroring: Configuration</Sub>|<Sub></Sub>|<Sub></Sub>|<Sub></Sub>|