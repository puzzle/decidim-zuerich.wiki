Der Term Customizer ermöglicht es, beliebige Begriff der Plattform zu überschreiben. Dies kann plattformweit oder auch nur für einzelne Prozesse geschehen. 

# Terminologie
Ein **Set** bezeichnet eine Sammlung von Begriffen, die auf einen zu definierenden Bereich (z.B. Prozess/Organisation) wirken.
Ein **Key** bezeichnet die Variable im Code, die dann gemäss Sprachfile für einen Textblock überschrieben werden.

# Set erstellen

In der Menüleiste kann mittels Klick auf "Neues Übersetzungsset" der Name und die Einschränkung, wo das Set wirken soll, eingestellt werden. 

<img width="1900" alt="Screenshot 2025-02-27 at 10 42 26" src="https://github.com/user-attachments/assets/e7f70eb3-be32-4db2-905e-798e224301db" />

# Keys hinzufügen
Durch das anschliessende öffnen des Sets können nun Begriffe hinzugefügt werden. Es stehen zwei Optionen zur Verfügung:

## Mehrere hinzufügen
<img width="1902" alt="Screenshot 2025-02-27 at 10 43 58" src="https://github.com/user-attachments/assets/60c94c1d-48d6-408e-839c-68a9c39d7390" />

Damit können bestehende Begriffe gesucht und überschrieben werden. Im öffnenden Dialogfenster den zu ersetzenden Begriff eingeben. Es erscheint eine Liste von Begriffe, die dem Suchbegriff entsprechen. In Klammern wird der jeweilige Key angegeben. Am Key kann gut abgelesen werden, wofür der Key gedacht ist (z.B. .admin bezeichnet Begriffe im Admin-Backend, .proposals Begriffe in einer Vorschlagskomponente usw.). Dies ist dann hilfreich, wenn es zum Beispiel mehrere Begriffe gibt, die dem Suchbegriff exakt entsprechen.
<img width="834" alt="Screenshot 2025-02-27 at 10 44 09" src="https://github.com/user-attachments/assets/52729978-8c77-4f08-9334-cc782758c8cb" />

Wähle so viele Begriffe aus, wie gewünscht und füge sie dem Set hinzu.

## Neue Übersetzung

Damit kann ein neuer Key definiert werden. Dies ist dann nützlich, wenn eine Weiterentwicklung einen neuen Key im Code definiert, der aber bislang in keinem Sprachset vorhanden ist.

# Keys bearbeiten
<img width="1883" alt="Screenshot 2025-02-27 at 10 44 19" src="https://github.com/user-attachments/assets/db128c49-df55-4ef6-b74b-f0d0af35416e" />

Anschliessend kannst du mit Klick auf das Stiftsymbol einen Key bearbeiten und deinen gewünschten Text hinzufügen. 
> Achtung: Die Plattform ist zweisprachig (DE/EN). Passe also beide Sprachen an. **Systembegriffe werden nicht durch die automatische Übersetzung übersetzt**

<img width="1890" alt="Screenshot 2025-02-27 at 10 44 33" src="https://github.com/user-attachments/assets/2984fe63-6ef3-4f84-9c76-86417946e7ed" />

# Cache leeren
Damit deine Key-Anpassungen Wirkung entfalten, ist als abschliessender Schritt das leeren des Plattform-Chaches nötig. Gehe dazu auf die Startseite des Term-Customizers und wähle im Menü den Knopf «Cache leeren». Wenn du dies nicht tun, sind die alten Begriffe weiterhin im Cache gespeichert und werden dementsprechend angezeigt.
<img width="1896" alt="Screenshot 2025-02-27 at 10 45 01" src="https://github.com/user-attachments/assets/c9bb2976-78fc-4f03-be0f-591311017843" />

## Versionierung der Sets

Die wichtigsten, plattformweiten Term-Customizer-Sets werden regelmässig als CSV exportiert und im Repository **[Urban-Equipe/decidim-zurich-term-customizer-files](https://github.com/Urban-Equipe/decidim-zurich-term-customizer-files)** versioniert.  
So kann der jeweils auf den Plattformen aktive Stand der Übersetzungen jederzeit nachvollzogen und bei Bedarf wiederhergestellt werden.