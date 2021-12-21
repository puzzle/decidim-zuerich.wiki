Sprachfiles werden von Decidim direkt in den Code eingebaut. Je nach Tenant/Prozess müssen einzelne Begriffe spezifisch angepasst werden. Hier kommt der Term-Customizer ins Spiel. Um über alle Tenants einen möglichst gleichmässigen Übersetzungsstand und Übersichtlichkeit zu garantieren, wird hier eine Konvention definiert. Sie erstreckt sich von System- bis hinunter zur Prozessebene.

# Top-Level: Sprachfile


## Sprachfile bearbeiten
Das Sprachfile kann direkt über Github angepasst werden. Es befindet sich im Ordner `Config>Locales>de.yml` (Deutsch)
**Vorsicht:** Eine fehlerhafte Bearbeitung des Sprachfiles (z.B. Auslassen eines Anführungszeichens) kann folgenschwere Konsequenzen für die Plattform haben, beispielsweise dass die betroffenen Seiten nicht mehr geladen werden können. Deshalb sollten die Änderung vor einem Merge jeweils überprüft werden.