# UI Planung

------

## Version mit Fragmenten  
### FA:   
Liste aller BPs. (Suchfragment)  
Informaitonen zu einer spezifischen BP  
Wert der Zuverlässigkeit  
  
### BP:  
Liste aller Kommunikationskanäle  
Formular zum bearbeiten von Kommunikationskanälen  
Verfügbarkeit Kalender Blacklist  
Verfügbarkeit Kalender Whitelist  
Verfügbarkeit Kalender Blacklist und Whitelist bearbeitbares Formular  
  
### Notlage:  
Liste aller aktiven Notlagen in bezug zu einer BP  (Vermerk: Link zu der UI  Diskussion)  
Informationen zu einer spezifischen Notlage  
Aktionsmöglichkeiten zu einer Notlage  
Chatfunktion zu einer speziellen Notlage (Vermerk: Wie umsetzen)  
  
  
  
## Version mit getrennten Seiten
Allgemein sind alle UIs Teil eines Frontends, eines großen Frontend Programms, bezogen auf das ganze Projekt.
Es gibt Verlinkungen zum Hauptmenü von jeder UI Komponente. 
Die UI Komponenten sind Komplette Webseiten, auf die Verlinkt werden kann vom Hauptmenü.
Übergeordnet muss eine andere Domaine für die Verwaltung der Berechtigungnen und Login Daten zuständig sein.
Die Backends stellen nur Funktionen bereit und keine eigenen Ui Komponenten.

  
Es gibt 4 Komponenten  
1: Notlage  
Diese Seite informiert über die Vorliegende Notlage. Die Seite kann nur über einen speziellen Link erreicht werdeb, der den Bps zugesendet wird.
Es werden Funtkionalitäten der MSs Notlage und BP benötigt. Diese werden über Rest-Aufrufe verwendet.
Es werden Nachrichten an die Bps gesendet. Diese informieren darüber, dass eine Notlage vorliegt.
Diese Benachrichtigung beinhaltet den Namen der betroffenen DVP, sowie einen Link zu der Web-Oberfläche.
Funktional sollen Status Informationen abrufbar sein, welche über den Zustand der DVP und der Notlage informieren. Weihterhin soll es möglich sein, dass sich eine BP als "Zuständig" einträgt, und meldet, wenn die Notlage behoben ist.

Zusätzlich zum Inhalt des Bildes soll auhc eine Karte angezeigt werden, wlehce die Position der DVP anzeigt und, wenn angebracht, die zurückgelegte Route. Dazu muss auf Inhalte der Domain Teams "Ungewöhnliche Route" und "Ungewöhnliches Verhalten" zugegriffen werden.
Weiterhin gibt es eine Chatfunktion. Der Verlauf wird nicht gespeichert.
  
2: BP Kalender  
Hier wird nur der Ms BP benötigt. Es gibt keine weiteren Abhängigkeiten. Andere MSs können über Rest Aufrufe oder die published Events alle Informationen über die verfpgbarkeit der BP erlangen.  Es werden keine fertigen Komponenten bereitgestellt. Es werden keine weiteren Aspekte von anderen MSs verwendet.
Es kann zum Hauptmenü zurück navigiert werden.
  
3: BP Kommunikationskanäle  
Hier wird nur der Ms BP benötigt. Es gibt keine weiteren Abhängigkeiten. Hier können die BPs ihre Kommunikationskanäle mit Kontaktdaten konfigurieren.
Es kann zum Hauptmenü zurück navigiert werden.
  
4: Fachliche Administration  
Hier wird nur der MS Fachlicher Administrator benötigt. Es werden keine weiteren MSs benötigt.
Der FA kann die Zuverlässigketien der BPs abrufen.



### Notlage UI:

![](notlage-ui.png)

### BP UI 1:

![](bp-ui.png)

### BP UI 2:

![](bp-komm-ui.png)


### FA UI:

![](fa-ui.png)