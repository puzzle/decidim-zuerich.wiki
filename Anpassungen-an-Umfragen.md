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