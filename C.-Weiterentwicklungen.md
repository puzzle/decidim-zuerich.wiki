Für den Betrieb der beiden Plattformen in Zürich wurden Weiterentwicklungen an Decidim vorgenommen. Diese Weiterentwicklungen können mit dem Label "[Enhancement](https://github.com/puzzle/decidim-zuerich/issues?q=label%3Aenhancement+)" getracked werden und werden mit einem Eintrag auf dieser Seite begleitet.

***

# C.1 Bilder Upload

Teilweise kann es nötig sein, Bilder hochzuladen und zu verlinken, ohne dass Decidim eine geeignete Bilder-Funktion bietet, wie auf den HTML-Blocks der Startseiten (beispielsweise der Block "Grundlagen der Mitwirkung" auf der «Mitwirken»-Prod-Seite. In diesem Fall muss ein Workaround mit einem Upload-Prozess angewendet werden, um Bilder darzustellen.

1. Gewünschtes Bild in einem unveröffentlichten Prozess hochladen (auf der Mitwirken-Prod ist dieser Prozess als z_admin_dataupload bezeichnet.
2. Detailansicht des Bildes öffnen (wo Ordner und Bezeichnung eingestellt werden können).
3. Auf dieses Bild rechtsklicken und die URL (beginnt mit: {plattform-domain}/rails/active_storage/ ) kopieren.
3. URL im HTML Block 3 beim background-image einfügen.

## MeinQuartier: Anpassen von Banner-Images
Auf MeinQuartier besteht das Banner auf der Startseite aus einem HTML-Block (siehe Bild). Deshalb greift das unter «Hauptbild» geladene Image nicht automatisch.

<img width="1246" alt="Bildschirm­foto 2022-12-19 um 09 16 21" src="https://user-images.githubusercontent.com/60926257/208378906-50b2861c-8c38-4012-90ec-d9849bba2795.png">

Um das Hauptbild anzupassen, müssen folgende Schritte durchgeführt werden:
1. Ein neues Bild unter Startseite > Hauptbild hochladen und speichern
2. Auf dieses Bild rechtsklicken und die URL (beginnt mit: https://meinquartier.zuerich/rails/active_storage/ ) kopieren.
3. URL im HTML Block 3 beim background-image einfügen.

***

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

***

# C.3 Formatieren der Umfragenkomponente

Die Umfragen können mit unterschiedlichen Optionen modifiziert werden um einerseits die "Einzelne Auswahl" als Dropdown zu formatieren, andererseits um die Antworten sortiert darzustellen. Ein Beispielprozess mit allen Optionen kann [hier](https://mitwirken.integ.stadt-zuerich.ch/processes/dropdown-test/f/372/) eingesehen werden.

## Vorgehen

Um diese Funktion zu nutzen muss die **erste** Antwortmöglichkeit einen Befehl ausführen. Der Befehl beginnt und endet mit "!". Das mit dem Befehl ausgefüllte Feld wird anschliessend nicht weiterbetrachtet, erscheint also weder im Frontend noch in den Antworten.

### Dropdown
`!dropdown!`: Formatiert die Liste als Dropdown-Menü

**Einstellungen**
<img width="1320" alt="Bildschirm­foto 2022-12-30 um 18 13 53" src="https://user-images.githubusercontent.com/60926257/210096126-2d3aaa2a-4ae4-45ca-9c75-349455517a46.png">

**Frontend**
<img width="1218" alt="Bildschirm­foto 2022-12-30 um 22 53 34" src="https://user-images.githubusercontent.com/60926257/210114097-3bc5f8ee-867f-4220-9d98-e6d20a6f0580.png">


### Sort
`!sort!`: Sortiert die Liste aller Antwortoptionen alphabetisch.

**Einstellungen**
<img width="1328" alt="Bildschirm­foto 2022-12-30 um 18 14 36" src="https://user-images.githubusercontent.com/60926257/210096188-faf44734-3932-46bc-815a-2d971dde934a.png">

**Frontend**
<img width="441" alt="Bildschirm­foto 2022-12-30 um 22 54 09" src="https://user-images.githubusercontent.com/60926257/210114135-94037737-2c7d-4b3f-8238-8d0617f28b21.png">



Die Befehle können auch kombiniert werden, bspw. mit `!dropdown! !sort!` um ein sortiertes Dropdown zu haben.

**Einstellungen**
<img width="1318" alt="Bildschirm­foto 2022-12-30 um 18 21 55" src="https://user-images.githubusercontent.com/60926257/210096834-59854917-045f-4f4f-9a58-37981013f12e.png">

**Frontend**
<img width="1216" alt="Bildschirm­foto 2022-12-30 um 22 54 37" src="https://user-images.githubusercontent.com/60926257/210114175-4203f445-bda1-4016-b49c-76a2c90d58d9.png">


**Wichtig**: Die Befehle müssen in allen Sprachen einzeln eingegeben werden, können dadurch aber je nach Sprache unterschiedlich formatiert werden, falls dafür ein Bedürfnis besteht.


***
## Tickets
https://github.com/puzzle/decidim-zuerich/issues/351

## Commits
https://github.com/puzzle/decidim-zuerich/commit/7a8414dd53d3c110f0bdd38024cd8d0930e7ca37

***

# C.4 Anmeldungen zu Veranstaltungen ohne Konto ermöglichen
Die Stadt Zürich hat gemeinsam mit der Stadt Toulouse das Module [Guest meeting registrations](https://github.com/alecslupu-pfa/guest-meeting-registration) mitfinanziert. Es ermöglicht, dass zur Anmeldung an einer Veranstaltung kein Konto auf der Plattform notwendig ist.

**Einstellungen**
Diese Einstellungen stehen vorerst nur Plattformadmins zur Verfügung und wirken global.

<img width="834" alt="Bildschirmfoto 2024-09-18 um 10 04 23" src="https://github.com/user-attachments/assets/37ab380d-9748-4d63-bf8c-b928d8aad731">

**Enable guest registration**
Das Modul wird aktiviert und Besuchende können sich zu Veranstaltungen anmelden, ohne ein Konto erstellen zu müssen. Standardmässig wird ihnen bei der Veranstaltungsanmeldung ein Dialog angezeigt, bei dem sie auswählen können, ob sie sich mit einem Konto oder als Gast anmelden möchten.

**Enable registration confirmation**
Wenn man sich ohne Konto anmeldet, muss man bei aktiviertem Häkchen zuerst den per E-Mail versandten Bestätigungslink anklicken, bevor die Anmeldung gültig ist. Damit wird die E-Mail-Adresse validiert (Spamschutz).

**Enable cancellation**
Gastanmeldungen können ihre Anmeldung zurückziehen. Sie können dies einerseits direkt über die Plattform bei der Veranstaltung tun, solange der Session Token noch gültig ist (also auf dem gleichen Gerät). Andererseits erhalten sie nach erfolgter Anmeldung ein Bestätigungsmail, der auch ein Abmeldelink enthält.

**Disable account confirmation**
Mit dieser Einstellung wird das oben erwähnte Pop-Up zur Nachfrage der Kontoart übersprungen. Damit werden uneingeloggte Menschen direkt als Gast angemeldet und eingeloggte Menschen über das normale Anmeldeverfahren.

***
## Tickets
https://github.com/puzzle/decidim-zuerich/issues/459

## Commits
https://github.com/puzzle/decidim-zuerich/commit/c14a039d4b790560729825598d4b4af4157be9fa

***

# C.5 Prozesse, Organisationen & Komponenten halböffentlich teilen

Unter bestimmten Umständen kann es nötig sein, ein Prozess/eine Komponente nur einer spezifischen Zielgruppe zur Verfügung zu stellen. Diese "halböffentlichen" Prozesse werden über einen speziellen Link geteilt (gleich wie z.B. in Google Docs). Das Verfahren läuft über sogenannte Share Tokens, welche wie Passwörter fungieren, und an die URL angehängt werden. Diese Funktion ersetzt die bestehende Share Token-Funktion aufgrund der eingeschränkten Nutzbarkeit und ist ab Decidim V0.29 teil des Cores.

## Prozess/Organisation teilen
Die Einstellungen finden sich im Prozess/Organisationsmenü unter «Zugangslinks» bzw. «Share Tokens». 

<img width="231" alt="Screenshot 2025-01-09 at 11 06 36" src="https://github.com/user-attachments/assets/2a431937-7eec-4c96-8535-90349692678a" />

**Wichtig**: um einen Prozess zu teilen darf er nicht veröffentlicht werden – ansonsten ist er für alle sichtbar. 

## Komponente teilen
Diese Funktion dient dazu, in einem veröffentlichten Prozess eine halböffentliche Komponente zu haben (z.B. für eine Umfrage nur mit gewissen Stakeholdern). Dazu in der Übersicht zu den Komponenten auf der gewünschten Komponente auf den Pfeil drücken.

<img width="1217" alt="Screenshot 2025-01-09 at 11 15 49" src="https://github.com/user-attachments/assets/9e63b29d-53b2-430a-a55f-c200c395d1f6" />

**Wichtig**: Damit Zugangslinks für einzelne Komponenten funktionieren, muss der Prozess / die Organisation veröffentlicht sein und die jeweilige Komponente "unveröffentlicht".

## Share Token/Zugangslink einrichten
Nun kann mittels Klick auf «Neuer Zugangslink»/«New Share Token» mit der Konfiguration begonnen werden. Es stehen folgende Einstellungen zur Verfügung: 
* **Zugangschlüssel**: _Automatisch_ setzt den Token bzw. das Passwort automatisch. _Personalisiert_ ermöglicht es, manuell einen Code zu setzen (falls er z.B. einfach merkbar sein soll). Vorsicht, ein gesetzter Code kann natürlich auch einfacher erraten werden.
* **Läuft ab am**: _Niemals_ heisst der Link ist für immer gültig, unter _personalisiert_ kann ein Enddatum gesetzt werden.
* **Nur registrierte?** Ob eine Teilnehmende angemeldet sein muss (_Ja_) oder nicht (_Nein_)

## Share Token/Zugangslink verwenden
Anschliessend kann der Link verschickt werden. Er kann im Übersichtsmenü direkt kopiert oder angesehen werden, als auch die Einstallungen geändert werden.

<img width="1216" alt="Screenshot 2025-01-09 at 11 22 00" src="https://github.com/user-attachments/assets/ad690712-9580-46a4-8745-9f25102290b9" />

## Share Tokens & Umfragen
Bei Umfragen wird im unveröffentlichten Zustand ein Banner platziert, dass auf die Nicht-Veröffentlichung hinweist. Bei der Verwendung der Share-Tokens erscheint dieses Banner auf unerwünschter Weise. Als Lösung kann mit den Decidim Awesome Custom Styles im Feld d2 ein Scope gesetzt werden, um dieses Banner Umfragespezifisch auszublenden. 

<img width="1474" height="439" alt="Bildschirmfoto 2026-03-16 um 17 11 22" src="https://github.com/user-attachments/assets/07d650e4-533b-486b-9c70-add7d70b7549" />


***

## Tickets
https://github.com/puzzle/decidim-zuerich/issues/450

## Commits
https://github.com/puzzle/decidim-zuerich/commit/0c57733d249e62f164dd9d44de394561d9b82733
Zeigt currently auf PokeCode Repo, bis Upgrade auf 0.29 erfolgt (dann ausbauen).