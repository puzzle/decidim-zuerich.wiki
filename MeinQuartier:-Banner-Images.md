Auf MeinQuartier besteht das Banner auf der Startseite aus einem HTML-Block (siehe Bild). Deshalb greift das unter «Hauptbild» geladene Image nicht automatisch.

<img width="1246" alt="Bildschirm­foto 2022-12-19 um 09 16 21" src="https://user-images.githubusercontent.com/60926257/208378906-50b2861c-8c38-4012-90ec-d9849bba2795.png">

Um das Hauptbild anzupassen, müssen folgende Schritte durchgeführt werden:
1. Ein neues Bild unter Startseite > Hauptbild hochladen und speichern
2. Auf dieses Bild rechtsklicken und die URL (beginnt mit: https://meinquartier.zuerich/rails/active_storage/ ) kopieren.
3. URL im HTML Block 3 beim background-image einfügen.