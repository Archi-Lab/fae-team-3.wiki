# Decision Log

## 23.11.2018 **Auslagerung Benachrichtigung in einen eigenen Microservice **  
**Ausgangssituation:**  
Aktuell wird die Funktion der technischen Benachrichtigung als Teil des Microservice BP gesehen.
Es ist angedacht, die Funktion ggf. in eienen eigenen Microservice auszulagern.

**Grund:**  
Es kann sinnvoll sein die Funktion auszulagern, da es als eine technischer Dienst gesehen werden kann und keine Kontaktpunkte mit dem Microservice Bezugsperson vermeidlich vorliegen.

**Entscheidung:**  
Noch keine Entscheidung getroffen.



## 01.11.2018   Anpassung Domain-Model

**Ausgangssituation:**  

**Grund:**  


**Entscheidung:**  



## 07.11.2018   Anpassung Domain-Model

**Ausgangssituation:**  
Im Domain-Model(26.10.18) wurde das Aggregate Benachrichtigung als Root gesehen.

**Grund:**  
Aus unserer Sicht hat die Benachrichtigung keinerlei Identität. Es sollte überlegt werden ob deine Benachrichtigung als Teil einer Notlage gesehen werden soll.

**Entscheidung:**   

Es wurde sich für die Einordnung der Benachrichtigung unter dem Aggregateroot Notlage entschieden.