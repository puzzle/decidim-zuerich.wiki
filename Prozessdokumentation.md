Wir arbeiten Ticket-basiert unter Projects - «Umsetzung 2022» (für «Mitwirken an Zürichs Zukunft») und «Quartierplattform». Der Workflow eines Tickets (auch Issue genannt) verläuft durch die folgenden Spalten von links nach rechts.

> Hinweis: Vielen Dank an die [Stadt Luzern](https://github.com/stadtluzern/decidim-ocl/wiki), von denen wir diese Prozessdokumentation übernehmen und anpassen durften.

# Allgemeine Regeln

* Bei priorisierten Spalten haben die Issues zuoberst immer die höchste Priorität
* Wenn Antwort erwartet wird, ist das Issue der entsprechenden Person zuzuweisen
* Wer zuletzt an einem Issue arbeitet, stellt sicher, dass das Issue in der richtigen Spalte ist

# Spalten

## Backlog

In dieser Spalte werden Ideen als Issue festgehalten, welche noch nicht für die Umsetzung im Rahmen des Budgets 2022 entschieden sind oder deren Ausführungsgrad noch nicht soweit ist, dass am Ticket gearbeitet werden könnte. Der Backlog ist nicht priorisiert.


## Ready

Ein Issue in dieser Spalte soll umgesetzt werden. Die Spalte ist priorisiert.

> Developer Workflow: Wir nehmen uns nach Rücksprache am wöchentlichen Standup die obersten Issues vor. Wir bewegen das Ticket woran wir momentan Arbeiten nach In Progress.

## In progress

Wird ein Issue durch einen Entwickler umgesetzt, wird es in diese Spalte verschoben. Zudem wird die Person, die daran arbeitet, als Assignees zugewiesen (damit auf einen Blick ersichtlich ist, wer an was arbeitet). Die Zuweisung erfolgt in der Regel am Weekly Standup Meeting.

> Developer Workflow: Wenn man fertig ist mit der Arbeit an einem Ticket, schliesst man es und verschiebt es nach Review. Dies ist automatisiert möglich, per commit oder PR.

## Review

Jedes Ticket wird nach der Umsetzung durch eine zweite Person geprüft, getestet und Feedback gegeben. Zudem können in dieser Spalte auch Tickets abgelegt werden, bei denen eine Antwort ausstehend ist.

> Developer Workflow: Das Ticket wird der/den gewünschten Person/en zugewiesen, die das Ticket reviewen soll/en. Nach einem Deployment auf der Integration wird ein Ticket nach Testable on Integration verschoben.

## Testable on Integration

Hier befinden sich Tickets, die umgesetzt wurden und auf der Integrationsumgebung getestet werden können. Sobald die Auftraggeberin das OK gibt, wird das Ticket auf die Produktionsumgebung deployed. Das OK erfolgt in Form eines kurzen Textes. Beim Deployment auf die Produktion prüft die Auftragnehmerin, dass die Issues OK sind und fragt gegebenenfalls nach, falls noch kein Feedback vorliegt.

> Developer Workflow: Nach einem Deployment auf der Produktion wird ein Ticket nach Deployed on Production verschoben.
> Notiz: Ein Ticket wird per Text als ok dokumentiert und mit dem Tag "ready for production" markiert und somit gut sichtbar.

Vorschlag: Ein Label namens ready for production

## Deployment on Production

Deployments finden Mo-Fr statt. Auf Empfehlung von Puzzle nutzen wir hierfür die Mittagszeit, 12:00 bis 13:00 Uhr. Wenn etwas geplant auf die Produktion deployed werden soll, wird dies spätestens am Vortag gemeinsam zwischen der Stadt Zürich (Co-Projektleitung) und Puzzle (help@puzzle.ch, oder mit ScrumMaster oder mit demjenigen Dev, der für den Release arbeitet) festgelegt. Um die Anwender*innen zu informieren, wird zusätzlich im Header gut sichtbar von «Mitwirken an Zürichs Zukunft» **UND** «MeinQuartier.zuerich» eine Ankündigung in den 24h davor gemacht inkl. den wichtigsten Infos zum Update (einfache Release Notes mit allenfalls weitergehenden Infos z.B. im Falle eines Decidim-Updates, geführt als neue Page im Partizipationsprozess "Mitwirken an «Mitwirken an Zürichs Zukunft»"). 

Im Falle von dringenden Updates ebenfalls in gegenseitiger Abstimmung, jedoch ohne Vorankündigung und ohne einem Tag Vorlaufzeit.

Anschliessend werden die Tickets in die Spalte "Done" verschoben.

## Done

Hier befinden sich alle erledigten Tickets. Issues initiiert durch die Auftraggeberin werden von ihr in diese Spalte geschoben. Analog werden Issues von der Auftragnehmerin nach Done verschoben, wenn erledigt.

# Labels

Labels werden verwendet, um gewisse Zustände oder Bedürfnisse eines Tickets zu signalisieren. Folgende Labels werden verwendet:

`bug`
Etwas läuft nicht wie gewünscht. Bugs treten meistens im produktiven Betrieb auf und sollten schnell geflickt werden.

`discussion`
Themen, meistens in der Backlog-Spalte, zu denen das Vorgehen noch nicht ganz klar ist. Inputs von allen Lesenden erwünscht.

`CI/CD`
Grafische Anpassung, meistens CSS.

`update`
Tickets mit Bezug zu grossen Versionsupdates