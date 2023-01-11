Für den Betrieb der beiden Plattformen in Zürich wurden Weiterentwicklungen an Decidim vorgenommen. Diese Weiterentwicklungen können mit dem Label "[Enhancement](https://github.com/puzzle/decidim-zuerich/issues?q=label%3Aenhancement+)" getracked werden und werden mit einem Eintrag auf dieser Seite begleitet.

# C.1 MeinQuartier: Anpassen von Banner-Images
Auf MeinQuartier besteht das Banner auf der Startseite aus einem HTML-Block (siehe Bild). Deshalb greift das unter «Hauptbild» geladene Image nicht automatisch.

<img width="1246" alt="Bildschirm­foto 2022-12-19 um 09 16 21" src="https://user-images.githubusercontent.com/60926257/208378906-50b2861c-8c38-4012-90ec-d9849bba2795.png">

Um das Hauptbild anzupassen, müssen folgende Schritte durchgeführt werden:
1. Ein neues Bild unter Startseite > Hauptbild hochladen und speichern
2. Auf dieses Bild rechtsklicken und die URL (beginnt mit: https://meinquartier.zuerich/rails/active_storage/ ) kopieren.
3. URL im HTML Block 3 beim background-image einfügen.

# C.2 Prozesskacheln auf externe Websites weiterleiten

Noch nicht alle städtischen Mitwirkungsprozesse werden über Decidim durchgeführt. Dennoch stellt die Decidim-Plattform nun das zentrale Mitwirkungsportal der Stadt Zürich dar und soll Auskunft über alle laufenden Prozesse geben. Aus diesem Grund wurde eine Möglichkeit eingeführt, dass Prozesse automatisch auf externe Seiten weiterleiten.

## Weiterleitung einrichten
Eine Weiterleitung einzurichten ist relativ einfach. Zunächst muss ein neuer Mitwirkungsprozess geschaffen werden. Dies stellt sicher, dass der Prozess auch richtig von Decidim verarbeitet wird (z.B. in der Datumsverarbeitung). Folgende Inhalte müssen eingefügt werden:
* **Titel**: der Titel des Prozesses, dieser wird in der Prozessübersicht dargestellt.
* **Hauptbild**: wird ebenfalls in der Prozessübersicht dargestellt.
* **Kurzbeschreibung**: Die ersten Zeilen davon können auf der Prozessübersichtsseite erscheinen. Am besten hier den Claim des Prozesses oder einen sehr kurzen Beschreibungstext einfügen.
* **Datum**: Diese Einstellung wird für die Sortierung des Prozesses benötigt.
* **Ankündigung**: Hier wird die Weiterleitung einrichtet. Die Weiterleitung wird aktiviert, sofern die Weiterleitung mit drei Bindestrichen beginnt und endet. Sie leitet auf einen in der Ankündigung platzierten Link weiter. Es wird empfohlen, folgenden Text zu übernehmen: 

DE: 
> --- Dieser Mitwirkungsprozess fand nicht auf “Mitwirken an Zürichs Zukunft» statt. Sie werden automatisch zur Website der zuständigen Dienststelle weitergeleitet. `Den folgenden Satz als Link zur gewünschten Seite einrichten:` Falls die Weiterleitung nicht funktioniert, klicken Sie hier. ---

EN:
> ---This participation process did not take place on "Mitwirken an Zürichs Zukunft". You will be automatically redirected to the website of the responsible authority. `Set up the following sentence as a link to the desired page:` If the redirect does not work, click here.---

Alle weiteren Felder werden anschliessend verborgen. Zwingend notwendige Felder können mit irgendeinem Text gefüllt werden.

Nun kann der Prozess gespeichert (aber noch nicht veröffentlicht) werden.

Damit nun der Decidim-Weiterleitung die Prozessseite nicht erscheint, werden die Inhalte des Prozesses mittels CSS verborgen. Hierzu im Backend Decidim Awesome aufrufen, zu "Eigene Styles" wechseln und das Eingabefeld `miwi_processes_redirects` suchen. Der Prozess kann nun als Einschränkung hinzugefügt werden. Nun erscheint auf der Weiterleitungsseite lediglich die oben gesetzte Ankündigung. Je nach Internetgeschwindigkeit wird die Weiterleitung für wenige Millisekunden bis 1-2 Sekunden angezeigt.

Der Prozess kann nun veröffentlicht werden und die Weiterleitung ist aktiv.


***

## Tickets
https://github.com/puzzle/decidim-zuerich/issues/152

## Commits
https://github.com/puzzle/decidim-zuerich/commit/1f52700a6f4ffc2e7c4c02dd54dd08fcf3c8a47a

