Sprachfiles werden von Decidim direkt in den Code eingebaut. Je nach Tenant/Prozess müssen einzelne Begriffe spezifisch angepasst werden. Hier kommt der Term-Customizer ins Spiel. Um über alle Tenants einen möglichst gleichmässigen Übersetzungsstand und Übersichtlichkeit zu garantieren, wird hier eine Konvention definiert. Sie erstreckt sich von System- bis hinunter zur Prozessebene.

# Top-Level: Sprachfile
Das Sprachfile umfasst die Grundbegriffe Decidims und wird direkt im File, d.h. im Code und nicht über Decidim, angepasst. Das wird automatisch für alle Tenants übernommen. Deshalb sollte das Sprachfile die absolut essenziellen Begriffe, welche für alle Plattformen gleich benutzt werden, aufführen. Es sollte, auch aufgrund möglicher schwerwiegender Auswirkungen auf die Plattform, so selten wie möglich angepasst werden (z.B. wenn nach einem neuen Decidim Update Übersetzungen fehlen bzw. aktualisiert werden müssen). Das Sprachfile bildet die Grundlage der Überschreibungen durch den Term-Customizer.

## Sprachfile bearbeiten
Das Sprachfile kann direkt über Github angepasst werden. Es befindet sich im Ordner [config>locales>de.yml](https://github.com/puzzle/decidim-zuerich/blob/master/config/locales/de.yml) (Deutsch)
**Vorsicht:** Eine fehlerhafte Bearbeitung des Sprachfiles (z.B. Auslassen eines Anführungszeichens) kann folgenschwere Konsequenzen für die Plattform haben, beispielsweise dass die betroffenen Seiten nicht mehr geladen werden können. Deshalb sollten die Änderung vor einem Merge jeweils überprüft werden.

# Second-Level: Term-Customizer
Alle weiteren Übersetzungen (Grundübersetzungen, Tenant- und Prozessanpassungen) können mit dem Plugin Term-Customizer im Decidim-Backend bearbeitet werden. Der Term-Customizer funktioniert so, dass Sammlungen von übersetzten Begriffen (_Translation Sets_) erstellt werden, welche dann entweder auf die ganze Plattform oder nur für einzelne Prozesse/Organisationen/Komponenten usw. Anwendung finden (_Scoping_). Somit entstehen zahlreiche Sets, die sich teilweise gegenseitig überschreiben (z.B. wenn ein Set für die ganze Plattform und eines nur für einen Prozess denselben Begriff übersetzen), und es ist wichtig, hier eine Übersicht zu behalten. Nachfolgend wird eine Konvention definiert, die dem Term-Customizer eine bedienungsfreundliche Struktur verschaffen soll. Die Idee ist, dass die Set-Titel jeweils die Anwendungsstufe beinhalten und somit die Sets nach Anwendungsebene gruppieren. Zuoberst sollen die Grundübersetzungssets und zuunterst die Prozess/Komponentenabhängige Sets erscheinen.
## Tenantübergreifende Übersetzungen
Decidim listet nicht alle Grundübersetzungen im Sprachfile auf und verwendet teilweise fehlerhafte übersetzte Begriffe. Deshalb sind auch hier Anpassungen notwendig. Diese Übersetzungen sollen auf allen Plattformen den gleichen Stand aufweisen. Aus diesem Grund werden die jeweils aktuellen Grundübersetzungen als .Zip hier hochgeladen und können so auf Quartier- und Mitwirken-Plattform in der Int- und Prod-Umgebungen importiert werden.
### Konvention
Bezeichnung als `admin_Setname`. 
Beispiel: `admin_Veranstaltungen` -> Bezeichnet das Set der angepassten Begriffe in der Vorschlagskomponente.
### Download
Hier können die aktuellen Sets heruntergeladen werden: Download
**Falls Anpassungen an diesen Sets für alle Plattformen vorgenommen werden, bitte erneut hochladen. Ansonsten Begriffe mit eigenen Sets überschreiben.**
## Tenantspezifische Übersetzungen
-> Bezeichnung mit Name des Tenants
## Integrations- und produktionsabhängige Übersetzungen
-> Bezeichnung mit Names des Tenants und _int oder _prod
## Prozess- bzw. organisationsabhängige Übersetzungen
-> Bezeichnung mit Beschreibung und Name, z.B. `Prozess_Stadtidee`