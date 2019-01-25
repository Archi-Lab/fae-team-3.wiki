# UI Planung

------

## Version mit Fragmenten  
### FA:   
Liste aller BPs. (Suchfragment)  
Informationen zu einer spezifischen BP  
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

# UI Planung (Update)
##################UI###########################

FA:
Liste aller BPs. (Suchfragment)
Informationen zu einer spezifischen BP
Wert der Zuverlässigkeit

BP:
Liste aller Kommunikationskanäle
Formular zum bearbeiten von Kommunikationskanälen
Verfügbarkeit Kalender Blacklist
Verfügbarkeit Kalender Whitelist
Verfügbarkeit Kalender Blacklist und Whitelist bearbeitbares Formular

Notlage:
Liste aller aktiven Notlagen in bezug zu einer BP (Vermerk: Link zu der UI Diskussion)
Informationen zu einer spezifischen Notlage
Aktionsmöglichkeiten zu einer Notlage
Chatfunktion zu einer speziellen Notlage (Vermerk: Wie umsetzen)


#####################Fragen#######################

Wäre unsere ideale Vision das „Self-Contained System (SCS)“ für jede Subdomäne, also
ein (etwas größerer) Service mit dazugehörigem UI? 
-> Aus unserer Ansicht macht das weniger Sinn, da wir Überschneidungen mit anderen Systemen haben
	->Eingeben und Verwalten von Daten einer Bezugsperson
		->Benutzer möchte nicht an 5 Stellen seine Daten anpassen müssen.
	->Darstellen einer Position einer DVP


Oder setzt sich die Nutzerschnittstelle aus lauter UI-Fragmenten zusammen, die aus den
Subdomänen kommen, aber dann Subdomänen-übergreifend zusammengesetzt werden
(der Microfrontend-Ansatz)?
Würde aus unserer Sicht sinn machen
	Bp-DVP-Domäne führend wenn es um persönlichen Daten von Bezugsperosnen geht
	->Bereitstellen eines UI-Fragments um Kontaktdaten einer Bezugsperson zu erfassen
	->Bereitstellen eines UI-Fragments um Verfügbarkeiten in einen Kalender einzutragen
		->Kein Unabhängiges UI da die Daten fachlich stark an unsere Domäne gebunden sind.
			keine allgemeinen Termine in dem Kalender sondern nur auf Verfügbarkeit(Blacklist, Whitelist) ausgerichtet
	->„Ungewöhnliche Route draußen" ist führend
	->Nutzen einer UI-Fragements zum darstellen einer Karte
		->Allgemeines Problem in mehreren BoundedContexts




Oder haben wir ein großes monolithisches UI, das gemeinsam entwickelt wird?
->Nein da wir sonst die Unabhängigkeit verlieren.
->Wir möchten entscheiden wann unsere fachlich stark gebunden UIs deployed und ausgeliefert werden

####################Idee einer UI orientiert am MS####################

BP
-> Erstellen von UI-Fragmenten, die in das UI eingebunden wird in dem Nutzerdaten angepasst werden(vermutlich Projektteam "Dementiell Veränderte Personen")


Notlage
-> Fachlich alleine in unserem Kontext relevant
-> Dementsprechend ist die UI in unserer Hand und muss auch nicht anderen bereitgestellt werden.
	->->Nutzen einer Karten-UI-Fragements, wenn in einer Notlage ein ungewöhnlicher Ort/Route enthalten ist(vermutlich Projektteam "Ungewöhnliche Route draußen").

Fachliche Administrator
-> UI komplett losgelöst von anderen Services
-> Bewertung der Zuverlässigkeit von BPs steht fachlich nur mit unserer Domäne in Verbindung.


	





