# Domain Model
## Vorschlag 1

### Notlage - Aggregate
***Daten:***  
Notlage (e)  
* DVP-ID (v)  
* Nachricht (v)

***Zustände:***  
offen  
suche BP  
kontaktiere BP  
BP wurde informiert

***API:***  
lege neue Notlage an  
Get Notlage  

***Ablauf:***  
Notlage wird von außen neu angelegt / bzw. es existiert bereits ein Notlage Objekt für jede DVP / bzw. das Aggregate ist DVP und dieser hat einen Zustand Notlage.
Notlage meldet neue Notlage an DVP und bekommt Liste mit BP. Dann wird deise Liste iteriert und an das Aggregate Benachrichtigung wird jeweils die Kontaktdaten einer BP gesendet.
Notlage kann jetzt Benachrichtigung über Zustand abfragen, ob es eine Anwort gab, oder absage oder sie noch offen ist.
Notlage entscheidet über den Timeout und kann Benachrichtigung informieren die aktuelle Benachrichtigung zu beenden.

### DVP
***Daten:***  
DVP(e)  
* DVP-ID (v)  
* BP(e)  
  - Priorität (v)  
  - Verfügbarkeit (v)  
  - Kontaktdaten (v)

***Zustände:***  
gut  
befindet sich in Notlage  

***API:***  
lege neue DVP an  
update DVP  
Get DVP  
melde Notlage

***Ablauf:***  
DVP wird informiert über eine neue Notlage und ermittelt alle zugehörigen BP und sendet diese zurück als return Wert.
Später wird DVP informiert , dass eine BP informiert wurde.
Fachlicher Administrator kann Daten abfragen und ändern.


### Benachrichtigung
***Daten:***  
Benachrichtigung(e)  
* DVP-ID (v)  
* BP-ID(v)  
* Kontaktdaten (v)  
* Zustand (v)

***Zustände:***  
kontakt wird aufgenommen  
bestätigung  
absage  

***API:***  
lege neue Benachrichtigung an    
get Zustand 
schließe  
offene Benachrichtigung 

***Ablauf:***  
Notlage legt Benachrichtigung an. Diese versucht auf allen Kanälen Kontakt aufzunehmen.
Wenn Bestätigt oder Abgelejhnt wird, ändert sich der Zustand.
Notlage kann Benachrichtigung  von außen schließen und abfragen.


### Fachlicher Administrator
***Daten:***  
* Fachlicher Administrator (e)

***Zustände:***  

***API:***  

***Ablauf:***  
Fachlicher Administrator prüft die BP in DVP und ändert Zuverlässigkeit.

***Allgemeiner Ablauf in der Domaine:***  
Notlage nutzt primär die anderen Mikroservices zur Arbeit.

## Dateien
(Rechtsklick -> Ziel speichern unter)  
[Domain Model (PDF)](https://github.com/Archi-Lab/fae-team-3/blob/master/Notlage/temp-daten/Modell%20graphisch%20v1.pdf)  
[Domain Model (xml)](https://github.com/Archi-Lab/fae-team-3/blob/master/Notlage/temp-daten/Modell%20graphisch%20v1.xml)  

![](https://github.com/Archi-Lab/fae-team-3/blob/master/Notlage/temp-daten/Modell%20graphisch%20v1.png)



## Vorschlag 2
Aggregate  
DVP  
BP 
Benachrichtigung  
Fachlicher Administrator  

***Ablauf:***  
Notlage wird in DVP eingetragen, dann wird BP ermittelt, dann wird Benachrichtigung versendet,dann sit Notlage behoben.

## Vorschlag 3
Aggregate  
Notlage  
BP 
Benachrichtigung  
Fachlicher Administrator  

***Ablauf:***  
Notlage wird erzeugt. Dann Sendet Notlage an Benachrichtigung die Aufforderung, die BP von DVP zu informieren.
Benachrichtigung holt sich die benötigten Informationen von BP.
Benachrichtigung versucht zu benachrichtigen, prüft auch auf Timeout und meldet Ergebnisse zu Notlage.




Die Aggregate und Top Entitäten sollten Zustände haben.  
Oder zuerst alles in einen Mikroservice packen und dann sinnvoll abspalten.

## Ablaufdiagramm

![](Ablauf_Geschäftsprozess_Notlage_Beheben.png)

## Alter Stand
![](Domain-Model.svg)

## Anmerkungen zum aktuellen Stand
- Das Modell wurde überarbeitet um Microservicegrenzen besser darzustellen

- API wurden Kontexten zugeordnet

## Dateien

(Rechtsklick -> Ziel speichern unter)

[Domain Model (PDF)](Domain-Model.pdf "Domain Model (PDF)")

[Domain Model (ODG)](Domain-Model.odg "Domain Model (ODG)")


