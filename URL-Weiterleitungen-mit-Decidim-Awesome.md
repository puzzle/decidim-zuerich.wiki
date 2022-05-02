Mittels Decidim Awesome können URL-Weiterleitungen eingerichtet werden. Das ist hilfreich, wenn z.B. kürzere und einfach merkbare URLs für die Kommunikation verwendet werden müssen. Ein grosser Vorteil ist, dass die generierten Weiterleitungen aktualisiert werden können und so ein Link für die Kommunikation erstellt werden kann (z.B. `mitwirken.stadt-zuerich.ch/umfrage`) und dieser angepasst werden kann sollte sich an der Ziel-URL etwas ändern. Das ist nützlich, wenn im Prozess beispielsweise eine neue Komponenten verwendet wird, welche auch eine neue URL besitzt.

_Hinweis: Dieser Eintrag behandelt die ab Decidim V0.26 neu eingeführte Erweiterung von Decidim Awesome. Das in früheren Versionen verwendete Modul «URL Aliases» funktioniert aber beinahe gleich._

## Rollen
URL Weiterleitungen können nur von Plattformadmins eingerichtet werden.

## Weiterleitung einrichten
1. In Decidim Awesome auf «Benutzerdefinierte Weiterleitungen» klicken.
2. Auf «Neue Umleitung» klicken
3. Unter «Origin» die gewünschte, neu zu erstellende URL eintragen. Einzutragen sind absolute Pfade, d.h. der Teil, der nach der Domain folgt. Wenn als `mitwirken.stadt-zuerich.ch/umfrage` eingerichtet werden soll, muss `/umfrage` eingetragen werden.
4. Unter «Destination» die gewünschte Zielseite eintragen. Diese Seite muss bereits bestehen.
5. Wenn «Active» angekreuzt ist, läuft die Weiterleitung.
6. Weiterleitung sichern. Ein Click auf «Umleitungen prüfen» überprüft, ob die Umleitungen wie gewünscht funktionieren.

## Regeln
* Als Origin darf keine bereits bestehende Seite angegeben werden. Dies deshalb, weil die Seite sonst missbräulich verwendet werden kann.
* Jeder Origin darf nur einmal vorkommen.
* Die Option «Pass Query» kann weiterführende Informationen weiterleiten. Beispiel: Wenn über die Analytics erhoben werden soll, wie viele Besuchende ein Plakat QR-Code generiert, kann eine Query eingerichtet werden. Dies erfordert jedoch weiterführende Konfigurationen.