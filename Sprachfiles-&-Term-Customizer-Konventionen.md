Sprachfiles werden von Decidim direkt in den Code eingebaut. Je nach Tenant/Prozess müssen einzelne Begriffe spezifisch angepasst werden. Hier kommt der Term-Customizer ins Spiel. Um über alle Tenants einen möglichst gleichmässigen Übersetzungsstand und Übersichtlichkeit zu garantieren, wird hier eine Konvention definiert. Sie erstreckt sich von System- bis hinunter zur Prozessebene.

# Top-Level: Crowdin-Sprachfile
Das Grundsprachfile ist das [Crowdin](https://crowdin.com/project/decidim)-Sprachfile, welches standardmässig mit Decidim kommt und von der Meta Decidim Community verwaltet wird. Es kann (und sollte nicht) über dieses Projekt verändert werden, sondern entweder durch:
1) einer Eingabe direkt auf Crowdin (kommt allen Decidim Usern zu Gute)
2) durch eine der nachfolgenden Ebenen (prioritär bei diesem Projekt).

# Second-Level: Decidim Sprachfile
Das Sprachfile umfasst die Grundbegriffe Decidims und wird direkt im File, d.h. im Code und nicht über Decidim, angepasst. Das wird automatisch für alle Tenants übernommen. Deshalb sollte das Sprachfile die absolut essenziellen Begriffe, welche für alle Plattformen gleich benutzt werden, aufführen. Es sollte, auch aufgrund möglicher schwerwiegender Auswirkungen auf die Plattform, so selten wie möglich angepasst werden (z.B. wenn nach einem neuen Decidim Update Übersetzungen fehlen bzw. aktualisiert werden müssen). Das Sprachfile bildet die Grundlage der Überschreibungen durch den Term-Customizer.

## Sprachfile bearbeiten
Das Sprachfile kann direkt über Github angepasst werden. Es befindet sich im Ordner [config>locales>de.yml](https://github.com/puzzle/decidim-zuerich/blob/master/config/locales/de.yml) (Deutsch)
**Vorsicht:** Eine fehlerhafte Bearbeitung des Sprachfiles (z.B. Auslassen eines Anführungszeichens) kann folgenschwere Konsequenzen für die Plattform haben, beispielsweise dass die betroffenen Seiten nicht mehr geladen werden können. Deshalb sollten die Änderung vor einem Merge jeweils überprüft werden.

# Third-Level: Term-Customizer
Alle weiteren Übersetzungen (Grundübersetzungen, Tenant- und Prozessanpassungen) können mit dem Plugin Term-Customizer im Decidim-Backend bearbeitet werden. Der Term-Customizer funktioniert so, dass Sammlungen von übersetzten Begriffen (_Translation Sets_) erstellt werden, welche dann entweder auf die ganze Plattform oder nur für einzelne Prozesse/Organisationen/Komponenten usw. Anwendung finden (_Scoping_). Somit entstehen zahlreiche Sets, die sich teilweise gegenseitig überschreiben (z.B. wenn ein Set für die ganze Plattform und eines nur für einen Prozess denselben Begriff übersetzen), und es ist wichtig, hier eine Übersicht zu behalten. Nachfolgend wird eine Konvention definiert, die dem Term-Customizer eine bedienungsfreundliche Struktur verschaffen soll. Die Idee ist, dass die Set-Titel jeweils die Anwendungsstufe beinhalten und somit die Sets nach Anwendungsebene gruppieren. Zuoberst sollen die Grundübersetzungssets und zuunterst die Prozess/Komponentenabhängige Sets erscheinen.
## Tenantübergreifende Übersetzungen
Decidim listet nicht alle Grundübersetzungen im Sprachfile auf und verwendet teilweise fehlerhafte übersetzte Begriffe. Deshalb sind auch hier Anpassungen notwendig. Diese Übersetzungen sollen auf allen Plattformen den gleichen Stand aufweisen. Aus diesem Grund werden die jeweils aktuellen Grundübersetzungen als .Zip hier hochgeladen und können so auf Quartier- und Mitwirken-Plattform in der Int- und Prod-Umgebungen importiert werden.
### Konvention
Bezeichnung als `admin_Setname`. <br>
Beispiel: `admin_Veranstaltungen` -> Bezeichnet das Set der angepassten Begriffe in der Vorschlagskomponente.
### Download
Hier können die aktuellen Sets heruntergeladen werden: [Download (Stand 7.01.22)](https://drive.google.com/file/d/1cExEeC8c20F5RycbNinHo1fSPYoROzzo/view?usp=sharing)
<br>
**Falls Anpassungen an diesen Sets für alle Plattformen vorgenommen werden, bitte erneut hochladen. Ansonsten Begriffe mit eigenen Sets überschreiben.**
## Tenantspezifische Übersetzungen
Gewisse Sets gelten für die ganze Plattform (Mitwirken- oder Quartierplattform), sowohl für die Integrations- als auch für die Produktionsumgebung
### Konvention
Bezeichnung mit Plattformnamen.<br>
Beispiel: `mitwirken_mailer` -> Bezeichnet Anpassungen an den versendeten Mail-Benachrichtigungen auf der «Mitwirken an Zürichs Zukunft» Plattform.
## Integrations- und produktionsabhängige Übersetzungen
Gewisse Sets gelten ausschliesslich für die Integrations oder Produktionsumgebung eines Tenants.
### Konvention
Bezeichnung mit Names des Tenants und _int oder _prod.<br>
Beispiel: `mitwirken_int_hilfeseite` -> Bezeichnet Anpassungen an der Hilfeseite der Integrationsumgebung uf der «Mitwirken an Zürichs Zukunft» Plattform.
## Prozess- bzw. organisationsabhängige Übersetzungen
Bezeichnet Anpassungen die nur auf dieser Plattform gemacht werden.
### Konvention
Bezeichnung mit `x_type_name`. Falls innerhalb eines Prozesses/einer Organisation noch gescoped wird, wird die Komponente dem Prozess/der Organisation angehängt.<br>
Beispiele:
* `x_prozess_Stadtidee`: Anpassungen am Prozess "Stadtidee"
* `x_prozess_Stadtidee_Budget`: Anpassungen am Budgetmodul im Prozess "Stadtidee"
* `x_organisation_QVwiedikon`: Anpassungen an der Organisation "QV Wiedikon"
## Nicht (mehr) verwendete Translation Sets
Nach abgeschlossenen Prozessen bzw. bei nicht mehr verwendeten Organisationen können die Term-Customizer Sets entweder gelöscht werden, oder archiviert werden, etwa wenn der Prozess noch im Backend ersichtlich bleibt. Es kann auch sein, dass ein Set vorübergehend nicht verwendet wird und "auf die Seite geschoben" werden muss. In diesem Fall ist es wichtig, dass der Scope auf eine unveröffentlichte Komponente zeigt.
### Konvention
* Nicht mehr verwendet: `z_ARCHIVIERT_Prozessname`
* Vorübergehend nicht verwendet: `z_NICHTVERWENDET_Prozessname`

#Hierarchien
Standardmässig wird das Crowdin-Sprachfile als Basis genommen und regelmässig bei Updates gepflegt. Dieses wird dann in erster Folge vom Sprachfile überschrieben, dort wo zu überschreibende Keys vorhanden sind. Als letztes folgt dann der Term-Customizer, welcher wiederum alle Begriffe überschreiben kann.