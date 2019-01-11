# UI Planung

------

Aufgabe:

Erarbeiten Sie auf dieser Basis einen groben Entwurf des UIs (oder der UI-Bestandteile) für Ihre Sub domäne. 

Allgemein sind alle UIs Teil eines Frontends, eines großen Frontend Programms, bezogen auf das ganze Projekt.
Es gibt Verlinkungen zum Hauptmenü von jeder UI Komponente. 
Die UI Komponenten sind Komplette Webseiten, auf die Verlinkt werden kann vom hauptmenü.

Es gibt 4 Komponenten
1: Notlage:
Diese Seite informiert über die Vorliegende Notlage. Die Seite kann nur über einen speziellen Link erreihct wernde, der den Bps zugesendet wird.
Es werden Funtkionalitäten der MSs Notlage und BP benötigt. Diese werden über Rest-Aufrufe verwendet.
Zusätzlich zum Inhalt des Bildes soll auhc eine Karte angezeigt werden, wlehce die Position der DVP anzeigt und, wenn angebracht, die zurückgelegte Route. Dazu muss auf Inhalte der Domain Teams "Ungewöhnlihce Route" und "Ungewöhnliches Verhalten" zugegriffen werden.
Weiterhin gibt es eine Chatfunktion. Der Verlauf wird nicht gespeichert.

2: BP Kalender

3: BP Kommunikationskanäle

4: Fachliche Administration

Es gibt ein Frontend für Informaitonen über Notlagen.


BP auhc kommunikationskanäle einstellen.
dann Notlage  Map mit Rotue und Position soweit möglich.
Vlt. alles als pages in einer großen Frotned App als bereitgestellte unterteile. Sub Webseiten.



Es werden Nachrichten an die Bps gesendet. Diese informieren darüber, dass eine Notlage vorliegt.

Diese Benachrichtigung beinhaltet den Namen der betroffenen DVP, sowie einen Link zu der Web-Oberfläche.

Diese Web-Oberfläche stellt das UI dar.

Funktional sollen Status Informationen abrufbar sein, welche über den Zustand der DVP und der Notlage informieren. Weihterhin soll es möglich sein, dass sich eine BP als "Zuständig" einträgt, und meldet, wenn die Notlage behoben ist.

Zusätzlich soll eine Chatfunktion nutzbar sein, mit der sich alle BPs austauschen können in Bezug zu der DVP.

Das UI benötigt somit Funktionen von den MSs Notlage und BP. 

Die Backends stellen nur Funktionen bereit und keine eigenen Ui Komponenten.


Der fachliche Administrator erhält ein eigenes Ui. Hier wird die gesamte Oberfläche vom FA-MS bereit gestellt. Der FA kann bezogen auf eine Bp dessen Zuverlässigkeit abfragen. Die Ausgabe erfolgt in Form einer Liste.


Der MS BP stellt ein eigenes UI bereit für BPs. Hier können die BPs ihre Verfügbarkeiten eintragen und abändern. Dies erfolgt in Form eines Kalenders.


### Notlage UI:

![](notlage-ui.png)

### BP UI 1:

![](bp-ui.png)

### BP UI 2:

![](bp-komm-ui.png)


### FA UI:

![](fa-ui.png)